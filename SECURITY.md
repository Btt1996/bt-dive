# Security — including what is not protected

BT Dive lets an AI agent see a Windows screen and use the mouse and keyboard when the user opens the door. Even without a shell tool, treat it as high-risk remote-control software.

**Status:** v0.3 is an unsigned beta. The direct connection was proven live on a real Windows PC on 2026-12-17 with the previous build (an anywhere agent connected through the built-in relay; status, say, look, move, click, type, and ask worked). The v0.3 conversation and steering are proven by local test suites (C# 64/64, relay integration 26/26, relay 15/15, bubble-hover 20/20, connector 17/17), not yet live on a real PC. Takeover, stop, revoke, cursor, and hover live verdicts are pending. Named MCP clients are not yet proven live. No independent security review has happened. Test first in a VM or separate Windows account, with no private files open.

## What v0.3 does

- The door starts shut on every launch and is never persisted open. The app dials out to the relay only while the door is open; shut door, no connection.
- Agents have separate profiles, anywhere/local binding, powers, expiry, and revocation. Tokens are random, shown once, and stored only as SHA-256 hashes. Agent tokens are validated by the PC app itself, never by the relay.
- **Anywhere agents** reach the PC through the built-in relay: the app holds a device secret, derives its device id from it, and dials out over WSS. The agent is given one URL (`/d/<deviceId>/mcp` on the relay) plus its token. No inbound port is opened on the PC, and no tunnel is needed.
- **Local agents** use `127.0.0.1:47831`, IPv4 loopback only. Never tunnel that port; anywhere agents exist so you never have to. A local token does not work as an anywhere token, or the reverse.
- Foreign `Origin` headers are refused (no CORS, so a browser page cannot drive a PC), and requests have timeouts and size limits. The relay caps request/response size, concurrency, and request rate per device.
- Tools are limited to `status`, `look`, `act`, `say`, `ask`, `converse`, and `wait`. There is no shell, file, or background-job tool.
- Live input is serial. Batched actions require an action ID so a retry should not click twice.
- `ask` holds the hands lock, and clicks on BT Dive's own windows are refused, so an agent should not be able to approve itself through BT Dive. `ask` is yes/no approval only.
- **Conversation and steering.** The person can write free-text messages in the "Talk to your agent" panel at any time while the door is open. Every user message is steering for every agent profile: that profile's next `act` is refused until it reads the message via `converse` or `status`, and each profile has its own read cursor. Closing the door clears unread steering and every cursor. The transcript is memory-only — never written to disk — and the log records message lengths and ids, never message text. Sending a `converse` message requires the talk/ask power; reading steering does not, so an agent that cannot talk still has to listen.
- The stop hotkey is `Ctrl+Alt+Shift+S`. Physical input shortly after an agent action is designed to pause the door; that hook's live verdict is pending.
- Logs exclude tokens, screenshots, typed text, and conversation/`say`/`ask` text (lengths only).
- Elevated windows, UAC, and the locked screen are not bypassed.

## What is not protected

- **The relay is not end-to-end encrypted.** A generic MCP relay terminates TLS: Cloudflare and the relay operator can technically see traffic in memory, including agent tokens, screenshots, and conversation text, while it passes through. The relay stores nothing, logs nothing, and runs with platform observability off — but that is an operator promise, not cryptography. Never treat it as E2E. If that is unacceptable, use local agents only.
- **Anyone who learns a device URL can knock.** They get rate-limited refusals without a valid token, and cannot connect as the device or pass the PC's token check — but the URL is still worth treating as private. Revoke tokens you no longer need.
- **Mouse and keyboard are powerful.** An agent may open a terminal, browser, settings, or another application. Having no shell tool narrows the path; it does not seal it.
- **Local agents are cooperative, not contained.** A hostile or compromised process running as the same Windows user may kill BT Dive, read user-writable configuration, steal a token from another program, imitate a profile, create a fake prompt, or control Windows directly. The gate is visibility and coordination, not a vault.
- **A profile is not process identity.** A name, colour, and token show which enrolled profile was used. They do not prove which process or model sent a request.
- **The log is partial.** It records work routed through BT Dive, not actions taken outside it.
- **Screenshots and conversation leave the PC.** The agent and its provider receive what the agent requests and what you type to it, which may include other people's messages or private information visible on screen. For anywhere agents this also passes through the relay in memory (above).
- **Prompt injection remains possible.** Files, webpages, documents, and UI text can try to manipulate an agent. BT Dive cannot know what the model believes or whether an action is wise. Steering blocks the next action until your words are read; it cannot force the agent to understand or obey them.
- **Stop cannot undo input already dispatched.** It should prevent subsequent work through BT Dive while the stop path is alive.
- **An unlocked, awake PC is exposed to people in the room.** Remote use does not change physical access.
- **Social engineering is real.** If someone on a call told you to install BT Dive, open the door, share a URL or token, or click Allow, stop.

## Safe testing

1. Use a VM or test account first.
2. Keep private files and real accounts closed.
3. Put tokens only in secret or environment fields, never chat or screenshots. Treat the anywhere URL as private too.
4. Run the safety steps in [TESTING.md](TESTING.md) before real jobs.
5. Close the door when finished and revoke tokens you no longer need.
6. Never tunnel the local port (`47831`). Anywhere access goes through the built-in relay; that is what it is for.
7. Never run BT Dive as administrator and never disable Defender to make it work.

## Reporting a problem

Do not include tokens, device URLs, screenshots with private information, or personal files in a public report. Describe the Windows version, client and version, exact steps, and whether the door was open, paused, or shut.


---

Copyright © 2026 Ahmed Taboubi. All Rights Reserved.
