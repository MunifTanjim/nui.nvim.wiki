# Strategies for closing the Popup

Depending on what your use case is, you probably want to setup some way for the popup window to close itself. Below are some common strategies. All of the examples below assume you have created a Popup window already, such as in the example at [lua/nui/popup](https://github.com/MunifTanjim/nui.nvim/tree/main/lua/nui/popup).

_**NOTE:**_ If the popup is not cleaned up properly with `popup:unmount()` when the window is closed, you may get undesired behavior such as an orphaned window border.

## Close on Lost Focus
This example will close the popup when it loses focus for any reason, including an explicit close or the user switching to another window:

```lua
  popup:mount()

  local event = require("nui.utils.autocmd").event
  popup:on({ event.BufLeave }, function()
    popup:unmount()
  end, { once = true })
```

## Close on Window Close
This example will close the popup when the inner window is closed, but not when it just loses focus. This is to cleanup after the user manually closes the window with `:q` or similar actions.

```lua
  popup:mount()

  local event = require("nui.utils.autocmd").event
  popup:on({ event.BufWinLeave }, function()
    vim.schedule(function()
      popup:unmount()
    end)
  end, { once = true })
```
Note that in this scenario, `popup:unmount()` needs to be scheduled with `vim.schedule` to avoid errors.


