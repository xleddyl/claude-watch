# claude-watch

![my-minimal-claude-code-statusline-config-v0-bw0th9wf90mg1](https://github.com/user-attachments/assets/05edca4f-749a-433b-b4da-262f840e0a1c)

## Installation

**1. Copy the script**

```sh
cp statusline-command.sh ~/.claude/statusline-command.sh
chmod +x ~/.claude/statusline-command.sh
```

**2. Merge `settings.json` into `~/.claude/settings.json`**

Add the `statusLine` block from `settings.json` into your existing `~/.claude/settings.json`. If you don't have one yet, copy it directly:

```sh
cp settings.json ~/.claude/settings.json
```

**Upgrading from an older version?** Remove the `PreToolUse` and `Stop` hooks that ran `fetch-usage.sh`, then delete `~/.claude/fetch-usage.sh`, `/tmp/.claude_usage_cache` and `/tmp/.claude_token_cache`.

## How it works

- **`statusline-command.sh`** — reads the JSON piped by Claude Code and renders two lines: model/folder/branch, then usage stats and context window. The 5h / 7d usage and reset times come from the `rate_limits` field Claude Code includes in that JSON, so no credentials are read and no extra API calls are made. When it runs inside a container it prefixes the first line with a `⬢ container` badge, detected through `/.dockerenv` or `$REMOTE_CONTAINERS`.
- **`settings.json`** — wires up the statusline command.

## Dependencies

- `jq`
- `git` (optional, for branch display)
