# API Reference

## Objects

* [Component\<Cx\>](https://github.com/willothy/nvim-cokeline/wiki/Component)
* [Buffer](https://github.com/willothy/nvim-cokeline/wiki/Buffer)
* [TabPage](https://github.com/willothy/nvim-cokeline/wiki/TabPage)
* [Window](https://github.com/willothy/nvim-cokeline/wiki/Window)
* [History](https://github.com/willothy/nvim-cokeline/wiki/History)

## Functions

### cokeline.mappings

* [pick(goal)](https://github.com/willothy/nvim-cokeline/wiki)
* [by_step(goal, step)](https://github.com/willothy/nvim-cokeline/wiki)
* [by_index(goal, idx)](https://github.com/willothy/nvim-cokeline/wiki)

### cokeline.utils

* [get_hex(hlgroup, attr)](https://github.com/willothy/nvim-cokeline/wiki)
* [buf_delete(bufnr, wipe)](https://github.com/willothy/nvim-cokeline/wiki)

### cokeline.buffers

* [is_visible(bufnr)](https://github.com/willothy/nvim-cokeline/wiki)
* [get_current()](https://github.com/willothy/nvim-cokeline/wiki)
* [get_buffer(bufnr)](https://github.com/willothy/nvim-cokeline/wiki)
* [get_visible()](https://github.com/willothy/nvim-cokeline/wiki)
* [get_valid_buffers()](https://github.com/willothy/nvim-cokeline/wiki)
* [move_buffer(buffer, target)](https://github.com/willothy/nvim-cokeline/wiki)
* [release_taken_letter(bufnr)](https://github.com/willothy/nvim-cokeline/wiki)

### cokeline.tabs

* [update_current(tabnr)](https://github.com/willothy/nvim-cokeline/wiki)
* [fetch_tabs()](https://github.com/willothy/nvim-cokeline/wiki)
* [get_tabs()](https://github.com/willothy/nvim-cokeline/wiki)
* [get_tabpage(tabnr)](https://github.com/willothy/nvim-cokeline/wiki)

### cokeline.history

* [push(bufnr)](https://github.com/willothy/nvim-cokeline/wiki)
* [pop()](https://github.com/willothy/nvim-cokeline/wiki)
* [list()](https://github.com/willothy/nvim-cokeline/wiki)
* [iter()](https://github.com/willothy/nvim-cokeline/wiki)
* [get(idx)](https://github.com/willothy/nvim-cokeline/wiki)
* [last()](https://github.com/willothy/nvim-cokeline/wiki)
* [contains(bufnr)](https://github.com/willothy/nvim-cokeline/wiki)
* [capacity()](https://github.com/willothy/nvim-cokeline/wiki)
* [len()](https://github.com/willothy/nvim-cokeline/wiki)