# pi-coder-settings
Configuration files for PI coder agent

## PI config files

Place files in `config/pi` in `~/pi/agent`

## wezterm

Place `config/wezterm/.wezterm.lua` in your home directory

## Running pi read-only

- Install bubblewrap

```bash
sudo apt install bubblewrap
```

- Run pi in read-only mode

```bash
pi-safe() {
  bwrap \
    --ro-bind / / \
    --dev-bind /dev /dev \
    --proc /proc \
    --tmpfs /tmp \
    --bind "$HOME/.pi" "$HOME/.pi" \
    --chdir "$PWD" \
    pi "$@"
}
```

