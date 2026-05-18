+++
date = '2025-08-31T15:04:04-07:00'
draft = false 
title = 'NVimLSPSetup'
+++

## Config file. (called during init.lua)
```lua
local caps = vim.lsp.protocol.make_client_capabilities()
caps.offsetEncoding = { "utf-8", "utf-16" }   -- or { "utf-16" }
caps.textDocument.completion = caps.textDocument.completion or {}
caps.textDocument.completion.snippetSupport = true
caps.textDocument.completion.editsNearCursor = true

vim.lsp.config('clangd', {
  cmd = {
    [[C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\Llvm\x64\bin\clangd.exe]],
    '--background-index',
    '--clang-tidy',
    '--header-insertion=never',
    '--completion-style=detailed',
    '--all-scopes-completion',
    '--compile-commands-dir=C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH',
    '--log=verbose',
    -- MSVC/clang-cl discovery so system includes are resolved:
    '--query-driver=C:/Program Files/Microsoft Visual Studio/2022/*/VC/Tools/MSVC/*/bin/**/cl.exe;C:/Program Files/Microsoft Visual Studio/2022/*/VC/Tools/Llvm/bin/clang-cl.exe;C:/Program Files/LLVM/bin/clang-cl.exe',
    "--background-index",         -- build & persist project-wide index
  "--pch-storage=disk",         -- cache preambles on disk across sessions

    -- Use this ONLY if your DB is not at the project root:
    -- '--compile-commands-dir=C:/Users/antho/Desktop/AnthonysFolder/Games/pvh_landing/div/03/PVH',
  },
  filetypes = { 'c','cpp','objc','objcpp','h','hpp','hxx','hh','cc','cxx' },
  root_markers = { 'compile_commands.json', '*.uproject', '.git', '.clangd' },
  capabilities = caps,
})
print("Configed clangd lsp")
```
## After config
```lua
vim.lsp.enable('clangd')
-- Override handler to filter unwanted clangd errors
vim.lsp.handlers["textDocument/publishDiagnostics"] = function(_, result, ctx, config)
  if not result.diagnostics then return end

  -- Define suppress list: substrings to match against clangd messages
  local suppress_patterns = {
	  "No matching member function for call to 'CreateDefaultSubobject'",
	  "Base class '.*' has private copy constructor",
	  "Cannot initialize return object of type 'UObject %*'",
	  "with an expression of type 'UDeathEffect'",
	  "Cannot initialize object parameter of type 'IEnhancedInputSubsystemInterface' with an expression of type 'UEnhancedInputLocalPlayerSubsystem'",
	  "No viable conversion from 'struct FLogCategoryLogTemp' to 'const FLogCategoryBase'",
	  "Use of undeclared identifier 'GetController'; did you mean 'AController'",
	  "Use of undeclared identifier 'Super'",
	  "Static assertion failed due to requirement 'TIsArrayOrRefOfTypeByPredicate<const wchar_t",
	  "No member named 'GetCompileTimeVerbosity' in 'FLogCategoryLogTemp'",
	  "No member named 'IsSuppressed' in 'FLogCategoryLogTemp'",
	  "Cannot initialize object parameter of type 'IEnhancedInputSubsystemInterface' with an expression of type 'UEnhancedInputLocalPlayerSubsystem'",
	  "Use of undeclared identifier 'FindComponentByClass'",
	  "Incomplete type 'ULocalPlayer' named in nested name specifier",
	  "Out-of-line definition of '%*_Implementation' does not match any declaration in",
	  "Use of undeclared identifier 'HasAuthority'",
	  "No member named 'GetComponentByClass' in"
  }

  -- Filter diagnostics
  local filtered = {}
  for _, diagnostic in ipairs(result.diagnostics) do
    local keep = true
    for _, pat in ipairs(suppress_patterns) do
      if diagnostic.message:match(pat) then
        keep = false
        break
      end
    end
    if keep then
      table.insert(filtered, diagnostic)
    end
  end

  result.diagnostics = filtered
  vim.lsp.diagnostic.on_publish_diagnostics(_, result, ctx, config)
end

vim.keymap.set("n", "<leader>d", function()
  vim.diagnostic.open_float(nil, { focus = true, scope = "cursor" })
end, { desc = "Show diagnostic in floating window" })

vim.keymap.set('n', 'gd', function()
	vim.lsp.buf.definition()
end)

vim.diagnostic.config({signs=true, underline=true, severity_sort=true})

vim.keymap.set("n", "<leader>fd", function()
  diagnostics_virtual_text = not diagnostics_virtual_text
  vim.diagnostic.config({ virtual_text = diagnostics_virtual_text })
  print("Diagnostics virtual_text = " .. tostring(diagnostics_virtual_text))
end, { desc = "Toggle diagnostics virtual_text" })

vim.g.unrealnvim_debug = true
print("Enabled clangd LSP")
```
