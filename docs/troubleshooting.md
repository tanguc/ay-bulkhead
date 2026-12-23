# Troubleshooting

Start with the gateway log: `grep -E 'pluginhost|account-scope' ~/Library/Logs/ay-gateway/gateway.out.log` (`ay-gateway.out.log` in the same folder if you installed by hand). When the plugin can't load or refuses its config, and `require` is set, the last line is:

```
failed to build proxy service: ay: required plugins are not active: account-scope
```

The lines before it say why.

`dlopen ... missing code signature`: the library is unsigned, which Apple silicon refuses. Run `codesign -s - -f` on it (see [Sign](install.md#sign)), copy it again, and start the gateway. A library copied through a tool that strips signatures loses it.

`ay_plugin_init returned 1`: the plugin and the gateway disagree on the C interface version (`ABIVersion`), or the gateway passed no host table. Rebuild the plugin against the gateway version you run: check out the plugin release that names your gateway in its `compat.txt`, then follow [Update](install.md#update).

`account-scope: configuration refused error=...` followed by `plugin.register failed: account-scope: invalid configuration`: the plugin config is invalid. The `error=` text says which field, for example `default_scope must be a lower-case scope name`. `config does not parse as the expected YAML object` means an unknown field or a wrong type (the plugin rejects unknown fields). With `require` set, the gateway then refuses to start; without it, it serves with no isolation.

`required plugins are not active` with no `pluginhost` line at all: the gateway found no plugin. Check that `plugins.enabled` is true, that `plugins.dir` is an absolute path or `~/...` (a relative one is read from the gateway's working directory, which changes with how you start it), and that the file is named `account-scope.dylib` in `plugins.dir` or `plugins.dir/darwin/arm64`.

Gateway refuses to start after you removed the plugin: `require` or the config block is still in the config. See [Uninstall](install.md#uninstall).

`account_scope_unplaceable` (HTTP 500): the plugin could not tell which scope the request belongs to, so it refused instead of guessing. The log line next to it has the reason: `client_key_not_in_headers` (the client key was sent as `?key=` or `?auth_token=` in the URL, send it in `Authorization`, `x-api-key` or `x-goog-api-key`), `mixed_client_keys` (the headers carry keys from different scopes or pins), `config_rejected` (a reconfigure was refused and every request is rejected until a valid config arrives). The full rules are in Classification.

`account_scope_unavailable` (HTTP 500), reason `candidate_id_not_excludable`: a credential that must be excluded has a blank or padded ID, which the gateway can't exclude reliably. Fix the credential ID.

`account-scope: credential excluded reason=ambiguous_candidate` in the log (a warning, not a rejection): two scopes' globs match the same credential, so no request can use it and a model only it serves answers `auth_not_found`. Tighten the globs so each credential matches one scope.

`auth_not_found` (HTTP 503) on a model you expected to work: it is the normal answer when every credential that serves the model is outside the key's scope or pin. Check which scope the key hash is listed under, and that the globs match the credential IDs (config API-key credentials look like `openai-compatibility:<provider>:<hash>`; file credentials use the path relative to the auth dir).

The key hash does not match: compute it exactly as the gateway stores the key, `printf %s "$KEY" | shasum -a 256`. `echo` adds a newline and gives a different hash.
