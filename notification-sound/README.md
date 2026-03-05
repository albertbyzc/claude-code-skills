# Notification Sound for Claude Code

Play a system sound whenever Claude Code needs your attention — permission confirmations, questions, or task completions. Never miss a prompt again while multitasking.

## Problem

When using Claude Code, it often pauses to ask for permission, request input, or report completion. If you're working in another window, you won't notice until you switch back — wasting time.

## Solution

This skill configures Claude Code hooks to play an audio alert whenever it needs your attention:

- **`Notification` hook** — Fires when Claude needs your input (permission dialogs, questions)
- **`Stop` hook** — Fires when Claude finishes a response and waits for your next instruction

## Installation

### macOS

Copy the following into `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Glass.aiff"
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Glass.aiff"
          }
        ]
      }
    ]
  }
}
```

**Want a different sound?** Replace `Glass.aiff` with any file in `/System/Library/Sounds/`:

| Sound | File |
|-------|------|
| Glass (default) | `Glass.aiff` |
| Ping | `Ping.aiff` |
| Pop | `Pop.aiff` |
| Purr | `Purr.aiff` |
| Submarine | `Submarine.aiff` |
| Hero | `Hero.aiff` |
| Funk | `Funk.aiff` |

Or use any custom `.aiff` / `.mp3` / `.wav` file:

```json
"command": "afplay /path/to/your/custom-sound.mp3"
```

### Linux

Replace `afplay` with `paplay` (PulseAudio) or `aplay` (ALSA):

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "paplay /usr/share/sounds/freedesktop/stereo/bell.oga"
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "paplay /usr/share/sounds/freedesktop/stereo/bell.oga"
          }
        ]
      }
    ]
  }
}
```

### Windows (Git Bash / WSL)

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "powershell.exe -c \"[System.Media.SystemSounds]::Asterisk.Play()\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "powershell.exe -c \"[System.Media.SystemSounds]::Asterisk.Play()\""
          }
        ]
      }
    ]
  }
}
```

## How Hooks Work

Claude Code supports several hook events:

| Event | When it fires |
|-------|--------------|
| `Notification` | Claude sends a notification or needs user input |
| `Stop` | Claude finishes responding and waits for next instruction |
| `PreToolUse` | Before a tool call is executed |
| `PostToolUse` | After a tool call completes |
| `UserPromptSubmit` | When the user submits a prompt |

This skill uses `Notification` + `Stop` to cover all scenarios where Claude pauses for user interaction.

The `matcher` field is left empty (`""`) to match all events regardless of content. You can set a regex pattern to filter specific notifications if needed.

## Merging with Existing Settings

If you already have a `~/.claude/settings.json` with other configurations, merge the `hooks` section into your existing file. For example:

```json
{
  "permissions": {
    "allow": ["WebSearch"]
  },
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Glass.aiff"
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Glass.aiff"
          }
        ]
      }
    ]
  }
}
```

## Uninstall

Remove the `Notification` and `Stop` entries from the `hooks` section in `~/.claude/settings.json`.

## License

MIT
