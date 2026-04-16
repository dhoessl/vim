# vim

Install vim like i do

## Role Variables
### defaults
```
---
vim_users: []
vim_basic_plugins:
  - name: "tpope/vim-sensible"
  - name: "scrooloose/syntastic"
  - name: "bluz71/vim-moonfly-colors"
    options: "'as': 'moonfly'"
  - name: "NLKNguyen/papercolor-theme"
  - name: "morhetz/gruvbox"
  - name: "sjl/badwolf"
  - name: "itchyny/lightline.vim"
  - name: "junegunn/goyo.vim"
  - name: "vim-python/python-syntax"
  - name: "pearofducks/ansible-vim"
    options: "'do': './UltiSnips/generate.sh'"

vim_default_colorscheme: "gruvbox"
vim_enable_fold: false
vim_plugin_pandoc: false
vim_plugin_nerdtree: false
vim_plugin_jinja2_syntax: false
vim_plugin_instant_markdown: false
...
```
### host file
```
---
vim_users:
  - home_path: "/home/dhoessl"
    user: "dhoessl"
    plugin_pandoc: true
    plugin_nerdtree: true
    plugin_jinja2_syntax: true
    plugin_instant_markdown: true
    plugin_ansible: true
  - home_path: "/root"
    user: "root"
...
```


## Example Playbook

```
---
- hosts: "localhost"
  roles:
    - role: "vim"
      tags: "vim"
...
```

## License

GPL-3.0
