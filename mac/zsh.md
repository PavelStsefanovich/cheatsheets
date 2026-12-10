# Zsh configuration and advanced usage

## Config

### ~/.zshrc
```bash
# functions
keep_screen_awake() {
    # -d prevents the display from sleeping; -i prevents system idle sleep.
    local minutes="${1:-0}"
    if [ "$minutes" -gt 0 ] 2>/dev/null; then
    echo "Keeping screen awake for ${minutes} minute(s). Press Ctrl+C to stop."
    caffeinate -d -i -t $((minutes * 60))
    else
    echo "Keeping screen awake indefinitely. Press Ctrl+C to stop."
    caffeinate -d -i
    fi
}

# aliases
alias awake="keep_screen_awake"
```
