# Neovim release

## Release history

### Unreleased

- Include Sustainable Commercial License 1.0 in the Neovim distribution.

### 0.8.0

- Select Pannonico LSP 0.8.0 and Wasmtime 51.0.0.
- Keep Neovim 0.12 as the minimum. Use Neovim 0.12.6 for maintained
  acceptance.

### 0.7.2

- Select Pannonico LSP 0.7.1, which preserves saved compiler diagnostics after
  equivalent or delayed full-text synchronization.
- Retain the Neovim 0.12 minimum and verified Wasmtime 48.0.1 runtime.

### 0.7.1

- Keep the Neovim 0.12 minimum and accept newer 0.x minor and patch versions.
  The former equality check rejected every later minor before setup.
- Retain Pannonico LSP 0.7.0 and the verified Wasmtime 48.0.1 runtime.

### 0.7.0

- Select Pannonico LSP 0.7.0 with the WASI stdin fix for idle sessions.
- Translate structured protocol URI fields between host and guest paths while
  preserving URI-like text in document contents and language-feature results.
- Update installation and public-tag readback examples to the 0.7 release line.

### 0.6.0

- Select Pannonico LSP 0.6.0 and synchronize YAML and JSON project inputs.
- Add completion and hover for project references and compiler diagnostics
  that remain available when a project cannot finish loading.
- Ignore Pannonico-like source inside Markdown code and
  `pannonico-verbatim` wrappers while retaining language features in live
  source.

The initial release is `0.5.0`. Later Neovim-only changes increment the Neovim
patch version without forcing unrelated tracks to use the same patch number.

Every Pannonico LSP release requires a new Neovim plugin release:

## Prerequisites

Install [Neovim 0.12.6](https://github.com/neovim/neovim/releases/tag/v0.12.6)
and [Wasmtime 51.0.0](https://github.com/bytecodealliance/wasmtime/releases/tag/v51.0.0)
from their official release assets.
The named Neovim patch is the maintained test host, not an upper compatibility
limit. Newer 0.x minor and patch hosts are eligible on a best-effort basis.
Neovim normally resolves from `PATH`; use `PANNONICO_NVIM` only for a verified
executable that is not on `PATH`. Select the versioned Wasmtime regular file,
not a convenience symbolic link:

```sh
"${PANNONICO_NVIM:-nvim}" --version
"$HOME/.local/opt/wasmtime-51.0.0/wasmtime" --version
```

The release build reads the exact version from `scripts/wasmtime-release.json`
and selects that user-local regular file automatically. Set
`PANNONICO_TEST_WASMTIME` only on an alternate acceptance host.

## Build and publish

```text
npm run release:build -- neovim <plugin-version> <lsp-version>
npm run release:neovim -- <plugin-version>
```

The build command requires `tar`, builds the source-only candidate, and runs it
unchanged through the headless installed scenario. A failure retains
`failure.json` and process logs below `.local/test-results/neovim/runs/`; a
successful run removes its run directory.

Pannonico's canonical editor LSP is `pannonico-lsp.wasm`. This plugin executes
it through the repository-pinned, verified Wasmtime release and never resolves
a mutable latest runtime. When the runtime pin changes, update every host
archive identity, acquisition contract, protocol/editor/host acceptance, and
documentation together. A native Pannonico LSP fallback requires a separately
approved architecture change.

The release publishes the reviewed `pannonico-neovim` source commit and signed
tag. Neovim has no central marketplace or publisher account.

## Verify the public tag on Windows

After publication, verify that Neovim can resolve the new public tag through
the same `0.8` version range users install. Use an unused `NVIM_APPNAME` so the
check cannot reuse an existing plugin checkout or managed runtime:

```powershell
$env:NVIM_APPNAME = 'pannonico-release-readback'
$config = Join-Path $env:LOCALAPPDATA "$env:NVIM_APPNAME\init.lua"
New-Item -ItemType Directory -Force (Split-Path $config) | Out-Null
notepad $config
```

Put this configuration in the new `init.lua`:

```lua
vim.pack.add({
  {
    src = 'https://github.com/vx-rs/pannonico-neovim',
    version = vim.version.range('0.8'),
  },
})

require('pannonico').setup()
```

Start Neovim once and let the initial installation finish. Exit, start Neovim
again with the same `NVIM_APPNAME`, open an HTML or Markdown file in a project
containing `pannonico.yaml` or `.pannonico`, and run `:PannonicoStatus`. The
client must start from the public versioned checkout. Do not substitute a local
checkout, a branch, or rebuilt candidate files for this destination readback.

When the check is complete, clear the test setting in that PowerShell session:

```powershell
Remove-Item Env:NVIM_APPNAME
```
