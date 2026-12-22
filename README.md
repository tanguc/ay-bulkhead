# ay-bulkhead

Keeps two sets of AI accounts apart inside one gateway. If you run your personal subscriptions and a client's accounts behind the same [ay-gateway](https://github.com/tanguc/ay-gateway), ay-bulkhead makes sure a request from one side is never served by the other side's credentials: personal work never burns the client's quota, and the client's prompts never reach your personal accounts.

It is a gateway scheduler plugin. In the gateway config it registers as `account-scope`.

## AyStack

- [ay-gateway](https://github.com/tanguc/ay-gateway): one local endpoint for all your AI providers
- [AyBar](https://github.com/tanguc/aybar): menu bar usage and quotas across every account
- [ay-logbook](https://github.com/tanguc/ay-logbook): durable archive of every request and response
- [ay-bulkhead](https://github.com/tanguc/ay-bulkhead): keeps one set of accounts sealed off from another inside a gateway

## How it works

Every credential belongs to a scope, chosen by file-name globs. Every request belongs to the scope of the client key it authenticated with. The plugin never picks a credential itself: for each selection it hands the gateway the list of credentials outside the request's scope to exclude, and the gateway runs its normal selection (affinity, priority, round robin, cooldowns) on what is left. When nothing is left, the gateway answers `auth_not_found` (HTTP 503). A request that can't be placed with certainty is rejected instead of falling back to the default scope.

## Requirements

- macOS on Apple silicon (arm64), verified on macOS 26.7.3. Intel (x86_64) builds the same way but is not verified.
- Go 1.26.10 or later (the `go` line in `go.mod`), verified with Go 1.27.4. Go downloads the right toolchain itself when yours is older.
- Xcode Command Line Tools, for the C compiler cgo needs: `xcode-select --install`. The full Xcode app is not required.
- ay-gateway 0.2.0 or later, built with plugin support. The macOS release archives and a source build both have it; the `no-plugin` archives for other systems don't. The plugin relies on two gateway features: `plugins.require`, which stops the gateway from serving without the plugin, and exclusions that survive a cooldown ending while the plugin decides. Gateway 0.1.x can't load it.
- `git`, `curl`, `openssl` and `shasum`, all part of macOS or the Command Line Tools.

## Install on macOS

Everything stays under your home directory. The easiest way is the ay-shipyard installer (`--components gateway,bulkhead`), which downloads both releases and checks them. By hand, take a release or build from source.

Each [release](https://github.com/tanguc/ay-bulkhead/releases) has `ay-bulkhead_<version>_darwin_<arch>.tar.gz` (arch `aarch64` or `amd64`) holding `account-scope.dylib`, a `checksums.txt`, and a `compat.txt` naming the ay-gateway version it was built against (`gateway=0.2.1`). Install that exact gateway version: a plugin built against another one is refused. The release dylib is ad-hoc signed, not notarized, so steps 2 and 3 below are only for a source build.

### 1. ay-gateway

Skip this if the version in the plugin's `compat.txt` (0.2.1 for a source build of `main`) is already installed. From the release archive (use `darwin_amd64` on an Intel Mac):

```sh
mkdir -p ~/.local/bin
cd "$(mktemp -d)"
curl -fsSLO https://github.com/tanguc/ay-gateway/releases/download/v0.2.1/ay-gateway_0.2.1_darwin_aarch64.tar.gz
curl -fsSLO https://github.com/tanguc/ay-gateway/releases/download/v0.2.1/checksums.txt
grep darwin_aarch64 checksums.txt | shasum -a 256 -c -
tar -xzf ay-gateway_0.2.1_darwin_aarch64.tar.gz ay-gateway
mv ay-gateway ~/.local/bin/ay-gateway
```

Or from source, which takes about 20 seconds:

```sh
cd "$(mktemp -d)"
git clone --depth 1 --branch v0.2.1 https://github.com/tanguc/ay-gateway.git
cd ay-gateway
CGO_ENABLED=1 go build -trimpath -o ~/.local/bin/ay-gateway ./cmd/server
```

`~/.local/bin` is not on the default macOS `PATH`. The commands below use the full path.

### 2. Build the plugin

```sh
mkdir -p ~/src
cd ~/src
git clone https://github.com/tanguc/ay-bulkhead.git
cd ay-bulkhead
CGO_ENABLED=1 go build -trimpath -buildmode=c-shared -o bin/account-scope.dylib .
```

This writes `bin/account-scope.dylib` (the plugin) and `bin/account-scope.h` (a header Go generates, not needed). The file name matters: the gateway takes the plugin ID from the name without `.dylib`, and the config below refers to `account-scope`.

### 3. Sign it

```sh
codesign -s - -f bin/account-scope.dylib
codesign --verify --verbose bin/account-scope.dylib
```

On Apple silicon the system refuses to load a library without a valid code signature, and the gateway reports `missing code signature` (see Troubleshooting). `-s -` is an ad-hoc signature: it needs no certificate and no Apple developer account, and it is enough because you built the file yourself. Go's linker already adds an ad-hoc signature, so this step re-seals the file and makes sure it is valid after any tool touched it. Do it again after every rebuild or any change to the file.

### 4. Install it

```sh
mkdir -p ~/.local/share/ay-gateway/plugins
cp bin/account-scope.dylib ~/.local/share/ay-gateway/plugins/account-scope.dylib
```

How the gateway finds it, from its source:

- `plugins.dir` in the gateway config is the root. A leading `~` is expanded to your home directory. A relative path is not resolved against the config file or the home directory but against the working directory of the gateway process, so always write an absolute path or `~/...`. The default is the relative `plugins`.
- The gateway reads `<dir>/darwin/arm64/` first, then `<dir>/` itself (`darwin/amd64` on Intel). Any `*.dylib` in either place is a plugin. The flat layout above works; so does `<dir>/darwin/arm64/account-scope.dylib`.
- Keep one copy. Once a plugin loads, the gateway deletes other files with the same plugin ID in those two places, and it keeps its own working copy in a `.shadow` directory inside `plugins.dir`.
- Only files ending in `.dylib` count, so `account-scope.dylib.new` is ignored, which the Update steps use.

## Configure

The block below is a complete gateway config you can run without any real account. It defines three fake providers that point at a closed local port, so requests are placed and then fail at the connection, which is what lets you see where the plugin sends them. Two scopes (`work` and the default `personal`) and one pin (`work-a-only`) are enough to show every behavior.

Run it in a scratch directory. It makes three client keys, hashes them for the plugin, and writes `config.yaml`:

```sh
mkdir -p ~/ay-bulkhead-demo
cd ~/ay-bulkhead-demo
cat > keys.env <<EOF
export WORK_KEY=sk-work-$(openssl rand -hex 16)
export PERSONAL_KEY=sk-personal-$(openssl rand -hex 16)
export PIN_KEY=sk-pin-$(openssl rand -hex 16)
export MGMT_KEY=mgmt-$(openssl rand -hex 16)
EOF
chmod 600 keys.env
. ./keys.env
sha() { printf %s "$1" | shasum -a 256 | cut -d' ' -f1; }
cat > config.yaml <<EOF
config-version: 8
server:
  host: "127.0.0.1"
  port: 18317
management:
  secret-key: "$MGMT_KEY"
  disable-control-panel: true
access:
  api-keys: ["$WORK_KEY", "$PERSONAL_KEY", "$PIN_KEY"]
oauth:
  auth-dir: "~/ay-bulkhead-demo/auths"
api-keys:
  openai-compatibility:
    - name: personal-demo
      base-url: "http://127.0.0.1:9/v1"
      keys: [{api-key: up-personal}]
      models: [{name: personal-model}]
    - name: work-a-demo
      base-url: "http://127.0.0.1:9/v1"
      keys: [{api-key: up-work-a}]
      models: [{name: work-a-model}]
    - name: work-b-demo
      base-url: "http://127.0.0.1:9/v1"
      keys: [{api-key: up-work-b}]
      models: [{name: work-b-model}]
plugins:
  enabled: true
  dir: "~/.local/share/ay-gateway/plugins"
  require: ["account-scope"]
  configs:
    account-scope:
      enabled: true
      priority: 1
      scopes:
        work:
          credentials: ["openai-compatibility:work-*"]
          client_keys_sha256: ["$(sha "$WORK_KEY")"]
      default_scope: personal
      pins:
        work-a-only:
          scope: work
          credentials: ["openai-compatibility:work-a-demo:*"]
          client_keys_sha256: ["$(sha "$PIN_KEY")"]
EOF
mkdir -p auths
```

In a real setup you only add the `plugins` block to your own config and change the globs to match your credentials, for example `claude-*@work.example.json`. Fields are described in the Configuration reference below. The parts that decide whether the plugin is active:

- `plugins.enabled: true` turns plugin loading on. It is off by default in the gateway.
- `plugins.dir` is where the gateway looks for `account-scope.dylib`, as described in step 4.
- `plugins.require: ["account-scope"]` makes the plugin mandatory. If it is missing, can't be loaded, or refuses its config, the gateway does not start, and if it stops being active later every request gets HTTP 503. Without `require`, all of those only log a warning and the gateway serves with no isolation at all. Keep it set.
- `plugins.configs.account-scope` holds the plugin's own config. Unknown fields make it invalid, and an invalid config counts as not active.

The gateway replaces a plain `management.secret-key` with its bcrypt hash in the config file the first time it starts. The key is only used for the check in the next section.

## Verify

Start the gateway in the background and look for the plugin in its log:

```sh
cd ~/ay-bulkhead-demo
~/.local/bin/ay-gateway -config config.yaml > gateway.log 2>&1 &
echo $! > gateway.pid
sleep 3
grep -E 'plugin (loaded|registered)|account-scope: configuration loaded' gateway.log
```

You should see these lines (the version is the plugin's):

```
account-scope: configuration loaded
pluginhost: plugin loaded plugin_id=account-scope path=<home>/.local/share/ay-gateway/plugins/account-scope.dylib
pluginhost: plugin registered plugin_id=account-scope plugin_name=account-scope version=0.2.0 path=...
```

The management API gives the same answer. `registered` and `effective_enabled` must both be true:

```sh
. ./keys.env
curl -s -H "Authorization: Bearer $MGMT_KEY" http://127.0.0.1:18317/v0/management/plugins \
  | grep -o '"id":"account-scope"[^}]*"effective_enabled":[a-z]*'
```

Now send requests with each key. A model served by a credential in the key's scope gets placed, and the gateway then fails to connect to the fake upstream (HTTP 500, `connection refused`). A model served only outside the key's scope has no credential left: HTTP 503 `auth_not_found`, and no connection is even attempted.

```sh
. ./keys.env
ask() {
  curl -s -w '  HTTP %{http_code}\n' http://127.0.0.1:18317/v1/chat/completions \
    -H "Authorization: Bearer $1" -H 'Content-Type: application/json' \
    -d "{\"model\":\"$2\",\"messages\":[{\"role\":\"user\",\"content\":\"hi\"}]}"
}
ask "$PERSONAL_KEY" personal-model
ask "$PERSONAL_KEY" work-a-model
ask "$WORK_KEY" work-b-model
ask "$WORK_KEY" personal-model
ask "$PIN_KEY" work-a-model
ask "$PIN_KEY" work-b-model
```

| key | model | result |
| --- | --- | --- |
| personal | `personal-model` | HTTP 500, `connect: connection refused` (placed) |
| personal | `work-a-model` | HTTP 503, `auth_not_found` (work credential excluded) |
| work | `work-b-model` | HTTP 500, `connect: connection refused` (placed) |
| work | `personal-model` | HTTP 503, `auth_not_found` (personal credential excluded) |
| pin | `work-a-model` | HTTP 500, `connect: connection refused` (placed) |
| pin | `work-b-model` | HTTP 503, `auth_not_found` (same scope, but outside the pin) |

Then check that a request carrying two placements is rejected, and that the plugin logged why:

```sh
curl -s -w '  HTTP %{http_code}\n' http://127.0.0.1:18317/v1/chat/completions \
  -H "Authorization: Bearer $WORK_KEY" -H "x-api-key: $PIN_KEY" -H 'Content-Type: application/json' \
  -d '{"model":"work-a-model","messages":[{"role":"user","content":"hi"}]}'
grep 'request rejected' gateway.log
```

This returns HTTP 500 with `account_scope_unplaceable`, and the log has `account-scope: request rejected reason="mixed_client_keys"`.

Stop the demo gateway and clean up when you are done:

```sh
kill "$(cat ~/ay-bulkhead-demo/gateway.pid)"
rm -r ~/ay-bulkhead-demo
```

## Update

The plugin and the gateway share a C interface version (`ABIVersion`, currently 1) and a scheduler contract that comes from the gateway's Go SDK. The plugin is built against one gateway SDK version, pinned in `go.mod`; each plugin release names the minimum gateway version it needs (see Versioning). Rebuild the plugin when you upgrade the gateway, or when you pull a newer plugin.

```sh
cd ~/src/ay-bulkhead
git pull --ff-only
go list -m github.com/tanguc/ay-gateway
CGO_ENABLED=1 go build -trimpath -buildmode=c-shared -o bin/account-scope.dylib .
codesign -s - -f bin/account-scope.dylib
cp bin/account-scope.dylib ~/.local/share/ay-gateway/plugins/account-scope.dylib.new
mv ~/.local/share/ay-gateway/plugins/account-scope.dylib.new ~/.local/share/ay-gateway/plugins/account-scope.dylib
```

`go list` prints the gateway SDK version the plugin is built against. The `.new` copy and `mv` swap the file in one step, so the gateway never sees a half-written library.

Then restart the gateway the way you normally run it, for example stop the process and start it again. A restart is what picks up the new library; verify the log lines from the previous section afterwards. If you upgrade the gateway first and the plugin is too old for it, the gateway won't start while `require` is set (see Troubleshooting).

## Uninstall

Order matters, because `plugins.require` makes the gateway refuse to start whenever the plugin is not active.

1. Stop the gateway.
2. In the gateway config, remove `account-scope` from `plugins.require` and delete the `plugins.configs.account-scope` block.
3. Delete the library, and the gateway's working copy:

```sh
rm ~/.local/share/ay-gateway/plugins/account-scope.dylib
rm -r ~/.local/share/ay-gateway/plugins/.shadow
```

4. Start the gateway.

Skip step 2 and the gateway refuses to start while `require` still names `account-scope`, whether the library is missing or only the config block is. Do step 2 halfway, with the library gone and `require` removed but the block left in place, and the gateway starts and logs nothing about it: every scope is gone and nothing says so. Remove `.shadow` only if no other plugin uses the directory.

## Permissions and sudo

None. Everything here is per user: the build writes to a directory you own, the plugin and its config live under your home directory, and the gateway runs as you, listening on `127.0.0.1`. No step needs `sudo`, and the ad-hoc signature needs no certificate or Apple developer account. The dylib is built locally, and loading it here needed no notarization and no Gatekeeper approval. An install under `/usr/local` or another shared location is not covered here.

## Troubleshooting

Start with the gateway log: `grep -E 'pluginhost|account-scope' gateway.log`. Every case below ends with the same final error when `require` is set:

```
failed to build proxy service: ay: required plugins are not active: account-scope
```

The lines before it say why.

`dlopen ... missing code signature`: the library is unsigned, which Apple silicon refuses. Run `codesign -s - -f` on it (install step 3), copy it again, and start the gateway. A library copied through a tool that strips signatures loses it.

`ay_plugin_init returned 1`: the plugin and the gateway disagree on the C interface version (`ABIVersion`), or the gateway passed no host table. Rebuild the plugin against the gateway version you run: check out the plugin release that names your gateway in Versioning, then follow Update.

`missing tosun_plugin_init: ... symbol not found`: the gateway is older than 0.2.0 and looks for the old entry point. Upgrade the gateway to 0.2.0 or later.

`account-scope: configuration refused error=...` followed by `plugin.register failed: account-scope: invalid configuration`: the plugin config is invalid. The `error=` text says which field, for example `default_scope must be a lower-case scope name`. `config does not parse as the expected YAML object` means an unknown field or a wrong type (the plugin rejects unknown fields). With `require` set, the gateway then refuses to start; without it, it serves with no isolation.

`required plugins are not active` with no `pluginhost` line at all: the gateway found no plugin. Check that `plugins.enabled` is true, that `plugins.dir` is an absolute path or `~/...` (a relative one is read from the gateway's working directory, which changes with how you start it), and that the file is named `account-scope.dylib` in `plugins.dir` or `plugins.dir/darwin/arm64`.

Gateway refuses to start after you removed the plugin: `require` or the config block is still in the config. See Uninstall.

`account_scope_unplaceable` (HTTP 500): the plugin could not tell which scope the request belongs to, so it refused instead of guessing. The log line next to it has the reason: `client_key_not_in_headers` (the client key was sent as `?key=` or `?auth_token=` in the URL, send it in `Authorization`, `x-api-key` or `x-goog-api-key`), `mixed_client_keys` (the headers carry keys from different scopes or pins), `config_rejected` (a reconfigure was refused and every request is rejected until a valid config arrives). The full rules are in Classification.

`account_scope_unavailable` (HTTP 500), reason `candidate_id_not_excludable`: a credential that must be excluded has a blank or padded ID, which the gateway can't exclude reliably. Fix the credential ID.

`account-scope: credential excluded reason=ambiguous_candidate` in the log (a warning, not a rejection): two scopes' globs match the same credential, so no request can use it and a model only it serves answers `auth_not_found`. Tighten the globs so each credential matches one scope.

`auth_not_found` (HTTP 503) on a model you expected to work: it is the normal answer when every credential that serves the model is outside the key's scope or pin. Check which scope the key hash is listed under, and that the globs match the credential IDs (config API-key credentials look like `openai-compatibility:<provider>:<hash>`; file credentials use the path relative to the auth dir).

The key hash does not match: compute it exactly as the gateway stores the key, `printf %s "$KEY" | shasum -a 256`. `echo` adds a newline and gives a different hash.

If you downloaded the gateway archive in a browser rather than with `curl`, macOS may quarantine the binary and refuse to run it. Fetch it with `curl` as above, or clear the flag with `xattr -d com.apple.quarantine ~/.local/bin/ay-gateway`.

## Build and test

```sh
go vet ./... && go test -race ./...    # unit tests, about 10 seconds
go test -tags e2e ./e2e                # end to end, macOS only (sandbox-exec), about 40 seconds
```

The unit tests need only Go and the C compiler. The end-to-end test also needs `/usr/bin/sandbox-exec` (it prints a skip line and passes without it) and the gateway source, which Go fetches into its module cache on the first run, so that run needs network access. With a cold Go build cache, expect about 20 seconds for the unit tests and 70 for the end-to-end run, which compiles the whole gateway.

`go.mod` pins ay-gateway at a released version, so the plugin compiles against the scheduler contract the gateway runs. To build against an unreleased gateway checkout, add a `go.work` with a `replace` pointing at it.

The end-to-end test (`e2e/`, build tag `e2e`) builds the gateway once from the source Go resolves for this module (override with `AY_GATEWAY_DIR`, or pass a built `AY_GATEWAY_BIN`) along with the plugin. It runs each gateway under `/tmp/cas*` with a scratch `HOME`, a random port, `-local-model`, and `sandbox-exec` denying all outbound traffic except localhost. Five `openai-compatibility` providers point at a mock upstream in the test process that records which provider path and upstream key each request hit. Two default-scope providers serve the same bare model ID, so a pinned key must reach only its pinned provider while the unpinned key reaches both, and a pin whose globs match nothing must get `auth_not_found` without reaching an upstream. Besides the isolation checks it runs a gateway without the plugin, which must cross scopes so the checks cannot pass by accident; gateways whose required plugin is a broken file or refuses its config, which must exit without serving; and a gateway whose plugin is disabled by a config reload, which must answer 503 without reaching an upstream. Every process is killed in cleanup and checked with `pgrep`. `AY_E2E_KEEP=1` keeps the scratch directories.

## Configuration reference

- `scopes.<name>.credentials`: globs matched against the credential ID with Go `path.Match`. File credentials use their path relative to the auth dir as ID, so `*` does not match a `/` and a file in a subdirectory needs its own glob. Config API-key credentials have IDs like `claude:apikey:<hash>` or `openai-compatibility:<provider>:<hash>`.
- `scopes.<name>.client_keys_sha256`: SHA-256 of each client key (the gateway's `access.api-keys` entry) that belongs to the scope. Compute it with `printf %s "$KEY" | shasum -a 256`. Hashes are case-insensitive and one hash can only belong to one scope.
- `default_scope`: every credential and request not matched by a listed scope. It may also appear under `scopes` with its own globs or key hashes.

Scope names are lower case. Unknown fields make the config invalid.

A config needs something to enforce: at least one scope besides `default_scope`, at least one pin, or both. `default_scope` plus pins is valid on its own, with no other scope. A config with neither is refused with `nothing to enforce: define a scope besides default_scope or at least one pin`. Listing the default scope under `scopes` does not count as a second scope.

## Pins

A pin binds client keys to a subset of one scope's credentials. Whatever model ID the client sends, including one it picks on its own, only those credentials can serve it.

```yaml
      pins:
        team-a:
          scope: work                    # optional, default_scope when omitted
          credentials: ["claude-*@work.example.json"]
          client_keys_sha256: ["<sha256 hex of the client API key>"]
```

The smallest config is the default scope and pins, for a gateway where every account is in one scope and a few client keys should each reach only their own accounts. Unpinned keys keep the whole default scope:

```yaml
      default_scope: personal
      pins:
        acct-a:
          credentials: ["claude-a*"]
          client_keys_sha256: ["<sha256 hex of acct-a's client key>"]
        acct-b:
          credentials: ["claude-b*", "codex-*"]
          client_keys_sha256: ["<sha256 hex of acct-b's client key>"]
```

With no other scope, a pin can't name one (`scope:` must be `default_scope` or omitted) and can't use `shared`.

- A request with a pin key is placed in the pin's scope as if the key were listed there. On top of the scope exclusions, every credential of that scope that matches none of the pin's globs is excluded.
- The pin key can share a request with values in no list, such as an upstream token in `Authorization`, as long as the gateway authenticated the pin key. See Classification.
- Pins only narrow. A credential of another scope stays excluded even when a pin glob matches it, and so does a credential claimed by two scopes.
- A pin whose globs match no credential leaves nothing to select: the gateway answers `auth_not_found`. There is no fallback to the unpinned scope.
- `credentials` and `client_keys_sha256` are required and non-empty; globs follow the scope rules. A key hash belongs to one scope or one pin, never both and never two pins.
- Pin names follow the scope name rules and cannot reuse a scope name, `default_scope` included. A `scope` that names no known scope makes the config invalid.
- `shared` (optional, only on a pin whose `scope` is not the default scope): globs of default-scope credentials the pin may also use. They stay available to unpinned keys. Use it when a pin's own scope holds credentials no other key may reach (an account's API key) and the same account also has a login that unpinned keys keep using. A shared glob never reaches a credential of a third scope.

## Classification

A credential belongs to the one scope whose globs match its ID, or to the default scope when none match. A credential matched by two scopes is excluded for every request and logged.

For a request, the gateway passes `caller_scope`, a hash of the client key it authenticated. The plugin looks for that key in `Authorization` (bearer or raw, parsed like the gateway does), `x-api-key` and `x-goog-api-key`, and places the request by that key: its scope, its pin's scope and pin, or the default scope unpinned when the key is in no list. No header can select a scope or a pin on its own.

The request is rejected (`account_scope_unplaceable`) when:

- the authenticated key is in none of those headers, which is the case for `?key=` or `?auth_token=` in the query string
- the headers carry keys with different placements: different scopes, two pins, or a pin key next to an unpinned listed key of the same scope, including a listed key next to the authenticated one
- the authenticated key is in no list and a pin key of the default scope sits in another header
- the plugin refused a reconfigure; every request is rejected until a valid config arrives

A header value in no list that is not the authenticated key is ignored. Clients that send an upstream token in `Authorization` and the gateway key in `x-api-key` are placed by the `x-api-key` value, pinned or not. The same key repeated in several headers is one key.

When the gateway sends no `caller_scope` (no client authentication configured), the header keys decide alone: one placement is used, two are rejected, none is the default scope unpinned. Since no key is known to be the authenticated one, a pin key of the default scope next to a value in no list is rejected.

A credential that must be excluded, by its scope or by a pin, but has a blank or padded ID also rejects the request (`account_scope_unavailable`): the gateway compares IDs untrimmed against a trimmed exclusion set.

Rejections reach the client as HTTP 500 with the code in the error message, because the gateway gives scheduler rejections no status of their own.

Warnings go through the gateway logger (`host.log`, with the request ID) and fall back to stderr. They carry a reason and at most 8 hex characters of a hash. Keys, header values, bodies and credential IDs are never logged. Each reason is logged at most once a minute with a suppressed count.

## Threat model

The boundary protects against a request authenticated with one scope's client key being served by another scope's upstream credentials, in both directions.

The trust anchor is the client key the gateway authenticated. Anyone who holds a scope's key is entitled to that scope; adding another scope's key to the same request gets it rejected.

`plugins.require: ["account-scope"]` closes the case where the plugin is absent. Without it, a refused registration (invalid config, missing metadata, an older plugin schema), a load failure or a disabled plugin only logs a warning and the gateway keeps serving with no isolation. With it, the gateway does not start, and if the plugin stops being active later every request gets HTTP 503 `required plugin account-scope is not active`.

What the plugin cannot see:

- Home mode (`home.enabled`) selects credentials without consulting scheduler plugins.
- A model-router plugin that routes to its own executor and credentials bypasses selection.
- Another scheduler plugin that runs before this one and returns `Handled: true` with an auth ID wins. Keep this plugin the first scheduler by priority, or the only one.
- Management API calls that name a credential directly are not filtered. They need the management key, which is outside this boundary.

Cooldown errors and `/v1/models` still describe the other scope's models and cooldown state to any client.

## Versioning

Semantic versioning, cut automatically on every push to `main` with a `fix:` (patch) or `feat:` (minor) commit. A daily job rebuilds and releases the plugin when ay-gateway publishes a new version, and `compat.txt` in each release names the gateway version it was built against. Builds from this source need ay-gateway 0.2.0 or later, which loads plugins through `ay_plugin_init`.
