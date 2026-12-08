# Pannonico for Neovim

> **Pre-1.0 development notice:** Pannonico is under active development. Until version 1.0.0, public contracts and user-visible behavior may change between releases. Expect breaking changes while the program and distribution model are being stabilized.

Use Neovim 0.12 or a newer 0.x release. Pannonico uses Neovim's built-in
LSP client to start a server when you open a file in a marked project.
The plugin acquires its pinned server and Wasmtime runtime directly.
Report compatibility failures through the issue tracker.

## Install the prerequisites

Install Git and a supported Neovim release before you add the plugin. The
installation examples and maintained acceptance host use Neovim 0.12.6;
they do not impose a patch-version ceiling. Pannonico also uses the platform
download and archive commands listed below.

### Windows

Install Git and the supported Neovim release from PowerShell:

```powershell
winget install --exact --id Git.Git
winget install --exact --id Neovim.Neovim --version 0.12.6
```

Open a new terminal after installation, then verify Git, Neovim, Windows
PowerShell, and the Windows `tar` command:

```powershell
git --version
nvim --version
powershell.exe -NoProfile -Command '$PSVersionTable.PSVersion'
tar --version
```

The Neovim configuration file is
`%LOCALAPPDATA%\nvim\init.lua`, normally
`C:\Users\<username>\AppData\Local\nvim\init.lua`.

### macOS

Install Homebrew from <https://brew.sh> if it is not already installed. Then
install Git and Neovim:

```sh
brew install git neovim
```

Verify every required command:

```sh
git --version
nvim --version
curl --version
tar --version
```

The Neovim configuration file is `~/.config/nvim/init.lua`.

### Linux

On Debian, Ubuntu, or WSL, install the host commands first:

```sh
sudo apt-get update
sudo apt-get install -y git curl tar
```

Install the official Neovim 0.12.6 archive for the machine's architecture.
Use this block on x86-64:

```sh
curl --fail --location --remote-name \
  https://github.com/neovim/neovim/releases/download/v0.12.6/nvim-linux-x86_64.tar.gz
sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz
sudo ln -sf /opt/nvim-linux-x86_64/bin/nvim /usr/local/bin/nvim
```

Use this block on ARM64 instead:

```sh
curl --fail --location --remote-name \
  https://github.com/neovim/neovim/releases/download/v0.12.6/nvim-linux-arm64.tar.gz
sudo tar -C /opt -xzf nvim-linux-arm64.tar.gz
sudo ln -sf /opt/nvim-linux-arm64/bin/nvim /usr/local/bin/nvim
```

Verify every required command:

```sh
git --version
nvim --version
curl --version
tar --version
```

The Neovim configuration file is `~/.config/nvim/init.lua`.

## Install Pannonico

Add the newest immutable tag on the supported `0.8.x` line through Neovim's
built-in package manager, then configure the plugin:

```lua
vim.pack.add({
  {
    src = 'https://github.com/vx-rs/pannonico-neovim',
    version = vim.version.range('0.8'),
  },
})

require('pannonico').setup()
```

Restart Neovim after the initial install. On first setup, Pannonico downloads
and verifies its pinned LSP WASM and Wasmtime runtime. Run
`:checkhealth vim.pack` to diagnose package installation.

Create either `pannonico.yaml` or `.pannonico` at the project root. Open an
HTML or Markdown file below that root, then run `:PannonicoStatus` to confirm
that the Pannonico LSP client started.

## Use Pannonico in Neovim

Pannonico supplies LSP results and Neovim supplies their editor UI. With the
minimal configuration above, Neovim does not open the completion menu
automatically.

To request completion, enter Insert mode in an HTML or Markdown file and type
a Pannonico template path such as:

```gotemplate
{{ .data.site.
```

Press `Ctrl-X`, then `Ctrl-O`. Neovim shows matching structural keys from the
project data. Use `Ctrl-N` and `Ctrl-P` to move through the menu, then press
`Ctrl-Y` to accept the selected item.

![Pannonico completion suggestions in Neovim](media/neovim-completion.png)

To open the completion menu automatically after Pannonico's dot, slash, or quote triggers, add
this block before `require('pannonico').setup()` in `init.lua`:

```lua
vim.opt.completeopt = { 'menuone', 'noselect', 'popup' }

vim.api.nvim_create_autocmd('LspAttach', {
  callback = function(event)
    local client = vim.lsp.get_client_by_id(event.data.client_id)

    if client
      and client.name == 'pannonico'
      and client:supports_method('textDocument/completion')
    then
      vim.lsp.completion.enable(true, client.id, event.buf, {
        autotrigger = true,
      })
    end
  end,
})
```

Restart Neovim after changing `init.lua`. The automatic menu appears only in
supported Pannonico template expressions. It does not trigger for ordinary
HTML, CSS, or JavaScript dots.

For example, type `{{template "` to see partial names and directories, then
continue with `shell/` to see its children. Pannonico also completes layout
selectors, `get`/`has` dotted keys, `index` exact keys, `pageIs` page names,
translation fallback languages and date tokens. Hover explains known references
and source files without showing data values. YAML/JSON configuration and data
buffers attach to the same project server.

Markdown inline, fenced, and indented code remains literal documentation, so
Pannonico does not return template completion, hover, definitions, or
diagnostics inside it. The same applies inside an HTML wrapper marked with
`pannonico-verbatim`. Language features resume in live source after the
literal region.

Pannonico also provides these LSP features:

- Place the cursor on a Pannonico path and press `K` to show hover information.
- Run `:lua vim.lsp.buf.definition()` on a path with one known source to jump
  to its definition.
- Save the file to receive compiler diagnostics for configuration/data,
  frontmatter, template syntax and definite missing references. Run
  `:lua vim.diagnostic.open_float()` to read the explanation. Saving a correction
  clears the finding. CLI/MCP builds also check rendered output, which editor
  indexing does not produce.
- Run `:PannonicoStatus` to count active clients or `:PannonicoRestart` to
  restart them.

## Runtime management

The adapter downloads the exact pinned `pannonico-lsp.wasm` and official
Wasmtime 51.0.0 archive with `curl` on macOS/Linux or PowerShell on Windows. It
verifies each archive and selected executable by byte length and SHA-256,
extracts only the expected runtime member with `tar`, and enables Neovim's
built-in LSP client for HTML, Markdown, YAML and JSON. Runtime files stay in Neovim's data
directory; Wasmtime's compilation cache stays in Neovim's cache directory.

A separate Wasmtime installation is not required. Pannonico does not select a
`wasmtime` executable from `PATH`; it uses the downloaded and verified 51.0.0
runtime unless an exact local override is configured. If another Wasmtime
version is already installed, it can remain on the machine. You do not need to
downgrade or remove it.

For offline use on macOS or Linux, both local files must exactly match the
plugin pins:

```lua
require('pannonico').setup({
  lsp_wasm_path = '/absolute/path/to/pannonico-lsp.wasm',
  wasmtime_path = '/absolute/path/to/wasmtime',
})
```

Use Windows long-bracket strings for Windows paths:

```lua
require('pannonico').setup({
  lsp_wasm_path = [[C:\absolute\path\to\pannonico-lsp.wasm]],
  wasmtime_path = [[C:\absolute\path\to\wasmtime.exe]],
})
```

The local files must match the releases pinned by the plugin. Use
`:PannonicoStatus` and `:PannonicoRestart` for lifecycle diagnosis. Failed
managed downloads are errors. Verify the download and archive commands listed
for the host above, then rerun rather than replacing the pinned URLs or
checksums.

Wasmtime is not bundled or republished. Pannonico selects official Wasmtime
51.0.0 under `Apache-2.0 WITH LLVM-exception`; see
<https://github.com/bytecodealliance/wasmtime/releases/tag/v51.0.0>.

Report plugin issues at <https://github.com/vx-rs/pannonico-neovim/issues>.
Report suspected vulnerabilities privately at
<https://github.com/vx-rs/pannonico/security/advisories/new>.

## License

New releases use Sustainable Commercial License 1.0. You may use Free features for commercial
work if your business or freelance practice had less than USD 10,000 in total
turnover in its last completed financial year. At USD 10,000 or more, or to use
any Pro feature, you need a paid Pro license. You can also buy Pro to support
the project. Previously published betas keep the terms supplied with them.
Read [Sustainable Commercial License 1.0](https://github.com/vx-rs/pannonico-neovim/blob/master/LICENSE).
