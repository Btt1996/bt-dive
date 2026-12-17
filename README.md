<p align="center">
  <img src="assets/bt-dive-logo.svg" width="148" height="148" alt="BT Dive app icon: blue BT shape with a play triangle on a creamy square">
</p>

<h1 align="center">BT Dive™</h1>

<p align="center">by <strong>Ahmed Taboubi</strong> · a BT product</p>

<p align="center"><strong>One door for every compatible AI agent on your Windows PC. Talk to it while it works. Watch it live. Stop it instantly.</strong></p>

<p align="center">
  <a href="../../releases/tag/v0.3"><strong>Download v0.3</strong></a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#talk-to-your-agent">Conversation</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="https://www.patreon.com/c/AhmedTaboubi"><strong>Support on Patreon</strong></a>
</p>

<p align="center"><strong>BETA · v0.3</strong></p>

<p align="center">AI computer use for Windows · MCP server · agents anywhere or on your PC · visible cat bubble and cursor · free conversation with steering</p>

<p align="center">
  <a href="../../releases/tag/v0.3"><img src="https://img.shields.io/badge/Windows_x64-Download_v0.3_beta-2F7CFF?style=for-the-badge" alt="Download BT Dive v0.3 beta for Windows x64"></a>
  <a href="#coming-soon"><img src="https://img.shields.io/badge/macOS_DMG-Soon-667085?style=for-the-badge" alt="BT Dive macOS DMG coming soon"></a>
  <a href="#coming-soon"><img src="https://img.shields.io/badge/Linux-Soon-667085?style=for-the-badge" alt="BT Dive for Linux coming soon"></a>
</p>

---

AI can use computers now. The next question is simpler, and more important:

**Who controls the door?**

BT Dive is an independent Windows app built around that question. Instead of giving every AI company its own separate way into your PC, it gives you **one named, visible, revocable door** for compatible MCP agents. A cat bubble shows who is acting and what mode they are in. A triangular cursor shows where. A conversation panel lets you talk to the agent in plain words while it works — and your words outrank its plan. You open the door, you close it, and a stop hotkey is always there.

> **BT Dive is in beta.** v0.3's conversation build passed its full local test suites (C# 64/64, relay integration 26/26, relay 15/15, bubble-hover 20/20, connector 17/17), and the direct connection was proven live on a real Windows PC on 2026-12-17 with the previous build: an agent connected from anywhere through the built-in relay — no Tailscale, no SSH — and status, say, look, move, click, type, and ask all worked. **The v0.3 conversation itself has not yet been live-tested on a real PC.** The download is unsigned. Test it first in a VM or a separate Windows account, and please report what actually happens.

## Why now?

Computer-use agents moved from demos to real desktops. BT Dive is independent, is not affiliated with any model company, and asks a different question: what if the door belonged to the person who owns the PC, not to one model or one company?

That means one place to name an agent, choose its powers, watch it work, talk to it, read the log, revoke it, and stop it. Cloud agents and local agents such as Hermes and OpenClaw go through the same door, although named-client compatibility still has to be proven live (see [Known limits](#known-limits)).

|  | Vendor computer use | BT Dive |
|---|---|---|
| Built around | One company's agent | Your PC and your door |
| Agents | The vendor's model and rules | Compatible Streamable HTTP MCP agents you add |
| Talking to it | Whatever the vendor allows | Free conversation panel; your messages block its next action until read |
| Visibility | Depends on the product | Cat bubble with modes, triangular cursor, on-screen text, redacted log |
| Control | Vendor account and settings | Door shut by default, per-agent powers, revoke, stop hotkey |
| Status | Shipped products exist | **v0.3 beta; direct connection proven live once, conversation not yet** |

The honest claim is narrower than "any agent": an agent must be able to add a Streamable HTTP MCP server. A chatbot with no tools or network access cannot connect. Vendor plan and region rules still apply.

## What you see

- **A cat bubble, not a dashboard.** An 88 px always-on-top bubble (112 px on hover) shows the agent and its mode: sleeping, resting, connecting, thinking, working, asking, paused.
- **A triangular cursor where it acts.** Agent activity should never be invisible.
- **A conversation panel.** "Talk to your agent": a transcript, a text box, Enter sends. Talk while it works.
- **Text on your screen.** An agent can announce what it is doing (`say`) and ask a yes/no question (`ask`).
- **One clear stop.** Close the door, or press `Ctrl+Alt+Shift+S`.
- **A redacted log.** No tokens, screenshots, typed text, or message text — lengths only.

## Talk to your agent

New in v0.3: **free conversation, not just yes/no.**

- Open **Talk to your agent** and write in plain words: "skip the second file", "use the blue folder", "stop after this step". Enter sends.
- The agent reads and replies through the `converse` MCP tool: it can send you a message and wait for your answer, or just listen.
- **Your words steer, in code, not by politeness.** Every message you send is steering for every agent: an agent's next `act` is refused until it has read your message via `converse` or `status`. One agent reading it never clears it for another — each profile has its own cursor.
- `say` announcements also enter the transcript, so the panel shows the whole exchange. `ask` stays what it was: a yes/no approval, not conversation.
- The transcript lives in memory only. It is never written to disk, and the log records message lengths, never text. Closing the door clears unread steering, so a stale instruction cannot ambush the next session — resend it if it still matters.

## What v0.3 includes

- **Direct connection built in.** The app dials out to a small relay while the door is open. An anywhere agent needs exactly one URL plus its token — no Tailscale, no tunnel to install, no port forwarding, no account. **Copy address** and **Copy URL** buttons put the right thing on your clipboard.
- **Local agents too.** `127.0.0.1:47831` serves agents running on the same PC. Adding an agent defaults to **Anywhere**, with clear cards for each choice.
- **Door shut by default, every launch.** Nothing connects because an old session forgot to close it.
- **Per-agent profiles.** Name, colour, anywhere or local, expiry, revoke, and powers for seeing, acting, and talking/asking. A token is shown once; only its hash is stored.
- **Seven MCP tools:** `status`, `look`, `act`, `say`, `ask`, `converse`, `wait`. Streamable HTTP; legacy `initialize` and modern `server/discover` clients both answered.
- **Visible live control.** Screenshots, batched mouse and keyboard actions, on-screen text, yes/no questions, free conversation. One agent has the hands at a time, and action IDs stop a retry from clicking twice.
- **Approval that holds the lock.** While `ask` is waiting, an agent cannot use BT Dive to click its own approval. Clicks on BT Dive's own windows are refused.
- **Physical takeover pause.** Real mouse or keyboard input shortly after an agent action is designed to pause the door. Its live verdict is still pending.
- **No shell.** No file tool and no background jobs either.

## Download

**Windows is the real download today.** Get `BtDive-v0.3-conversation-win-x64.zip` from [the v0.3 beta release](../../releases/tag/v0.3), unzip it, and run `BtDive.exe`.

The build is self-contained, so no separate .NET install is needed. There is no installer or auto-update. Windows SmartScreen or antivirus software may warn because the beta is not code-signed. That warning is real information; do not disable Defender to run it. The release notes carry the zip's size and SHA256 if you want to verify your download.

### Coming soon

**macOS DMG — soon. Linux — soon. We are working on it.**

These are not downloads yet and there are no Mac or Linux files in v0.3. Windows comes first, because the door, bubble, input, conversation, and stop path have to be proven on real machines before BT Dive spreads to more desktops. Watch the repository or support the work on [Patreon](https://www.patreon.com/c/AhmedTaboubi) to follow the next platforms.

## Quick start

### An agent anywhere (cloud or another machine)

1. Download and unzip the v0.3 beta release.
2. Run `BtDive.exe`. The cat bubble appears and the door is shut.
3. Click the bubble, choose **Add agent**, give it a name and colour. **Anywhere** is the default.
4. Use **Copy address** / **Copy URL** and copy the token into the agent's MCP server settings: the URL as the server address, the token as a bearer-token header. The token is shown once. Never paste it into chat or a screenshot.
5. Open the door only when you are ready. Watch the bubble, talk in **Talk to your agent**, close the door when you finish.

### A local agent (same PC)

Same steps, but choose **Local** when adding the agent. Its endpoint is:

```text
http://127.0.0.1:47831/mcp
Authorization: Bearer <token>
```

Local means local: never tunnel that port. Anywhere agents use the built-in relay instead — that is what it is for.

Follow [TESTING.md](TESTING.md) for the safety checks before giving an agent a real job.

### Hermes / OpenClaw / other MCP clients

Use Streamable HTTP, the anywhere URL (or the local URL above for a same-PC agent), and a bearer-token header. Prefer an environment or secret field over a literal token if your client supports one. BT Dive is stateless: a client that requires a session ID or a server-sent-events stream may not work. Named clients such as Hermes and OpenClaw are **not yet proven live** — if you test one, please report the client name, version, and exact result.

## Security, plainly

This app lets an agent see your screen and use your mouse and keyboard when you open the door. Treat that seriously.

- **The relay is not end-to-end encrypted.** It is a small Cloudflare Worker that forwards MCP requests to your PC. It stores nothing, logs nothing, and platform observability is off — but Cloudflare and the relay operator can technically see traffic in memory, including screenshots and tokens, while it passes through. That is an operator promise, not cryptography. If that is not acceptable, use local agents only.
- Screenshots go to the agent and its provider.
- Conversation text goes to the agent you talk to (and, for anywhere agents, through the relay in memory). The transcript itself is memory-only on your PC and never written to disk.
- There is no shell tool, but mouse and keyboard can still open a terminal. "No shell" narrows the path; it does not seal it.
- Local agents are cooperative, not contained. A program already running as your Windows user can bypass BT Dive, so the bubble and log show what goes through BT Dive, not everything on the PC.
- A token identifies an enrolled profile, not a genuine process or model. Anyone who learns your device URL can knock; they still need a valid token, checked by your PC, to get in.
- Prompt injection cannot be eliminated. BT Dive cannot know what a model believes or whether a click is wise.
- Elevated windows, UAC, the locked screen, and full-screen games are unsupported. Never run BT Dive as administrator to work around that.
- If someone on a call told you to install this, open the door, or approve an action, stop.

Read [SECURITY.md](SECURITY.md) before connecting a cloud agent. No independent security review has happened.

## Known limits

- Windows x64 only in this beta; macOS DMG and Linux are [coming soon](#coming-soon), not downloads yet.
- **v0.3 conversation is not yet live-tested on a real PC.** The direct connection was proven live with the previous build; conversation and steering are proven by local test suites so far.
- Takeover, stop, revoke, cursor, and bubble-hover live verdicts are still pending on real hardware.
- Named MCP clients (Hermes, OpenClaw, others) are not yet proven live.
- Unsigned beta, no installer, no Microsoft Store build, no auto-update.
- No voice or camera yet — voice steering is next (v0.4).
- Screenshots only: no UI Automation tree, screen diffs, files, shell, or background jobs yet.
- No OAuth or pairing code; you copy the URL and token yourself.
- One Windows session and one cursor, so live GUI input is serial.
- IPv4 loopback only for local agents. Use `127.0.0.1`, not `[::1]`; WSL2 may need mirrored networking.

## FAQ

**Can every AI connect?**
No. It needs Streamable HTTP MCP support, a URL and token you give it, and a door you open. Named clients still need live tests.

**Can a cloud agent reach my PC?**
Yes — that is the built-in direct connection. The app dials out to the relay while the door is open; you give the agent one URL plus its token. No tunnel to install. Read the not-end-to-end-encrypted note above first.

**How is conversation different from `ask`?**
`ask` is a yes/no approval: "May I delete this?" `converse` is free text both ways: "Which folder?" — "The blue one, and skip the PDFs." And anything you type in the panel blocks the agent's next action until it reads it.

**Is the bubble a security guarantee?**
No. It makes cooperative activity visible. A hostile program already running as your Windows user can bypass BT Dive.

**Why no shell?**
Because the door comes first. A remote shell is full control of your account and should never arrive as a casual checkbox.

**What should testers report?**
Windows version, first-launch warnings, bubble and coordinates, conversation and steering behaviour, client name and version, exact errors, and whether stop, revoke, takeover, and `ask` behaved as designed. Never send a token.

## Roadmap

1. **v0.4: voice steering** — talk to the agent out loud, same steering rules.
2. Live verdicts: conversation on real PCs, takeover/stop/revoke/cursor/hover, named MCP clients.
3. Harden connection limits, pairing, setup, and error messages from those tests.
4. Signing and distribution after the beta earns it.
5. Then macOS DMG and Linux. We are working on it; no date is promised yet.

## Support BT Dive

BT Dive is built independently by Ahmed Taboubi. If you want one visible, revocable door for AI computer use to exist — one you can talk through — support the work on **[Patreon](https://www.patreon.com/c/AhmedTaboubi)**.

Testing v0.3 on a safe Windows account and reporting exact results helps just as much right now.

## Copyright

**Copyright © 2026 Ahmed Taboubi. All Rights Reserved.**

BT Dive™, its name, logo, design, documentation, and software are the property of Ahmed Taboubi. No part of this project may be copied, modified, redistributed, sold, or used to create derivative works without prior written permission from Ahmed Taboubi.

Downloading and using the official BT Dive releases for your own personal or internal use is permitted. That permission does not transfer ownership and does not grant any right to redistribute or commercially exploit the software.
