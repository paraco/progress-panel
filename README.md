# progress-panel

A mod that shows the progress of Claude Code work.

- **Progress panel** (a pane beside the Claude desktop app): a step timeline, percent complete, **elapsed time** (updated every minute, stops when the work is done), and **model and token use per step**.
- **Progress Widget** (an optional floating macOS window): gathers **every session** running on this computer as cards, showing the number of active sessions, background tasks, steps that need your action (blinking yellow), and per-session elapsed time, tokens, model, context and cost, plus your account usage limits (5-hour and 7-day).

## Install

From the prompt of a Claude Code session:

```
/plugin install progress-panel --marketplace paraco/progress-panel
```

Answer `y` when asked whether to add the marketplace, then choose the install scope.

From a shell:

```bash
claude plugin install progress-panel --marketplace paraco/progress-panel
```

## Usage

- `/progress` opens the progress panel.
- Following its bundled skill (`progress-panel`), Claude fills the panel with the `progress_update` tool during multi-step work. Each time a step is set to `running`, the tokens of the responses that follow are counted against that step, per model (subagents included).
- The app's task list is copied to the widget automatically.

## Progress Widget (macOS, optional)

Built with Swift (needs Xcode or the Command Line Tools).

```bash
./widget/build.sh            # creates ~/Applications/Progress Widget.app
```

Then open it with `/progress-widget`. Session records are written to `~/.claude/progress-panel/sessions/<session-id>.json`, and the widget reads only that folder (it uses no network).

## Development

```bash
claude plugin validate .
claude plugin test .
```

## License

MIT
