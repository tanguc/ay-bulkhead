# Reference

The plugin's config sits under `plugins.configs.account-scope` in the gateway config. The
[README](../README.md#settings) has a full example.

- [Turning the plugin on](#turning-the-plugin-on)
- [Scopes](#scopes)
- [Pins](#pins)
- [Classification](#classification)
- [Threat model](#threat-model)

## Turning the plugin on

- `plugins.enabled: true` turns plugin loading on. It is off by default in the gateway.
- `plugins.dir` is where the gateway looks for `account-scope.dylib`. See [How the gateway finds the plugin](install.md#how-the-gateway-finds-the-plugin).
- `plugins.require: ["account-scope"]` makes the plugin mandatory. If it is missing, can't be loaded, or refuses its config, the gateway does not start, and if it stops being active later every request gets HTTP 503. Without `require`, all of those only log a warning and the gateway serves with no isolation at all. Keep it set.
- `plugins.configs.account-scope` holds the plugin's own config. Unknown fields make it invalid, and an invalid config counts as not active.

## Scopes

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
- The pin key can share a request with values in no list, such as an upstream token in `Authorization`, as long as the gateway authenticated the pin key. See [Classification](#classification).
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
