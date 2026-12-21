# Priority mode "specificity": handoff notes

I can no longer work on this. These notes explain what the branch does, what was tested, and what is left.
Remove this file before opening a pull request.

## Branches

Both branches are on the `juliens/traefik` fork.

- `priority-mode-specificity`: the 2 main commits, rebased on `master` at `ee45d7a18` (v3.8.0-rc.1).
  - `d96775279` Compute router priorities from the rule specificity for Gateway API
  - `753863192` Order ingress-nginx routers with the specificity priority mode
- `priority-mode-specificity-hostname-intersection`: the same 2 commits, plus:
  - `2492e71b1` Order Gateway API routes by their own hostname on the same intersection
  - this file

Diff of the hostname intersection commit only:
https://github.com/juliens/traefik/compare/priority-mode-specificity...priority-mode-specificity-hostname-intersection

## What the main commits do

### The problem

Without an explicit `priority`, a router gets the length of its rule as priority. A longer rule is not a more
specific rule:

- Gateway API: the provider summed hand-written weights (100000 for an exact path, etc.). A wildcard host with many
  header matches could win over an explicit host.
- ingress-nginx: a long `Prefix` path of another Ingress could win over an `Exact` path, unlike NGINX.

### The priority mode

Two new internal fields on `dynamic.Router` (`pkg/config/dynamic/http_config.go`). They are not in the user
configuration (`json:"-"`), so the file, Docker, CRD, etc. providers do not change.

- `PriorityMode`: `length` (default, same as before) or `specificity`.
- `Order`: breaks ties between routers of the same provider with the same priority, lower first. It is compared
  after `providers.precedence`, so a provider can never win over another one with its own order.

In `specificity` mode (`pkg/muxer/http/priority.go`), the v3 rule is parsed and the priority is one integer. The
fields are, from the most to the least significant:

| Field | Bits | Meaning |
|---|---|---|
| host kind | 2 | explicit > wildcard > none |
| host length | 8 | only orders wildcard hosts |
| narrow host | 1 | 1 when the rule has no broader host (see the hostname intersection commit) |
| exact path | 1 | `Path` before `PathPrefix` |
| path length | 10 | |
| method | 1 | |
| headers | 4 | number of header matches |
| queries | 4 | number of query matches |

- Each field is saturated to its width, so a less significant field can never outweigh a more significant one.
- `&&` combines the criteria. `||` keeps only the least specific side.
- `ClientIP` and negated matchers do not count: they select no location in the specifications.
- The v2 rule syntax is refused.
- The priority must stay below `math.MaxInt - 1000` on 32-bit platforms (`maxUserPriority` in
  `pkg/server/router/router.go`). 31 bits fit because the host kind is never above 2. There is no free bit left.
  `TestRulePriority_specificityBounds` checks this.

The priority is computed in one place (`pkg/server/router/router.go`, also for child routers), so the same rule in
the same mode gets the same priority whatever the provider.

### Gateway API

- HTTPRoute and GRPCRoute routers use `PriorityModeSpecificity`. The hand-written weights are removed.
- A route whose hostnames have different specificities gets one router per group of hostnames (explicit ones
  together, wildcards by length): `groupHostnamesBySpecificity`. The routers of a match share their middlewares and
  services, named after the rule with all the hostnames (`resourceRule`), to keep one load-balancing state.
- `Order = routeIndex*256 + ruleIndex` (`routerOrder`): ties follow the spec, creation timestamp, then
  `namespace/name`, then rule index.
- `TestHTTPRoutePrecedence` (`httproute_test.go`, fixture `httproute/precedence.yml`) sends requests through the
  muxer and checks the precedence rules of the spec.

### ingress-nginx

- Routers without an explicit priority use `PriorityModeSpecificity`, to follow NGINX: server name first
  (explicit > wildcard > default server), then exact location > longest prefix.
- The `limit-allowlist` router takes the priority of the router it exempts, with `Order - 1`. Before, it had
  `priority + 1` and could win over other routers of the host.
- The non-canary router has `Order = 2`, so it comes after the canary router.
- `TestLocationPrecedence` (`translator_test.go`, fixture `ingress-with-exact-path-precedence.yml`) checks this.

## The hostname intersection commit

### Goal

Support the Gateway API feature `GatewayRouteHostnameIntersectionPrecedence` (extended, expected to move to core).
When several routes on the same listener give the same listener/route hostname intersection, the route with the
most specific original hostname must win, even before the path.

Example, listener `abc.example.com`:

| Route | Route hostname | Intersection |
|---|---|---|
| older | `*.example.com` | `abc.example.com` |
| newer | `abc.example.com` | `abc.example.com` |

Both got `Host("abc.example.com")`, so the path decided, and often the older route won. The spec wants the newer one.

### First approach, rejected

Build the `Host()` from the original route hostname, and let the listener router (the parent) restrict to the
intersection. It broke 6 other conformance tests:

- A route without hostnames attached to 2 listeners (`*.bar.com` and `*.foo.com`) gave the same rule twice. The
  router name contains a hash of the rule, so one router replaced the other (404).
- In merged mode, several gateways share the same listener router. The intersection host in the child rule is what
  keeps the gateways isolated.

So the intersection must stay in the rule.

### Final approach

- Provider (`pkg/provider/kubernetes/gateway/kubernetes.go`): `findBroaderRouteHostnames` finds the only case where
  an intersection comes from a broader route hostname: a route wildcard that covers the listener hostname
  (`*.example.com` on `abc.example.com`, or `*.com` on `*.example.com`). If the route also declares the listener
  hostname itself, nothing changes. `buildRuleMatches` then puts the original hostname in front of the rule:
  `Host("**.example.com") && Host("abc.example.com") && PathPrefix("/")`. It matches exactly the same requests.
- Priority (`pkg/muxer/http/priority.go`): when an `&&` has two `Host` of different specificities, `broadHost` is set.
  The "narrow host" bit is 1 when `broadHost` is false. It sits below the host length and above the exact path.

### Limits

- Only 1 bit: it tells "original hostname equals the intersection" from "original hostname is broader". Between two
  broader hostnames (`*.com` and `*.example.com` on `abc.example.com`), the creation timestamp decides. The spec says
  SHOULD, and the conformance tests pass. A full ordering would need more bits than 32-bit platforms allow.
- A route without hostnames is treated like before: its intersection is the listener hostname, not broader.
- TLSRoute is not done. `pkg/provider/kubernetes/gateway/tlsroute.go` computes its own TCP priority
  (`len(hostname) - wildcard`) and does not use the specificity mode.

## Test results (2026-11-06)

- Unit tests: `./pkg/muxer/http/`, `./pkg/server/router/`, `./pkg/provider/kubernetes/gateway/`,
  `./pkg/provider/kubernetes/ingress-nginx/`, `./pkg/config/dynamic/` pass on each commit.
- `golangci-lint` on the touched packages: 0 issues.
- Full unit suite (`./pkg/...`, `./cmd/...`): only `TestProxy_ConnectRejected` fails, and it also fails on
  `master`. `TestInfluxDB2` failed once and passed when run alone (flaky).
- Standard conformance suite (with the operator), run only for these tests:
  - `HTTPRouteMultipleRoutesAttachmentSameHostnameIntersection`: 6/6 pass.
  - `GRPCRouteMultipleRoutesAttachmentSameHostnameIntersection`: 2/2 pass.
- Merged conformance suite (one Traefik instance), full run: no regression. Only these fail:
  - The wildcard cases of the HTTPRoute and GRPCRoute intersection tests. All gateways of the test listen on port 80,
    and in merged mode the older `*.example.com` route of another gateway of the same test becomes
    `Host("**.example.com") && Host("abc.example.com")` (explicit host) and takes the requests. This is an
    interaction between gateways that only exists in merged mode, like the tests the merged suite already skips.
  - `TLSRouteMultipleRoutesAttachmentSameHostnameIntersection`: not implemented.
- Integration tests other than conformance: not run.
- The full standard conformance suite: not run.

## What is left

1. TLSRoute: implement the same precedence in `tlsroute.go`, or decide not to claim the feature yet.
2. Claim the feature: add `features.GatewayRouteHostnameIntersectionPrecedenceFeature` in
   `pkg/provider/kubernetes/gateway/features.go`, only when TLSRoute passes. For now it is only added to the
   `SupportedFeatures` of the two conformance suites (`integration/gateway_api_conformance_test.go` and
   `integration/gateway_api_conformance_merged_test.go`), so they run the tests.
3. Merged suite: skip the 3 `*MultipleRoutesAttachmentSameHostnameIntersection` tests in `SkipTests`
   (`gateway_api_conformance_merged_test.go`), with a comment on the reason above.
4. Run the full standard conformance suite, and regenerate the conformance reports in
   `integration/gateway-api-conformance-reports/` with full runs.
5. Rebase on the current `master`. Expect conflicts in `pkg/provider/kubernetes/gateway/httproute.go` and in the
   test files (see below).
6. Open an issue or talk with a maintainer before the PR: this is more than a bug fix (see `AGENTS.md`).
7. Split the PRs if needed: the specificity mode with Gateway API, ingress-nginx, then the hostname intersection.
8. Keep the `Assisted-by:` trailers in the commits.

## How to run things

Unit tests and lint:

```bash
go test ./pkg/muxer/http/ ./pkg/server/router/ ./pkg/provider/kubernetes/gateway/ ./pkg/provider/kubernetes/ingress-nginx/
golangci-lint run ./pkg/muxer/... ./pkg/provider/kubernetes/gateway/... ./integration/...
```

Conformance, one test (`-gatewayAPIConformanceRunTest` takes one test name):

```bash
make test-gateway-api-conformance TESTFLAGS="-timeout 40m -gatewayAPIConformanceRunTest=HTTPRouteMultipleRoutesAttachmentSameHostnameIntersection"
make test-gateway-api-conformance-merged TESTFLAGS="-timeout 40m -gatewayAPIConformanceRunTest=HTTPRouteMultipleRoutesAttachmentSameHostnameIntersection"
```

Notes:

- With OrbStack, testcontainers does not find Docker ("rootless Docker not found"). Set
  `DOCKER_HOST=unix://$HOME/.orbstack/run/docker.sock` (see `docker context inspect`).
- The `make` targets rebuild the image first (`build-image-dirty`). When the image is up to date, you can run the
  `go test ./integration ...` line of the Makefile directly.
- A full merged run takes about 6 to 10 minutes.
- Each run overwrites the reports in `integration/gateway-api-conformance-reports/`. A partial run writes a partial
  report: restore it with `git checkout -- integration/gateway-api-conformance-reports/` before committing.
- Many 404s in the logs are only warm-up. Look at the requests of the failing subtests (`expected pod name ...`).

## Tips for the next rebase

- Router names contain a hash of the rule. When a rule changes, the router, service and middleware names in the test
  expectations change too. An old hash can still be valid in another test case, so check before a global replace.
- New tests coming from `master` may expect the old `Priority: N` values. Replace them with
  `PriorityMode: httpmuxer.PriorityModeSpecificity` (and `Order` when the route is not the first one).
- `pkg/provider/kubernetes/ingress-nginx/kubernetes_test.go` had 416 conflicts on the last rebase, almost all from
  gofmt alignment (the long `PriorityMode` key). Replaying the commit with `git rebase -Xignore-space-change` left 11
  real conflicts. Run `gofmt` after.
- After the rebase, compare the code with the original commits, without tests and fixtures:
  `git range-diff <old-base>..<old-head> <new-base>..HEAD -- . ':!*_test.go' ':!*.yml'`.
