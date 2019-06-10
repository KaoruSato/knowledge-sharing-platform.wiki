# Ctags
Go to top directory in the project, and type in command line as follows:
 
`$ ctags -R .`

Generate a file: **tags**.

`<C-]>`   Jump to the definition

`<C-t>`   Go back to the function call

# Gtags

Go to top directory in the project, and type in command line as follows:
 
`$ gtags -v`

Generate 3 files: GPATH, GRTAGS, GTAGS.

If you are using Git, above 3 files should be in **.gitignore** directory.

In **~/.vimrc**, I added the following lines

`nnoremap <C-h> :Gtags -f %<CR>`   Display all functions in the editing file

`nnoremap <C-j> :GtagsCursor<CR>`   Jump to definition

`nnoremap <C-n> :cn<CR>`   move in quicklist tab

`nnoremap <C-p> :cp<CR>`   move in quicklist tab

`nnoremap <C-g> :Gtags`    short cut for grep

The followings are also important commnad in gtags:

`<C-g> -g "A STRING"`   Grep a string

`<C-o>`   Return to the origin of jump