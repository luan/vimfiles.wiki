## General

Command | Action
--------|-------
`⏎` | Save current buffer
`<space>` | Clear highlighted search
`\` | Toggle NERDTree
`\|` | Reveal current file in NERDTree
`,f` or `⌃p` | Fuzzy find file
`,b` | Fuzzy find buffer
`,,` | Go to last file
`:A` or `,.` | Go to alternate file (test file/implementation)
`:AV` | Open alternate file in vertical split
`:AS` | Open alternate file in horizontal split
`:AT` | Open alternate file in a new tab
`yf` | Copy current filepath to clipboard
`⌃]` or `g<Left-Click>` | Go to definition *(need tags to be generated)*
`⌃w ]` | Open definition in horizontal split *(need tags to be generated)*
`g]` | List all definitions *(need tags to be generated)*
`⌃t` or `:pop` | Pop tag stack (go up a level)
`:tag` | "Push" tag stack (go down a level)

## Golang

Command | Action
--------|-------
`:Gotags` | Generate `ctags` for current project
`:GotagsGlobal` | Generate `ctags` for all go code in `GOPATH` and `GOROOT`

## Ruby

Command | Action
--------|-------
`:Ctags` or `:Rtags` | Generate `ctags` for current project
`,t` | Run tests using `vipe` *(needs [vipe](http://github.com/luan/vipe) to be running)*
`,T` | Run focused tests using `vipe` *(needs [vipe](http://github.com/luan/vipe) to be running)*