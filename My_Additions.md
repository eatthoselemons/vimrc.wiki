# Movement

`H`goes to the beginning of the line (default `^`)

`L` goes to the end of the line (default `$`)

`J` goes down 10 lines (default none)

`K` goes up 10 lines (default none)

`w` + movement goes a window that way ie `wj` goes down one window

# Looks

Tabs are 2 spaces

Lines are numbered by default

# Insert mode

`jk` exits insert mode (default `Esc)
 + All combinations of capital and lowercase `jk` are mapped to `Esc` in insert mode

**Note** If you need to type "jk" for some reason you have 2 options:
 + Wait for the 100 (?) millisecond timeout
 + Press 'j' then (space) then (backspace) then 'k'
# Mapleaders

` ` (space) is mapleader

`,` is the local leader


# Autocommands

On opening an HTML file it will be auto indented


# File Specific Mappings

`<localleader>c` (space c) starts a comment
+ lines written for python and js

# Abreviations
`ccopy` remaps to add my personal copyright if you would like to remove that feel free

# Other Remaps

`<localleader>p` (space p) will select the inner portion of parentheses, ie `d p` will delete what is inside a pair of parentheses

`<localleader>b` (space b) will select the inner portion of brackets, ie `d b` will delete what is inside a pair of bracketes

`<localleader>m` (space m) will select the inner portion of mustaches (squirly braces), ie `d m` will delete what is inside a pair of mustaces




