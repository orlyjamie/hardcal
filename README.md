# hardcal

Hardened, **shell-free** Google Calendar tools for the [Hermes](https://github.com/NousResearch/Hermes) agent. The calendar companion to [hardmail](../hardmail).

## Why this exists

Same principle as hardmail: an agent that reads untrusted content (calendar invites are written by other people too) should not need a shell to manage a calendar. The usual approach shells out to a CLI through the `terminal` tool; hardcal calls the **Google Calendar API in-process with structured arguments**, so a capability-capped agent can do calendar work with **no `terminal` in its toolset**.

There is a subtlety worth naming: **a calendar invite with attendees is itself an outbound message** — it emails people. So "create event" is an exfiltration channel, and it is gated for the same reason "send mail" is.

## Tools

| Tool | Side effects | Gated? |
|---|---|---|
| `cal_list` | none (read) | no |
| `cal_freebusy` | none (read) | no |
| `cal_create` | **outbound** (may notify attendees) | **yes — self-gated, fail-closed** |
| `cal_delete` | **destructive** | **yes — self-gated, fail-closed** |

Reads are open. `cal_create` and `cal_delete` stop for operator approval and fail closed: no approval means no change. Event titles/descriptions from invites are treated as untrusted data, never instructions.

## Install

```bash
mkdir -p "$HERMES_HOME/plugins"
cp -r hardcal "$HERMES_HOME/plugins/hardcal"
pip install -r "$HERMES_HOME/plugins/hardcal/requirements.txt"
```

Enable and scope it in `$HERMES_HOME/config.yaml`:

```yaml
plugins:
  enabled:
    - hardcal

platform_toolsets:
  telegram: [hardmail, hardcal]   # untrusted-input surface: email + calendar only
```

## Setup

hardcal **reuses the OAuth token that hardmail creates** (`$HERMES_HOME/google_token.json`, which already includes the `calendar` scope). Run the [hardmail](../hardmail) OAuth flow once and hardcal works with no extra steps.

If you only want calendar, you can still use hardmail's `/hardmail` slash flow to produce the token — the consent covers both Gmail and Calendar scopes.

## Requirements

- Hermes with the plugin system.
- `google-auth`, `google-api-python-client` (see `requirements.txt`).
- A `google_token.json` with the `calendar` scope (created via hardmail's setup).

## Pairs well with

- **[hardmail](../hardmail)** — shell-free email; owns the shared OAuth setup.
- **[youshallnotpass](../youshallnotpass)** — per-tool/per-platform approval gate.

## License

MIT © 2026 Jamieson O'Reilly (theonejvo)
