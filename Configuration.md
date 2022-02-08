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