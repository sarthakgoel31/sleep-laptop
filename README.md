# Sleep Laptop

**Claude Code agent that puts your Mac to sleep on command.**

## What It Does

A minimal agent that executes `pmset sleepnow` to immediately put a Mac to sleep. Designed for the end of long-running background workflows -- when a build finishes, a deploy completes, or a batch job wraps up, this agent lets Claude Code shut the lid for you instead of leaving the machine running idle overnight.

## Capabilities

- **Immediate sleep** -- Triggers macOS sleep via `pmset sleepnow`. No delays, no confirmation dialogs.
- **Natural language triggers** -- Responds to "sleep laptop", "sleep mac", "go to sleep", or "sleep now".
- **Background task companion** -- Pair it with any long-running agent workflow: "Run the full test suite and then sleep the laptop when it's done."

## How to Use

1. Copy `sleep-laptop.md` into your `.claude/agents/` directory.

Then in Claude Code:

```
"Sleep the laptop"
"Run the deployment and then put the Mac to sleep"
"Go to sleep"
```

## Architecture

There is no architecture. The agent runs one command:

```bash
sudo pmset sleepnow
```

That is the entire implementation. It exists as a named agent so it can be referenced naturally in conversation and chained after other agents complete their work.

## Built with Claude Code
