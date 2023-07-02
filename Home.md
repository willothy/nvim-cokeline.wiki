Welcome to the nvim-cokeline wiki!


## Configuration recipes

### Focus mappings by @psmolak:

<details>

<summary>From <a href="https://github.com/willothy/nvim-cokeline/issues/59">#59</a></summary>

Instead of setting up new keybinding for each buffer number separately in a loop, we could use `count` variable like so:
 
 ```lua
 vim.keymap.set('n', '<tab>', function()
   return ('<Plug>(cokeline-focus-%s)'):format(vim.v.count > 0 and vim.v.count or 'next')
 end, { silent = true, expr = true })
 ```
 
Now whenever we precede `Tab` with a count, we will go directly to that buffer. Otherwise the `Tab` will just move to the next buffer in a list. 

</details>