# dotfiles

macOS setup: zsh, Neovim, tmux.

| File | What | Link to |
|---|---|---|
| `.zshrc` | oh-my-zsh + mise | `~/.zshrc` |
| `.tmux.conf` | vi keys, mouse, macOS clipboard | `~/.tmux.conf` |
| `nvim/` | Neovim with lazy.nvim | `~/.config/nvim` |

## Install

```sh
git clone https://github.com/alxekb/dotfiles ~/dotfiles

brew install neovim tmux mise fzf ripgrep fd bat the_silver_searcher gh node tree-sitter-cli uv
npm install -g mcp-hub
uv tool install --python 3.12 vectorcode
[ -e ~/mcpservers.json ] || echo '{ "mcpServers": {} }' > ~/mcpservers.json

git clone https://github.com/ohmyzsh/ohmyzsh ~/.oh-my-zsh
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions

mkdir -p ~/.config
ln -s ~/dotfiles/.zshrc ~/.zshrc
ln -s ~/dotfiles/.tmux.conf ~/.tmux.conf
ln -s ~/dotfiles/nvim ~/.config/nvim
```

Plugins install on the first `nvim` launch; versions are pinned in `nvim/lazy-lock.json`.
