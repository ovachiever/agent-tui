# agent-tui

A tiny CLI that lets AI agents control any terminal application through tmux.

Spawn a TUI, read the screen, send keys. That's basically it.

```bash
agent-tui spawn "vim file.txt" --session edit
agent-tui snapshot                    # see what's on screen
agent-tui press i                     # enter insert mode
agent-tui type "hello world"
agent-tui press Escape
agent-tui snapshot                    # verify the change
agent-tui kill
```

Works with vim, htop, any ncurses app. About 350 lines of bash.

## Why?

AI agents are blind to TUI state. They can run commands but can't see what's actually happening on screen. agent-tui gives them eyes (snapshots) and hands (keys).

This is especially useful for:

- **Autonomous AI loops** like [Ralph Wiggum](https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum) that need visual feedback
- **AI debugging AI**: spawn another AI's terminal session, watch what it does, intervene when it drifts
- **Automated TUI testing** in CI pipelines
- **Legacy tool integration**: agents that interact with terminal tools that will never get APIs

## Installation

```bash
# Clone the repo
git clone https://github.com/ovachiever/agent-tui.git

# Add to PATH (or copy to a directory already in PATH)
ln -s $(pwd)/agent-tui/agent-tui ~/.local/bin/agent-tui

# Or just run directly
./agent-tui --help
```

Requires `tmux`. Install with `brew install tmux` (macOS) or `apt install tmux` (Linux).

## Commands

### Session Management

```bash
agent-tui spawn <command> [--session <name>] [--size WxH]
agent-tui list
agent-tui kill [--session <name>]
agent-tui attach [--session <name>]   # prints attach command for debugging
```

### Screen Capture

```bash
agent-tui snapshot [--session <name>]           # plain text
agent-tui snapshot --lines                       # with line numbers
agent-tui snapshot --json                        # structured output
```

### Input

```bash
agent-tui press <key> [--session <name>]        # single key
agent-tui type <text> [--session <name>]        # literal string
agent-tui send <key>... [--session <name>]      # key sequence
```

### Waiting

```bash
agent-tui wait 1000                              # wait 1 second
agent-tui wait --text "pattern" [--timeout ms]  # wait for text to appear
agent-tui wait --stable [--timeout ms]          # wait for screen to stop changing
```

### Info

```bash
agent-tui size [--session <name>]               # get dimensions
agent-tui pid [--session <name>]                # get process ID
```

## Key Mapping

| Input | Description |
|-------|-------------|
| `Up` `Down` `Left` `Right` | Arrow keys |
| `Home` `End` | Navigation |
| `PageUp` `PageDown` | Page navigation |
| `Tab` `Shift+Tab` | Tab / reverse tab |
| `Enter` `Escape` `Space` | Common controls |
| `Backspace` `Delete` | Deletion |
| `F1` through `F12` | Function keys |
| `Ctrl+x` or `C-x` | Control combinations |
| `Alt+x` or `M-x` | Alt combinations |
| `/` `?` `:` etc | Literal characters |

## Session Resolution

When `--session` is omitted:
- If exactly one agent-tui session exists, it's used automatically
- If multiple exist, you'll get an error asking you to specify

Sessions are prefixed internally with `agent-tui-` to avoid conflicts with other tmux sessions.

## Examples

### Debug a TUI app

```bash
agent-tui spawn "my-app" --session debug
agent-tui snapshot --lines          # see initial state
agent-tui send Down Down Down       # navigate
agent-tui press Enter               # select
agent-tui snapshot                  # verify result
agent-tui kill
```

### Test vim workflow

```bash
agent-tui spawn "vim test.txt" --session vim
agent-tui wait 500
agent-tui press i
agent-tui type "hello world"
agent-tui press Escape
agent-tui type ":wq"
agent-tui press Enter
agent-tui wait --stable
```

### Wait for specific output

```bash
agent-tui spawn "npm test" --session test
agent-tui wait --text "PASS" --timeout 30000
echo "Tests passed!"
agent-tui kill
```

### Monitor a long-running process

```bash
agent-tui spawn "htop" --session monitor --size 200x60
while true; do
    agent-tui snapshot --json > /tmp/htop-state.json
    sleep 5
done
```

## The AI Agent Use Case

Picture this: you've got a Ralph loop churning through a feature backlog in one tmux session. In another session, a second loop whose only job is watching the first. It snapshots the worker every 30 seconds, looks for signs of trouble... stuck on the same error for 5 minutes? Looping on a failed test? The watcher can kill the stuck session and spawn a fresh one.

agent-tui makes that possible. Layered supervision where each level only needs to understand "is the thing below me making progress or not?"

## Default Terminal Size

Sessions spawn at 160x50 by default. Override with `--size`:

```bash
agent-tui spawn "htop" --size 200x80
```

Smaller = cheaper snapshots (fewer tokens). Bigger = more visible content.

## License

MIT
