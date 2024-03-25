# What is chezmoi

Chezmoi is best explained [here](https://www.chezmoi.io/).

In short, chezmoi is a tool to manage dotfiles accros multiple devices.

# How to use chezmoi

If you never used it on your machine, use `chezmoi init` in order to create chezmoi source directory and git repository.

Pull and apply the updates with `chezmoi update`

Edit your dotfiles as you would normally. When you are done, you can use

```txt
chezmoi add </path/to/file>
```

Example : `chezmoi add ~/.config/nvim`

For any other operation have a gander at the [documentation](https://www.chezmoi.io/user-guide/daily-operations/)