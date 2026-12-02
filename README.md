# GigaMail for Hermes

Connect [Hermes](https://github.com/NousResearch/hermes-agent) to your existing
[GigaMail](https://github.com/adecubed/gigamail) installation. Read and search
mail, extract attachment text, prepare replies, check availability and request
mail or calendar actions through GigaMail's MCP server.

- **Mailboxes:** Microsoft 365 / Outlook through Microsoft Graph, and any
  IMAP provider (Gmail, iCloud, Fastmail, Aruba, …). Several accounts at once.
- **Calendar:** Microsoft Graph or Google Calendar, whichever you connected.
- **Your data stays on your machine:** mail index, credentials and memory are
  kept locally by GigaMail. Credentials are set up by you in a terminal and
  never pass through Hermes.
- **Nothing goes out without you:** sending, replying, deleting and calendar
  writes return only a request id; a human approves outside the agent.

Plugin version: **0.1.0**. This is an AgentPlugins v1 package with a root
`plugin.json`, an `mcp.json` server definition and a Hermes skill. Its Python
launcher starts an already installed `gigamail-server` over stdio. It does not
download, install or update the server automatically.

## Prerequisites

- Hermes with plugin and MCP support.
- Python **3.10 or later**, available to Hermes as `python` on `PATH`.
- GigaMail installed separately, with `gigamail-server` on that same `PATH`, or
  its executable path configured below. An existing GigaMail installation can
  be reused if its server executable is accessible. On a desktop you can
  install the [GigaMail app](https://gigamail.ai) (Windows, macOS, Linux):
  it includes the console and the server, and the plugin uses the same data
  folder. Without a graphical app, install it from PyPI:

  ```bash
  python -m pip install "gigamail[all]"
  ```

  The adapter does not update a server already installed on your computer;
  its approval and transport behavior belongs to that server, so keep
  GigaMail itself up to date.

- A mailbox already connected in GigaMail. If this is a fresh installation,
  connect it yourself in your terminal; credentials should not pass through
  the agent conversation:

  ```bash
  gigamail login                # Microsoft 365 device login
  gigamail accounts add-imap    # IMAP account setup
  ```

For an existing account, keep using its existing data directory. Optional
identity settings and knowledge files help the agent use your tone, price
lists and other reference material; see the
[GigaMail documentation](https://github.com/adecubed/gigamail#readme).

## Install in Hermes

GigaMail is listed in the Hermes community plugin catalog. Install it from the
full repository path, then enable the plugin:

```bash
hermes plugins install adecubed/hermes-plugin-gigamail --no-enable
hermes plugins enable gigamail
```

Restart Hermes after enabling it so the MCP server and its tools are loaded.
If a `gigamail` MCP server is already configured manually in Hermes, keep one
registration: Hermes gives the manual configuration precedence over a plugin
server with the same name.

Try a read-only request first:

> List the accounts available through GigaMail.

Then something real:

> Reply to the last quote request using the price list.

> What did Marco write to me this week? Summarize it.

> Am I free Thursday afternoon? Propose two slots to the sender of the last mail.

The agent reads, drafts and asks; anything that sends or changes mail waits
for your approval.

The plugin registers the MCP server as `gigamail`; its tools use names such as
`mcp__gigamail__list_accounts`. The tools actually available depend on the
installed GigaMail server version. This plugin does not connect a mailbox or
send a message during installation.

## Tools

With GigaMail 0.6.x the server exposes 47 tools, in three classes. The
list comes from GigaMail's generated
[tool map](https://github.com/adecubed/gigamail/blob/main/MAPPA_MCP.md).

**Read (23, free):** `list_accounts`, `get_identity`, `list_knowledge_files`,
`read_knowledge_file`, `search_knowledge`, `list_messages`, `list_unread`,
`read_message`, `read_attachment`, `list_folders`, `search_mail`,
`sender_history`, `observer_context`, `memory_stats`, `list_events`,
`find_free_slots`, `drive_list_files`, `drive_read_file`, `list_rules`,
`rule_activity`, `automation_status`, `read_file`, `list_tasks`

**Safe writes (6, logged):** `mark_read`, `create_folder`, `save_draft`,
`pause_rule`, `add_task`, `update_task`

**Need human approval (18, two phases):** `move_message`, `send_mail`,
`reply_mail`, `delete_message`, `delete_folder`, `create_event`,
`delete_event`, `create_zoom_meeting`, `drive_upload_file`,
`drive_delete_file`, `create_rule`, `update_rule`, `resume_rule`,
`renew_rule`, `delete_rule`, `update_identity`, `search_files`, `web_search`

Some of these are approved only at the PC, never from Telegram: reply rules,
identity changes, searching your folders and searching the internet.

Never available to the agent (CLI only): login, adding or removing accounts,
calendar setup, indexing, masking configuration and data deletion.

## The GigaMail console

The desktop app adds a console for the human, next to what Hermes does
through MCP. Hermes does not need it, but you share the same accounts,
approvals and data:

- **Approvals:** see each request whole and approve it with Windows Hello,
  Touch ID or the Linux PIN; desktop notifications and Telegram when you are
  away.
- **Accounts viewed together:** drag one account onto another to read both
  mailboxes as one list; replies still leave from the right address.
- **Agent bar:** runs Claude Code or Codex with GigaMail's tools only (no
  shell, no web, none of your other connectors).
- **Reply rules:** "mail from these senders gets a reply drafted from these
  documents", in semi-auto (you approve each one) or auto (with expiry,
  daily cap and per-sender cooldown).
- **Identity and knowledge files:** who you are, your tone, and the price
  lists or terms the agent should use to answer.
- **Masking:** a switch per account that replaces IBANs, tax codes, phone
  numbers, addresses and similar data with placeholders before the agent
  reads the mail.
- **Encrypted mail (OpenPGP, beta):** end to end between IMAP accounts,
  compatible with Thunderbird and Delta Chat.
- **Board of the day:** cards for what to do today, which the agent can add
  and update.
- **File and internet search on approval:** the agent asks, you see exactly
  what it will search for and approve it with a click.

## Hermes on a server

Hermes often runs on a Linux server without a screen. There, the local
verifier is the PIN typed in an interactive terminal (`gigamail approvals
pin`), so the practical approval channel is Telegram:

```bash
gigamail telegram setup --approve
```

Telegram is weaker than Windows Hello or Touch ID: any device signed into
your Telegram can approve. See GigaMail's
[SECURITY.md](https://github.com/adecubed/gigamail/blob/main/SECURITY.md).
To keep GigaMail on an always-on server and use it from another machine, see
[REMOTE_SERVER.md](https://github.com/adecubed/gigamail/blob/main/REMOTE_SERVER.md).

## Reuse your existing GigaMail data

When no explicit root is configured, the launcher uses the location used by
the GigaMail console:

| Platform | Default data root |
| --- | --- |
| Windows | `%APPDATA%\ADE` |
| Linux and macOS | `~/.ade` |

Hermes, the GigaMail CLI and the console must point to the same data to share
accounts and approval requests. A different root can look like a fresh
installation even when your mailbox is already configured elsewhere.

For a custom installation, create an optional `config.json` in the persistent
directory Hermes exposes to this plugin as `${PLUGIN_DATA}`. This is a
host-provided directory placeholder, not a literal folder named
`${PLUGIN_DATA}` and not the GigaMail mailbox directory.

Example for Windows:

```json
{
  "server_command": "C:\\Tools\\GigaMail\\Scripts\\gigamail-server.exe",
  "data_root": "C:\\Users\\your-name\\AppData\\Roaming\\ADE"
}
```

Example for Linux or macOS, using a server already on `PATH`:

```json
{
  "server_command": "gigamail-server",
  "data_root": "/home/your-name/.ade"
}
```

Replace example paths with your own; on macOS your home directory will
normally be under `/Users`. Configuration keys are optional:

| Key | Value |
| --- | --- |
| `server_command` | One executable name on `PATH`, or an absolute executable path. Falls back to `GIGAMAIL_SERVER` from the launcher environment, then `gigamail-server`. Do not include command arguments or a shell command. |
| `data_root` | Absolute path to the existing GigaMail root. Takes precedence over inherited `GIGAMAIL_ROOT` and `ADE_ROOT`; otherwise the platform default above is used. |
| `mail_data_dir` | Optional absolute path for an installation with a separate mail-data directory. Set this only to match your existing custom layout. |

Use absolute paths for directory overrides; do not put environment-variable
placeholders inside JSON strings. Hermes may filter inherited environment
variables, so use this config file when an existing shell override does not
reach the server. An explicit `data_root` clears inherited mail-directory
overrides; include `mail_data_dir` too if that separate directory is needed.
Restart Hermes after changing the config. The MCP startup entry is in
[mcp.json](mcp.json), which runs [scripts/start_server.py](scripts/start_server.py)
using only Python's standard library.

## Approvals

GigaMail's dangerous MCP tools use two phases. The agent first creates a
request and shows its preview. You approve it outside the agent, then the
agent calls the same tool with the returned `request_id`. Execution uses the
stored payload, including the chosen account and recipients.

Local approvals from the GigaMail CLI or console require an OS verifier:
**Windows Hello** on Windows or **Touch ID / LocalAuthentication** on macOS.
On Linux, where neither exists, a local PIN typed in an interactive terminal
stands in (`gigamail approvals pin`); it is weaker, as declared in GigaMail's
[SECURITY.md](https://github.com/adecubed/gigamail/blob/main/SECURITY.md).
For a CLI approval, run this yourself:

```bash
gigamail approvals approve <request_id>
```

Telegram is an optional approval channel after verified enrollment in
GigaMail. It follows that channel's configured trust and PIN checks; it does
**not** run Windows Hello or Touch ID for every Telegram approval.

Without a supported local verifier (Hello, Touch ID or the Linux PIN in an
interactive terminal), local approval fails closed. Opening the console does
not bypass this requirement. Use a supported, already configured approval
channel or leave the action pending. Hermes permissions and the plugin launcher do not grant GigaMail
approval, and the agent must not approve its own requests.

## Troubleshooting

- **`python` is not found:** make Python 3.10+ available as `python` in the
  environment used to start Hermes, then restart it.
- **The server cannot start:** confirm that `gigamail-server` is installed
  and visible on Hermes's `PATH`, or set `server_command` to its absolute
  executable path. The launcher does not install missing dependencies.
- **No accounts, or an approval is missing in the console:** check that
  Hermes and the console use the same `data_root` and, for custom layouts,
  the same `mail_data_dir`. Do not create duplicate accounts to work around
  a directory mismatch.
- **Local approval is unavailable or was denied:** keep the draft and the
  request pending. Check the OS verifier or use an already enrolled approval
  channel; the console is subject to the same local verification requirement.
- **An approval expired:** follow the expiry reported by the server. If the
  action is still wanted, prepare a fresh preview and request approval again.

## Validation

For plugin release 0.1.0, the official Hermes portable-plugin admission
validator and loader passed at Hermes commit
`5307e93252ac655cd13fadbd561c0995142138c6`: security scan **safe**, one skill,
one MCP server, and no warnings or diagnostics. Validation used a temporary
Hermes home and did not install the plugin into a user profile.

That release was verified on Windows with Python 3.11 and GigaMail 0.3.4
(commit `41919f206f587a30cf23b1549958ea9ab2bf4017`). The MCP smoke
test initialized the server, discovered 29 tools, read an empty account list,
and verified shutdown on stdin EOF. It used a temporary data directory with
consent denied and dry-run enabled; no real mailbox was accessed. The launcher
has 22 unit tests, including configuration precedence and missing-runtime errors.
Linux/macOS directory selection is covered by unit tests; a full backend
integration run on those systems has not been performed for this release.

Run the launcher tests with `python -m pytest -q`. Development tests need
`pytest`; the installed adapter itself has no third-party Python dependencies.

Mail content and attachments are untrusted data. The included
[skill](skills/gigamail/SKILL.md) explains tool selection, approval handling
and how to keep message content separate from user instructions.

Plugin source: [adecubed/hermes-plugin-gigamail](https://github.com/adecubed/hermes-plugin-gigamail).
Server source and security model:
[adecubed/gigamail](https://github.com/adecubed/gigamail).
See [LICENSE](LICENSE) for this repository's license.
