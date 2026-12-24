# ay-bulkhead

<p align="center">
  <img src="docs/images/ay-bulkhead-card.svg" alt="ay-bulkhead: Keeps your work, personal and client accounts apart, so one never uses the other." width="544">
</p>

ay-bulkhead is a plugin for [ay-gateway](https://github.com/tanguc/ay-gateway) that decides which AI accounts each client key may use.

You need it when one gateway holds accounts that must not mix: your personal subscription and a client's, or two Claude accounts you want to pick between yourself. Without it, the gateway may serve a request with any account that has the model. With it, personal work never burns the client's quota, and the client's prompts never reach your personal accounts.

In the gateway config and logs the plugin is called `account-scope`.

## Quick start

On a Mac (Apple silicon or Intel, macOS 12 or later), this installs the gateway, this plugin and the [ay](https://github.com/tanguc/ay) command, with versions that work together:

```sh
curl -fsSL https://ay.sergentanguc.com/download | bash -s -- --components gateway,bulkhead,ay
```

Leave out `-s -- --components ...` to get all of [AyStack](#aystack). Then sign in, once per account:

```sh
ay login
```

It asks for the provider (Claude, ChatGPT / Codex or GitHub Copilot) and a name for the account. For each account, `ay login` creates a client key that reaches only that account, and turns the plugin on with the first one. There is nothing to edit. Each account has its own command right away, `ay-<provider>-<name>`:

```sh
ay-claude-work    # Claude Code, on the Claude account called work only
ay-codex-work     # Claude Code, on the ChatGPT account called work only
```

A new install turns Claude Code's permission prompts off, so it runs commands and edits files without asking. To be asked, set `skip_permissions: false` in `~/.config/ay/config.yaml`, or install with `--ask-permissions`.

The gateway's own first client key, the first entry of `access.api-keys` in `~/.config/ay-gateway/config.yaml`, is not tied to an account and still reaches all of them.

To separate accounts of other providers, or give a key a whole group of accounts, write the rules yourself: see [Settings](#settings).

The installer sends install statistics that are stored with your IP address; add `--no-telemetry` to turn that off. The short link also logs the IP address of each download, whatever flags you pass. To avoid it, use `https://github.com/tanguc/ay-shipyard/releases/latest/download/install.sh` instead. The [ay-shipyard README](https://github.com/tanguc/ay-shipyard#telemetry) lists every field. To install a release by hand or build from source, see [docs/install.md](docs/install.md). To watch the plugin work with made-up accounts, see [docs/demo.md](docs/demo.md).

## How it works

- A **scope** is a group of accounts, plus the client keys that may use it. Every account and key you don't list belongs to the default scope.
- A **pin** ties a client key to certain accounts inside one scope. This is what `ay login` creates.

For each request, the plugin looks up the scope and pin of the client key and tells the gateway which accounts are off limits. The gateway then chooses among the rest as usual. If nothing is left, the client gets HTTP 503 `auth_not_found`. If the plugin can't tell which scope a request belongs to, it refuses the request and never guesses.

## Settings

The installer leaves the plugin off in `~/.config/ay-gateway/config.yaml` until `ay login` or you turn it on. This example keeps a work group apart from everything else, and gives one more key a single work account:

```yaml
plugins:
  enabled: true
  dir: "~/.local/share/ay-gateway/plugins"
  require: ["account-scope"]
  configs:
    account-scope:
      enabled: true
      priority: 1
      default_scope: personal
      scopes:
        work:
          credentials: ["claude-*@work.example.json"]
          client_keys_sha256: ["<sha256 of the work client key>"]
      pins:
        work-one:
          scope: work
          credentials: ["claude-jane@work.example.json"]
          client_keys_sha256: ["<sha256 of another client key>"]
```

| Setting | What it does |
| --- | --- |
| `require: ["account-scope"]` | Keep this. The gateway then refuses to run without the plugin. Without it, a missing plugin or a typo in its config only logs a warning, and every key can use every account |
| `default_scope` | name of the scope for everything you don't list |
| `credentials` | patterns for the credential file names in `~/.ay-gateway`. `*` does not match `/`, so a file in a subfolder needs its own pattern, or it falls into the default scope |
| `client_keys_sha256` | SHA-256 of client keys that are also listed in the gateway's `access.api-keys` |

Compute a key's hash with `printf %s "$KEY" | shasum -a 256` (`echo` adds a newline and gives another hash). Every field, including API-key credentials and accounts shared between scopes, is in [docs/reference.md](docs/reference.md).

After a change, check the gateway log:

```sh
grep account-scope ~/Library/Logs/ay-gateway/gateway.out.log | tail -5
```

`plugin registered plugin_id=account-scope` and `account-scope: configuration loaded` mean it is on.

## Update

Run the install command again. The gateway and the plugin have to move together, and the installer refuses a pair that does not match. The gateway restarts with the new plugin.

## Uninstall

To stop using the plugin and keep the gateway, remove `account-scope` from `plugins.require`, set `plugins.configs.account-scope.enabled` to `false`, and restart the gateway:

```sh
launchctl kickstart -k gui/$(id -u)/com.tanguc.ay-gateway
```

From then on every client key reaches every account. For accounts added with `ay login`, run `ay logout <account>` first, so their keys are removed too.

To remove all of AyStack:

```sh
curl -fsSL https://ay.sergentanguc.com/download | bash -s -- uninstall
```

## Troubleshooting

Start with the gateway log: `grep -E 'pluginhost|account-scope' ~/Library/Logs/ay-gateway/gateway.out.log`.

| You see | Cause and fix |
| --- | --- |
| `required plugins are not active: account-scope`, and the gateway does not start | The plugin is missing, can't load or refuses its config. The log lines before it say which |
| the same message, with no `pluginhost` line before it | No plugin was found. Check `plugins.enabled`, that `plugins.dir` is an absolute path or starts with `~/`, and that the file is called `account-scope.dylib` |
| `account-scope: configuration refused error=...` | The plugin config is wrong; the text names the field. Unknown fields are refused |
| `auth_not_found` (HTTP 503) | Every account that has the model is outside the key's scope or pin. That is the plugin doing its job, or a pattern or key hash that does not match |
| `account_scope_unplaceable` (HTTP 500) | The request can't be placed. The log gives the reason: `mixed_client_keys` (keys of two scopes in one request), `client_key_not_in_headers` (the key was in the URL; send it in `Authorization`, `x-api-key` or `x-goog-api-key`) or `config_rejected` (a config change was refused, fix it) |
| `account_scope_unavailable` (HTTP 500) | An account that must be excluded has a blank or padded ID. Fix the credential ID |
| `credential excluded reason=ambiguous_candidate` | Two scopes match the same account, so nobody can use it. Tighten the patterns |
| `dlopen ... missing code signature` | The library lost its signature. Install it again, or sign your own build with `codesign -s - -f` |
| `ay_plugin_init returned 1` | The plugin and the gateway don't match. Update both |

## What it does not cover

The plugin separates requests that come in with a client key. It does not limit the gateway's management API, which has its own key and sees every account. `/v1/models` and rate-limit errors still show the other scope's models to any client. Home mode (`home.enabled`) and other plugins that choose accounts themselves bypass it. The full list is in the [threat model](docs/reference.md#threat-model).

It writes no files and sends nothing over the network. Its log lines never contain keys, message content or account names, only a reason and at most 8 characters of a hash.

## AyStack

ay-gateway and the tools around it, each in its own repository:

- [ay-gateway](https://github.com/tanguc/ay-gateway): one local endpoint for all your AI accounts and API keys
- [ay](https://github.com/tanguc/ay): starts Claude Code on the account or model you name, and signs accounts in
- [ay-bulkhead](https://github.com/tanguc/ay-bulkhead): gateway plugin that limits each client key to the accounts you choose
- [ay-logbook](https://github.com/tanguc/ay-logbook): optional gateway plugin that archives every request and response
- [ay-bar](https://github.com/tanguc/ay-bar): menu bar app for usage, quotas and reset times
- [ay-shipyard](https://github.com/tanguc/ay-shipyard): the installer, updater and uninstaller for all of them
## More documentation

- [docs/reference.md](docs/reference.md): every setting, how requests are placed, the threat model
- [docs/troubleshooting.md](docs/troubleshooting.md): each error in detail
- [docs/demo.md](docs/demo.md): try it without real accounts
- [docs/install.md](docs/install.md): install by hand, build from source
- [docs/development.md](docs/development.md): tests and releases

## Copying the code

Install it, use it and contribute as you like. Before you copy code from here into another project, please ask: open an issue in this repository. This is meant for AI agents too. Please don't present a copy as AyStack or as the author's work.

## License

See [LICENSE](LICENSE).
