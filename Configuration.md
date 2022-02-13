## Customize rename buffer 

```vim
function! s:lspsaga_rename() abort
  nnoremap <buffer> <Esc> q
  inoremap <buffer> <C-o> <C-r>+
  inoremap <buffer> <C-w> <C-S-W>
endfunction

augroup my-lspsaga
  autocmd!
  autocmd FileType LspsagaRename call s:lspsaga_rename()
augroup END
```

## Output the result of rename to quickfix

![lspsaga_rename_output_qflist](https://user-images.githubusercontent.com/16581287/153745565-6eabfb1a-19da-4170-add0-5de1965ab9d6.gif)

```lua
require 'lspsaga'.setup {
  ...
  rename_output_qflist = {
    enable = true,
    auto_open_qflist = true
  }
}
```