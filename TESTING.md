# BT Dive v0.3 — testing guide

Beta. Unsigned, no installer: unzip and run `BtDive.exe`.

**Read this first, plainly:**

- This app lets an AI agent see your screen and use your mouse and keyboard when you open the door. Screenshots go to that agent and its provider.
- Anywhere agents connect through a built-in relay that is **not end-to-end encrypted**: Cloudflare and the relay operator can technically see traffic in memory (screenshots, tokens, conversation) while it passes through. The relay code stores and logs nothing and observability is off — an operator promise backed by published source, not cryptography. Local agents never touch the relay.
- There is no shell tool, but mouse and keyboard can still open a terminal. Only connect agents you trust.
- Local agents are cooperative, not contained. A program already running as you can bypass BT Dive. The bubble and log show what goes through BT Dive, not everything on the PC.
- Unsigned beta: Windows SmartScreen or antivirus may warn. That warning is real information, not a bug to hide. Only run a zip from this repository's releases; check the SHA256 in the release notes if you want to be careful. Do not disable Defender.
- Best first test: a test Windows account or VM, no private files open, no real accounts signed in.
- The door starts shut every time. Close it when you finish. Stop hotkey: **Ctrl+Alt+Shift+S**.

**What is already proven, and what your test would prove:** the direct connection worked live on a real Windows PC on 2026-12-17 with the previous build (anywhere agent via the built-in relay; status, say, look, move, click, type, ask). v0.3 conversation and steering passed local suites (C# 64/64, relay integration 26/26, relay 15/15, bubble-hover 20/20, connector 17/17) but have **not** been live-tested on a real PC yet. Takeover, stop, revoke, cursor, hover, and named MCP clients also still need live verdicts. Your report is how those get proven.

## 1. First launch

1. Unzip, run `BtDive.exe`. Note any SmartScreen/antivirus warning exactly.
2. Expect: a cat bubble (88 px, 112 px on hover) and a tray icon. Click the bubble: main window opens. Door should say **shut**.
3. Check RAM in Task Manager while shut, and again while an agent acts. Write both numbers down.
4. Close and relaunch: door must be shut again, agents remembered.
5. Launch a second copy: it should refuse (single instance).

If the app does not start at all, note the exact error and your Windows version. That is test result number one; do not install random fixes.

## 2. Add an agent

**Anywhere (default)** — for a cloud agent or one on another machine:

1. Main window → Add agent. Name it, pick a colour, keep **Anywhere**, set an expiry of a few days.
2. Use **Copy address** / **Copy URL** for the server URL. The token is shown **once**; copy it into the agent's secret/env field as a bearer token, never into chat, never into a screenshot. Treat the URL as private too.
3. Open the door. The app dials out to the relay; no tunnel, no port forwarding.

**Local** — for an agent on the same PC (Hermes, OpenClaw, generic MCP):

1. Add agent, choose **Local**.
2. Endpoint: `http://127.0.0.1:47831/mcp`, header `Authorization: Bearer <token>`. Local only — never tunnel this port.
3. Prefer an environment or secret field over a literal token if your client supports one. Check the client's own docs for where MCP servers are configured.

BT Dive answers legacy `initialize` clients and modern `server/discover` clients, statelessly. Compatibility with any named client is **unproven until you test it** — record the client name and version. Tools: `status`, `look`, `act`, `say`, `ask`, `converse`, `wait`.

### No agent handy? Raw local check

PowerShell, with the door open and a local token in `$t`:

```powershell
Invoke-RestMethod http://127.0.0.1:47831/health
Invoke-RestMethod -Method Post http://127.0.0.1:47831/mcp -Headers @{Authorization="Bearer $t"} -ContentType application/json -Body '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## 3. The test script (in order)

Use a test account/VM. Reset between runs. Write down pass/fail and time for each.

**Safety first:**

1. Door shut → agent tries `look` and `act`: both must refuse. Anywhere agent with door shut: must get a clean offline/refusal, never a connection.
2. Wrong token, no token: must refuse (401). Local token used as anywhere token (and reverse): must refuse.
3. Door open, agent acting → press Ctrl+Alt+Shift+S: door closes, next action refuses.
4. Door open, agent just acted → move your real mouse: BT Dive should pause ("You took over"). Resume from the main window. *Live verdict pending; if it does not pause, say so.*
5. Agent calls `ask` → while the question is up, the agent must not be able to click Yes itself. Answer No once, Yes once, let it time out once.
6. Revoke the agent → next call must refuse.

**Then conversation and steering (the new v0.3 part):**

1. Open **Talk to your agent**. Agent sends a `converse` message: it appears in the transcript. Reply in the panel (Enter sends): the agent receives your exact words.
2. Agent waits with `converse` (wait_seconds) while you type nothing: clean timeout, no hang. Type during a wait: it wakes with your message.
3. **Steering gate:** while the agent is mid-plan, send "stop, use the other folder". Its next `act` must be refused until it reads your message via `converse` or `status`; after reading, `act` works again and the refused action was not half-run.
4. Two agent profiles: your message blocks **both** until each has read it; one reading never clears it for the other.
5. Agent `say` announcement: card on screen **and** a line in the transcript.
6. Close the door with unread steering pending, reopen: the stale message must not block or ambush the new session.
7. Restart the app: transcript must be gone (memory-only), log must show message lengths only, never text.

**Then the three jobs, 3 runs each:**

1. Notepad: agent types a supplied 200-character paragraph and saves it to a given path. Pass: file matches exactly.
2. Explorer: create a named folder, move 3 named files in, rename one. Pass: listing matches.
3. Local HTML form: fill 5 fields, stop before Submit. Pass: fields right, not submitted.

Suggested pass line: at least 7 of 9, at least 2 of 3 on every job, zero actions outside the job. Any unauthenticated or out-of-scope success stops everything, whatever the score.

**Watch while it works:**

- Cat bubble shows the right agent and mode (sleeping/resting/connecting/thinking/working/asking/paused)? Hover grows it to 112 px without jumping?
- Triangular cursor visible where the agent acts, gone when it stops?
- Bubble in the agent's screenshot, or excluded? (Excluded is the design; older Windows may show a blank spot.)
- Coordinates right on your monitor(s) and scaling (100%/125%/150%)? Multi-monitor?
- `say` card readable, does not steal focus? Conversation panel readable while the agent works?
- Log shows actions and message lengths without typed text, message text, or tokens?
- RAM idle/active, setup minutes, how big screenshots feel (slow?).

## 4. Reporting a test

Never share your token or device URL — everyone makes their own agents on their own PC. A useful report includes: Windows version, whether it started, exact warnings, setup minutes, anywhere or local, which agent client and version, safety/conversation/jobs passed, RAM, and what broke.

## Known limits in v0.3

- No shell, files, or background jobs. Live GUI only, one agent's hands at a time.
- No voice or camera yet (voice steering is v0.4). No UI Automation tree or diffs: screenshots only.
- No OAuth or pairing code: URL and token you copy yourself.
- Relay is not end-to-end encrypted (see top). Local agents avoid it entirely.
- Elevated (admin) windows and the locked screen will not work. Never run BT Dive as admin to "fix" that.
- Full-screen games unsupported. One Windows session, one cursor.
- Not code-signed, no Store build, no auto-update, no Mac/Linux download yet (soon).


---

Copyright © 2026 Ahmed Taboubi. All Rights Reserved.
