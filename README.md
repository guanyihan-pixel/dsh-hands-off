# dsh-hands-off

A fourth permission preset for DeepSeek Harness: **never ask again inside the boundary — and never step outside it.**

## Author's note

Let me be honest up front: **I am not sure this is actually useful.**

It adds no capability. The whole plugin is one permission preset — it pins two knobs DSH already has into one combination: keep the sandbox at `workspace-write`, set the approval policy to `never`. After installing, your permission picker has one more option, "Hands-off". That is all it does.

I built it because I wanted the gear between "confirm everything" and "hand over the machine". The stock workspace-write preset stops at the edge to ask, which is correct and also means I miss it constantly when I am away from the desk. Full access never asks, but a bad call costs whatever is on the machine. What I wanted was the third thing: **never ask, and never widen.**

The risk, stated plainly: it does **not** make the agent smarter, it only stops it from waiting on you. Out-of-bounds operations fail immediately, the failure lands in the transcript, and nobody tells you — no notification, no retry. If you do not read the log afterwards, the agent may retry a denied operation a few times, route around it, or hand back an incomplete result.

So if you try it, I would like to hear whether it helped: did the whole run actually get through unattended, or did you just trade "click allow" for "read an error"? That feedback decides whether this thing deserves to exist more than a star does.

## The problem

The stock "workspace-write" preset only prompts when you hit the boundary. In practice that means: you hand the agent a batch of work, it reaches for one file outside the workspace halfway through, and the whole run parks on an approval dialog while you are in a meeting.

Removing the boundary instead ("Full access") is the other extreme: one bad judgement call and the blast radius is the entire machine.

## What it does

Selecting **Hands-off** keeps the sandbox at `workspace-write` and switches the approval policy from `ask` to `never`:

- **Inside**: the workspace, the platform temp directory, and any extra writable roots you configured — read, write, edit, run, no prompts at all.
- **Outside**: instead of waiting for you, the operation **fails immediately** with an error. The agent reports it in the transcript; you decide afterwards whether to grant more room.

`never` in DSH is a deterministic *deny*, not an automatic allow. So this preset **widens no boundary whatsoever** — it only removes the waiting.

## Versus "Full access"

| | Interrupts you | Can write | On stepping outside |
|---|---|---|---|
| workspace-write (stock) | yes, at the edge | the workspace | waits for approval |
| **Hands-off (this plugin)** | never | still the workspace | **fails immediately** |
| Full access (stock) | never | the whole machine | there is no "outside" |

Full access takes the wall down. Hands-off locks the door and stops asking.

## Who it is for

Good fit:

- A whole batch of work that should not need you watching: bulk edits, test runs, docs, a codebase sweep.
- You have checked that the workspace is enough room, and you accept out-of-bounds steps failing instead of asking.
- Unattended hours (overnight, off-hours) where you plan to read the transcript the next day.

Poor fit:

- Work that needs system settings, global package installs, drivers, or writes outside the workspace — those fail immediately rather than asking you.
- Work that calls databases or external write APIs: network reach is unchanged, but when you are away, failures only land in the log.
- "Run it, then tell me when it is done": this plugin sends no notification.
- The first run on a new workspace: start with the manual preset and watch whether the agent actually steps over the line.

## Install

```bash
dsh plugin --profile <profile> add github:guanyihan-pixel/dsh-hands-off
```

Or look for **dsh-hands-off** in the plugin market once the listing is live.

## Use

- Pick **Hands-off** in the permission picker, or run `/permission hands-off`
- Go back to per-call confirmation with `/permission workspace-write`
- Switching affects the current session only; new sessions start from your default preset

## Limitations

- Only composes the two sandbox knobs: tool set, network reach and process visibility are unchanged.
- On Windows, extra writable roots apply to Harness file tools only; shell commands outside the workspace remain sandboxed.
- There is no "run silently, notify afterwards" middle gear: denials are recorded, not announced.
- If a DSH release renames the `permission` row or changes the built-in preset table, this package needs a matching update.

## Uninstall

Remove `dsh-hands-off` from the plugin page; the picker returns to the three stock presets.

## License

MIT
