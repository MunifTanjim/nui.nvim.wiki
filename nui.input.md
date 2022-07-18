## Guides

### Implement Secret Input

```lua
local function apply_secret_input_conceal(input, options)
  options = options or {}
  if type(options.conceal_char) == "nil" then
    options.conceal_char = "*"
  end

  assert(input.bufnr and input.winid, "input is not mounted")
  assert(
    not options.conceal_char or vim.api.nvim_strwidth(options.conceal_char) == 1,
    "conceal_char must be a single char"
  )

  vim.api.nvim_win_set_option(input.winid, "conceallevel", 2)
  vim.api.nvim_win_set_option(input.winid, "concealcursor", "nvi")

  vim.api.nvim_buf_call(input.bufnr, function()
    vim.cmd(string.format(
      [[
        syn region SecretValue start=/^/ms=s+%s end=/$/ contains=SecretChar
        syn match SecretChar /./ contained conceal %s
      ]],
      options.prompt_length or 2,
      options.conceal_char and "cchar=" .. (options.conceal_char or "*") or ""
    ))
  end)
end
```

**Usage**:

```lua
-- conceal secret characters with `*`
apply_secret_input_conceal(input)

-- conceal secret characters with `x`
apply_secret_input_conceal(input, { conceal_char = "x" })

-- completely hide secret characters
apply_secret_input_conceal(input, { conceal_char = false })
```