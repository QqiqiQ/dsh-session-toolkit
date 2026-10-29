# DSH Session Toolkit

Adds two buttons to the DSH conversation header, plus a retry action on interrupted turns:

| Button | What it does |
| --- | --- |
| ⇄ Workspace | Moves the current session into another registered workspace (optionally archiving the original) |
| ◈ Preset | Switches the Agent preset of the current session — **including sessions that already started** |
| ↻ Retry | Appears on a turn that ended in error / interrupted / aborted; re-runs the last request **without sending a new message** |

All three are things the browser half cannot do alone, so the plugin also runs a small host-side part.

## Install

From the plugin market (search for "Session Toolkit"), or by hand:

```powershell
dsh plugin --profile web add https://github.com/QqiqiQ/dsh-session-toolkit/releases/latest/download/dsh-session-toolkit.tgz
```

The same files are on npm as [`@qqiqiq/dsh-session-toolkit`](https://www.npmjs.com/package/@qqiqiq/dsh-session-toolkit)
— the market entry installs the release tarball, so this is just a second source for the same package:

```powershell
dsh plugin --profile web add @qqiqiq/dsh-session-toolkit
```

Then restart `dsh web`.

## Known limits

- A migration produces a **new session id**; the original history is untouched. To get it back, unarchive
  the source session in its original workspace.
- Switching the preset changes the system prompt and tool catalog of the next request, so the provider's
  prefix cache is invalidated from the first token. While a turn is running the route answers
  `session-busy`.
- Switching the preset does not switch the model: model choice belongs to the session, not to the preset.
- Retry re-runs the failed request, so the output tokens are paid again; the input side stays cached
  because the surface is byte-identical. A retry after `aborted` likewise replays the last user message.
- The in-turn question card only appears for failures the automatic retry budget already gave up on, and
  only where the question channel has an answerer (the GUI); elsewhere the failure behaves as before.

## License

MIT
