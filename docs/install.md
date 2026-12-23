# Install by hand

The [one-command installer](../README.md#quick-start) downloads the gateway and this plugin, checks
them and keeps their versions matched. Use this page to install a release yourself or build from
source. Everything stays under your home directory and nothing needs `sudo`.

## Requirements

- macOS 12 or later. Checked on Apple silicon; Intel builds exist but are not tested.
- [ay-gateway](https://github.com/tanguc/ay-gateway), in the version named by the release's
  `compat.txt`. That is the pair the release was built and tested with. The plugin interface has not
  changed since gateway 0.2.0, so a nearby version may load, but only the named one is tested. Gateway
  0.1.x can't load the plugin, and neither can the `no-plugin` gateway archives for other systems.
- To build from source: Go 1.26.10 or later (the `go` line in `go.mod`) and the Xcode Command Line
  Tools, for the C compiler cgo needs: `xcode-select --install`. The full Xcode app is not required.

## From a release

Install the gateway first: [ay-gateway, install by hand](https://github.com/tanguc/ay-gateway/blob/main/docs/install.md).
Then download the latest plugin release:

```sh
cd "$(mktemp -d)"
URL=https://github.com/tanguc/ay-bulkhead/releases/latest/download
ARCH=$(uname -m | sed 's/arm64/aarch64/; s/x86_64/amd64/')
curl -fsSLO "$URL/checksums.txt"
curl -fsSLO "$URL/compat.txt"
FILE=$(awk '{print $2}' checksums.txt | grep "_darwin_$ARCH.tar.gz$")
curl -fsSLO "$URL/$FILE"
grep "$FILE" checksums.txt | shasum -a 256 -c -
grep gateway= compat.txt                          # the gateway version it was built for
~/.local/bin/ay-gateway -h 2>&1 | head -1         # the gateway version you have
```

If the two versions match, install it:

```sh
tar -xzf "$FILE" account-scope.dylib
mkdir -p ~/.local/share/ay-gateway/plugins
mv account-scope.dylib ~/.local/share/ay-gateway/plugins/account-scope.dylib
```

The release library is ad-hoc signed, not notarized. A download made with `curl` carries no quarantine
flag and loads as is.

Then add the plugin to the gateway config (see [Settings](../README.md#settings)) and restart the
gateway.

## From source

### Build

```sh
mkdir -p ~/src
cd ~/src
git clone https://github.com/tanguc/ay-bulkhead.git
cd ay-bulkhead
CGO_ENABLED=1 go build -trimpath -buildmode=c-shared -o bin/account-scope.dylib .
```

This writes `bin/account-scope.dylib` (the plugin) and `bin/account-scope.h` (a header Go generates, not needed). The file name matters: the gateway takes the plugin ID from the name without `.dylib`, and the config refers to it as `account-scope`.

### Sign

```sh
codesign -s - -f bin/account-scope.dylib
codesign --verify --verbose bin/account-scope.dylib
```

On Apple silicon the system refuses to load a library without a valid code signature, and the gateway reports `missing code signature` (see [Troubleshooting](../README.md#troubleshooting)). `-s -` is an ad-hoc signature: it needs no certificate and no Apple developer account, and it is enough because you built the file yourself. Go's linker already adds an ad-hoc signature, so this step re-seals the file and makes sure it is valid after any tool touched it. Do it again after every rebuild or any change to the file.

### Copy it into place

```sh
mkdir -p ~/.local/share/ay-gateway/plugins
cp bin/account-scope.dylib ~/.local/share/ay-gateway/plugins/account-scope.dylib
```

## How the gateway finds the plugin

- `plugins.dir` in the gateway config is the root. A leading `~` is expanded to your home directory. A relative path is not resolved against the config file or the home directory but against the working directory of the gateway process, so always write an absolute path or `~/...`. The default is the relative `plugins`.
- The gateway reads `<dir>/darwin/arm64/` first, then `<dir>/` itself (`darwin/amd64` on Intel). Any `*.dylib` in either place is a plugin. The flat layout above works; so does `<dir>/darwin/arm64/account-scope.dylib`.
- Keep one copy. Once a plugin loads, the gateway deletes other files with the same plugin ID in those two places, and it keeps its own working copy in a `.shadow` directory inside `plugins.dir`.
- Only files ending in `.dylib` count, so `account-scope.dylib.new` is ignored, which the [Update](#update) steps use.

## Update

For a release, repeat [From a release](#from-a-release) for the gateway and the plugin, then restart the gateway. For a source build, rebuild the plugin when you upgrade the gateway or pull a newer plugin:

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

Then restart the gateway the way you normally run it, for example stop the process and start it again. A restart is what picks up the new library; look for `plugin registered plugin_id=account-scope` in its log afterwards. If you upgrade the gateway first and the plugin is too old for it, the gateway won't start while `require` is set (see [Troubleshooting](../README.md#troubleshooting)).

## Uninstall

Order matters, because `plugins.require` makes the gateway refuse to start whenever the plugin is not
active.

1. Stop the gateway.
2. In the gateway config, remove `account-scope` from `plugins.require` and delete the `plugins.configs.account-scope` block.
3. Delete the library, and the gateway's working copy:

```sh
rm ~/.local/share/ay-gateway/plugins/account-scope.dylib
rm -r ~/.local/share/ay-gateway/plugins/.shadow
```

4. Start the gateway.

Skip step 2 and the gateway refuses to start while `require` still names `account-scope`, whether the library is missing or only the config block is. Do step 2 halfway, with the library gone and `require` removed but the block left in place, and the gateway starts and logs nothing about it: every scope is gone and nothing says so. Remove `.shadow` only if no other plugin uses the directory.
