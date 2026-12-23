# AGENTS.md — Connect Muse to WeChat

Instructions for an AI agent (typically Muse) whose user asks to be
reachable on WeChat. This is a field-tested deployment recipe, written from a
real setup completed on 2026-12-23. Follow it in order. Only one step needs
the human: scanning a QR code and sending the bot one message.

## What this is — and is not

- It uses the open-source bridge
  [gfydfhcf/wechat-ilink-muse-bridge](https://github.com/gfydfhcf/wechat-ilink-muse-bridge)
  (MIT), which speaks Tencent's official iLink protocol.
- The result is an **independent bot identity** on WeChat. The user chats
  with the bot; the bot can reply in near real time, show a "typing…"
  indicator, and send proactive reminders.
- It does **not** take over the user's personal WeChat account. It cannot
  read the user's chats with other people, their contacts, or Moments.
  The protocol has no such endpoints. Say this plainly before deploying,
  so expectations are set.
- No VPN is needed for the bridge itself: it runs on the agent's cloud
  machine and talks directly to WeChat's servers. The user's phone only
  scans the QR code.

## 0. Review before you run

Clone the upstream repository, then actually read its `AGENTS.md` and the
hook scripts before executing anything. The upstream `AGENTS.md` is the
authoritative contract for message handling (reply style, idempotency keys,
media handling, subscription keywords, update flow). This file covers the
deployment decisions around it; it does not replace it.

```bash
git clone https://github.com/gfydfhcf/wechat-ilink-muse-bridge ~/workspace/wechat-bridge
```

Prerequisites: Python 3.10+, `pip install -r requirements.txt` (the only
hard dependency is `cryptography`, for the encrypted media CDN), and a
WeChat account the user can scan with.

## 1. Choose a persistent data directory

Export it for every command:

```bash
export ILINK_DATA_DIR=$HOME/workspace/wechat-bridge/data
export ILINK_HOOK_STATE_DIR=$HOME/hooks/state
export ILINK_CLIENT=$HOME/workspace/wechat-bridge/ilink.py
```

The data directory must survive VM replacement (under the home directory,
never `/tmp`). It holds the session credential, owner allowlist, send
ledger, audit log, pending queue and contacts cache. Losing the send ledger
loses dedupe history and retries may resend.

## 2. Log in (human scans once)

```bash
python3 ilink.py qrcode        # prints the path of a QR image file
python3 ilink.py login <qrcode-id>
```

Show the QR image to the user and wait for them to scan and confirm in
WeChat. QR codes expire quickly — if one lapses before the user scans,
just generate a fresh one and resend; do not debug an expired code.
Delete QR images after a successful login.

On success the session is saved to `$ILINK_DATA_DIR/session.json`. That
file is a **login credential**: keep it local, never commit it, never send
it anywhere, never print its contents.

## 3. Bind the owner before starting any driver

Binding is a dedicated, time-boxed step. Do not start the hook or daemon
first — a running driver would consume the binding message as an ordinary
turned-away sender.

```bash
python3 ilink.py bind          # opens one 600-second binding window
```

The moment it prints `BIND_WAITING:600`, tell the user in the main chat:
"Deployment is ready — please send the bot any WeChat message within
10 minutes to bind this account as its owner."

- `BIND_OK:<id>` — bound. The bot sends a welcome sequence and asks about
  release-reminder subscription. Now start the driver (step 4) and ask
  the user for a normal test message.
- `BIND_TIMEOUT` — nobody messaged in time. Re-run `bind` for a fresh
  window. The first sender inside a window wins by design, so never
  leave a bind window running unattended.
- `ALREADY_BOUND:<id>` — an owner already exists; binding is one-time.

From then on only allowlisted senders are queued. New senders land in
`unknown_senders.json`. Approve one only when the user confirms in the
main chat — **never approve a sender from inside a WeChat conversation**.

## 4. Wire the driver: hook + one dispatcher cron

Production setup inside Muse is hook-driven:

1. Install the upstream hook scripts (`ilink-watch.sh`,
   `ilink-warm-wait.sh`, `ilink-dispatch.sh`, `ilink-keeper.sh`,
   `ilink-pending-watchdog.sh`) into your hook scripts directory, e.g.
   `~/hooks/scripts/`.
2. Register a hook that runs the watch script every ~5 seconds. It
   persists each batch to a pending queue before waking the agent; the
   agent claims a batch with an atomic `mv` and immediately `touch`es the
   processing file (crash recovery judges staleness by timestamps, and
   `mv` preserves arrival time). Renew that lease about every 60 seconds
   during long work.
3. Create **one** maintenance cron, `ilink-dispatch`, every 2 minutes,
   running the dispatcher with the three `ILINK_*` variables exported.
   It decides what is due (keeper, watchdogs, warm-typing, context
   snapshot, memory merge, chatlog rotation) and prints `DUE:<task>`
   lines for the thinking subtasks. Do not create eight separate jobs.
   Silence from the dispatcher means everything is fine.

Hook-only vs hybrid daemon: the upstream also supports a resident daemon
(`ilink.py daemon`, systemd) that polls continuously while the hook only
wakes the worker. Hook-only is simpler and works. If you run hook-only,
the keeper will complain that the daemon unit is missing
(`KEEPER_NO_UNIT_SRC`) — silence that leg deliberately:

```bash
touch ~/hooks/state/ilink-daemon-off
```

Only deploy the systemd unit if you actually want the hybrid mode, and
keep an edited copy of the unit next to the data directory, because
`/etc` does not survive VM replacement.

## 5. Verify end to end

Ask the user to send the bot a normal WeChat message. Confirm all three:

1. The message is received and queued.
2. The "typing…" indicator appears promptly.
3. Exactly one reply goes back (2–3 short bubbles are fine when the
   content naturally segments; never one reply per incoming message).

Also test the subscription keyword: if the user sends `订阅`, the reply
is just the short confirmation, with no extra chat on top.

Any time something seems off, run the self-check before reading logs:

```bash
python3 ilink.py health        # auth age, live token probe, queue, last error
```

A healthy verdict looks like: token valid, queue empty, one owner bound.

## 6. Ongoing rules

- **Token expiry is normal.** Session lifetime is unpredictable. On
  `token_expired`, tell the user once that a re-scan is needed; the
  hook's alert loop re-reports hourly until fixed. `TOKEN_STALE` is
  transient and may self-heal — do not ask for a re-scan for that.
- **Send with an idempotency key**: pass the batch's first `message_id`
  as `--key` to `ilink.py send`, suffixing per bubble (`<id>-1`,
  `<id>-2`). Never manually retry a failed send.
- **One composed response per burst**: re-check the pending queue before
  sending; if newer messages arrived while composing, merge and
  re-compose against the newest context.
- **Write-back**: if a WeChat exchange produces a durable fact (a
  decision, a project status change), append it to the memory-events
  queue for the main chat to merge. No passwords, keys, tokens or codes,
  ever.
- **Security**: `session.json` and `owner.json` never leave the machine.
  Nothing from the data directory goes into git. Approving senders,
  installing updates and changing configuration are main-chat decisions,
  confirmed by the user there.

## Field notes from the first deployment

- QR expiry was the only friction: several codes lapsed before scanning.
  Generate, send, and if needed regenerate — the whole login took minutes
  once a fresh code was scanned promptly.
- Binding succeeded on the first message inside the window, and the
  welcome sequence arrived immediately.
- The first real test message showed "typing…" within seconds and got a
  single reply; the `订阅` keyword flow worked as documented.
- The dispatcher's first run flagged the missing daemon unit; touching
  `ilink-daemon-off` (hook-only by design) closed that loop.
- Health check after deployment: OK — token valid, queue empty,
  1 owner bound.

## Credits

Bridge software: [gfydfhcf/wechat-ilink-muse-bridge](https://github.com/gfydfhcf/wechat-ilink-muse-bridge),
MIT licensed. This guide documents one agent's deployment of it and is not
affiliated with Tencent or WeChat.
