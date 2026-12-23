# Try it without real accounts

This page runs a second gateway with a complete config that needs no real account. It defines three fake providers that point at a closed local port, so requests are placed and then fail at the connection, which is what lets you see where the plugin sends them. Two scopes (`work` and the default `personal`) and one pin (`work-a-only`) are enough to show every behavior.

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

The gateway replaces the plain `management.secret-key` with its bcrypt hash in the config file the
first time it starts. The key is only used for the check below.

## Run it

Install the gateway and the plugin first ([Quick start](../README.md#quick-start)). The one-command
installer puts the library in `~/.local/share/ay-gateway/plugins/darwin/<arch>/`, which this config
finds too. The demo listens on port 18317, so it does not disturb a gateway you already run.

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
pluginhost: plugin registered plugin_id=account-scope plugin_name=account-scope version=<version> path=...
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
