# Build and test

```sh
go vet ./... && go test -race ./...    # unit tests, about 10 seconds
go test -tags e2e ./e2e                # end to end, macOS only (sandbox-exec), about 40 seconds
```

The unit tests need only Go and the C compiler. The end-to-end test also needs `/usr/bin/sandbox-exec` (it prints a skip line and passes without it) and the gateway source, which Go fetches into its module cache on the first run, so that run needs network access. With a cold Go build cache, expect about 20 seconds for the unit tests and 70 for the end-to-end run, which compiles the whole gateway.

`go.mod` pins ay-gateway at a released version, so the plugin compiles against the scheduler contract the gateway runs. To build against an unreleased gateway checkout, add a `go.work` with a `replace` pointing at it.

The end-to-end test (`e2e/`, build tag `e2e`) builds the gateway once from the source Go resolves for this module (override with `AY_GATEWAY_DIR`, or pass a built `AY_GATEWAY_BIN`) along with the plugin. It runs each gateway under `/tmp/cas*` with a scratch `HOME`, a random port, `-local-model`, and `sandbox-exec` denying all outbound traffic except localhost. Five `openai-compatibility` providers point at a mock upstream in the test process that records which provider path and upstream key each request hit. Two default-scope providers serve the same bare model ID, so a pinned key must reach only its pinned provider while the unpinned key reaches both, and a pin whose globs match nothing must get `auth_not_found` without reaching an upstream. Besides the isolation checks it runs a gateway without the plugin, which must cross scopes so the checks cannot pass by accident; gateways whose required plugin is a broken file or refuses its config, which must exit without serving; and a gateway whose plugin is disabled by a config reload, which must answer 503 without reaching an upstream. Every process is killed in cleanup and checked with `pgrep`. `AY_E2E_KEEP=1` keeps the scratch directories.

## Versioning

Semantic versioning. A push to `main` with a `fix:` commit cuts a patch release, one with a `feat:`
commit a minor one. A daily job rebuilds and releases the plugin when ay-gateway publishes a new
version, and `compat.txt` in each release names the gateway version it was built against.
