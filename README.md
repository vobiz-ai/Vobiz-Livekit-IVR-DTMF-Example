# Vobiz + LiveKit — IVR (DTMF) Agent

A runnable Python example of a multi-level phone menu that callers navigate by DTMF keypress or by speaking, built on [LiveKit Agents](https://docs.livekit.io/agents/) and [Vobiz](https://vobiz.ai) SIP trunking — and which can also send DTMF tones back out through the trunk to work through another carrier's IVR on the caller's behalf.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![Docs](https://img.shields.io/badge/Docs-docs.vobiz.ai-000000.svg)](https://docs.vobiz.ai)

---

## Overview

Every phone tree ever built asks the caller to do one of two things: press a key,
or say what they want. Classic IVRs only do the first. Voice agents usually only
do the second. This example does both at once, and routes them through a single
piece of logic so the two input paths can never drift apart.

`agent.py` runs a LiveKit Agents worker that answers a call over a Vobiz SIP
trunk, reads out a menu, and then waits. If the caller presses `3` on the
dialpad, the raw DTMF event arrives on the LiveKit room and is dispatched
straight to the router. If the caller instead says "technical support", Deepgram
transcribes it, GPT-4o-mini maps the phrase to the digit `3`, and calls a
function tool that dispatches to *the same* router. One menu definition, one
routing function, two ways in.

The third thing this example does is less common. DTMF is not only something you
receive — the agent can also emit tones outbound. `IVRTools.send_dtmf()` publishes
RFC 4733 DTMF events from the agent's own participant, which the SIP trunk carries
upstream to whatever is on the far end of the call. That means the agent can be
pointed at somebody else's phone tree — a bank, a utility, a carrier support line
— and press the keys itself while the caller waits. That capability has its own
section below, with a worked example.

You will finish with a worker you can run locally, an outbound dispatch script,
a two-level menu you can extend by adding a branch to one `if` chain, and a clear
picture of how DTMF moves in both directions across a Vobiz trunk.

---

## What you can build with it

- **Front-door call routing.** Answer every inbound call on a Vobiz number, read
  a department menu, and hand off to Sales, Billing, or Support — accepting a
  keypress from callers who know the menu and speech from callers who do not.
- **Accessible menus.** Callers on a hands-free car kit, or who cannot reliably
  hit a small dialpad, speak their choice; everyone else presses a key. Neither
  group is asked to switch modes.
- **Auto-navigating another company's phone tree.** Dial an external support
  line, let the agent listen for the menu prompts, and have it press the right
  sequence of keys to reach a human — so your caller (or your ops team) is not
  the one holding the phone through four levels of options.
- **Extension and account-number entry upstream.** Once connected to a PBX or an
  account-lookup IVR, the agent can key in an extension or a reference number as
  a single `send_dtmf("4471#")` call rather than asking the caller to do it.
- **Callback and outbound survey flows.** `make_call.py` dispatches an outbound
  call to a number of your choosing; the same menu logic then runs on the answered
  leg, so a "press 1 to confirm, 2 to reschedule" flow needs no new code.
- **Deeper trees without more plumbing.** `menu_level` is a plain string on the
  session state, so a third or fourth level is a new branch in `_handle_digit()`,
  not a new architecture.

---

## How it works

```
Caller picks up
      ↓
Agent plays main menu:
  "Press 1 for Sales, 2 for Billing, 3 for Support, 0 to repeat"
      ↓
Caller presses 3 (or says "support")
      ↓
Agent plays support sub-menu:
  "Press 1 for Hardware, 2 for Software, 0 to go back"
      ↓
Caller presses 2
      ↓
Agent: "Routing you to Software Support"
```

Two input paths converge on one router:

```
  Caller dialpad                    Caller speech
        │                                 │
        │ RFC 4733 DTMF                   │ audio
        ▼                                 ▼
  Vobiz SIP trunk                   Deepgram nova-3 (STT)
        │                                 │
        ▼                                 ▼
  room.on("sip_dtmf_received")      GPT-4o-mini decides intent
        │                                 │
        │ dtmf.digit                      │ route_choice(digit="3")
        └───────────────┬─────────────────┘
                        ▼
              _handle_digit(digit, state, session, ctx)
                        │
              reads / mutates IVRState.menu_level
                        │
                        ▼
              session.generate_reply(instructions=…)
                        │
                        ▼
              OpenAI tts-1 → Vobiz trunk → caller
```

And a third path runs the other way, out of the agent:

```
  LLM decides tones are needed
        │  send_dtmf(digits="13#")
        ▼
  local_participant.publish_dtmf(code, digit)   ← 150 ms apart
        │
        ▼
  Vobiz SIP trunk → far-end carrier IVR
```

The menu tree the example ships with:

```
Main Menu
├── 1 → Sales
├── 2 → Billing
├── 3 → Technical Support
│       ├── 1 → Hardware support
│       └── 2 → Software support
└── 0 → Repeat menu
```

Menu state lives in `IVRState`, which is passed to `AgentSession` as typed
`userdata` and therefore persists for the whole call:

```python
class IVRState:
    def __init__(self) -> None:
        self.menu_level: str = "main"   # "main" | "support"
        self.digits_collected: list[str] = []

session = AgentSession[IVRState](
    ...,
    userdata=IVRState(),
)
```

Both the DTMF listener and the `route_choice` tool read `session.userdata` before
routing, so a keypress and a spoken choice see exactly the same menu level.

---

## Architecture

| File | Responsibility |
|---|---|
| `agent.py` | The whole agent. Defines the menu text, `IVRState`, the `IVRAgent` prompt, the `IVRTools` function tools, the shared `_handle_digit()` router, the `sip_dtmf_received` listener, and the worker entrypoint. |
| `make_call.py` | Standalone dispatcher. Creates a LiveKit agent dispatch for `ivr-agent` with the destination number in the job metadata, which causes the worker to place an outbound call. |
| `.env.example` | Template for the six variables you must supply. Copy to `.env`; `.env` itself is gitignored. |
| `requirements.txt` | Pinned floor versions for `livekit-agents` 1.5+ and the OpenAI, Deepgram, Silero, and noise-cancellation plugins. |
| `LICENSE` | MIT licence text. |

Inside `agent.py`:

| Symbol | Responsibility |
|---|---|
| `MAIN_MENU`, `SUPPORT_MENU` | Menu prompt text, passed to `generate_reply(instructions=…)`. |
| `DTMF_MAP` | Maps `"0"`–`"9"`, `"*"`, `"#"` to RFC 4733 event codes `0`–`11`, used when emitting tones. |
| `IVRState` | Per-call state: `menu_level` and `digits_collected`. |
| `IVRAgent` | Subclass of `Agent`. Holds the system prompt describing both menu levels; `on_enter()` reads the main menu when the session starts. |
| `IVRTools` | Subclass of `llm.ToolContext`. Exposes `route_choice()` and `send_dtmf()` to the LLM. Holds a mutable `session_ref` list so the tools can reach the `AgentSession` that is constructed after them. |
| `_handle_digit()` | The single router. Interprets a digit against the current `menu_level`, mutates state, and speaks the result. Called by both the DTMF listener and `route_choice()`. |
| `_reply()` | Thin helper: `session.generate_reply(instructions=text)` and returns the text so the LLM sees what was said. |
| `entrypoint()` | Reads job metadata, builds the session (STT, LLM, TTS, VAD, tools, userdata), registers the DTMF listener, starts the session, and dials out when a `phone_number` is present. |

The circular-dependency workaround is worth noting because it looks odd on first
read: `IVRTools` is constructed *before* the `AgentSession`, because the session
needs `tools.flatten()`. So the tools receive an empty list, and the session is
appended to that same list immediately after construction. `IVRTools._session`
reads element `0` lazily, and returns `"Session not ready."` if it is still empty.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Python 3.10 or newer | Required by `livekit-agents` 1.5, and by the `dict[str, int]` / `list[str]` annotations used in `agent.py`. |
| A [Vobiz](https://vobiz.ai) account | With a SIP trunk and at least one number. See the [Vobiz docs](https://docs.vobiz.ai). |
| A Vobiz outbound trunk configured in LiveKit | LiveKit needs a SIP outbound trunk record pointing at your Vobiz SIP domain; its ID (`ST_…`) goes in `OUTBOUND_TRUNK_ID`. |
| A [LiveKit Cloud](https://cloud.livekit.io) project | Or a self-hosted LiveKit server with the SIP service enabled. You need the URL, API key, and API secret. |
| An [OpenAI](https://platform.openai.com) API key | Used for both the LLM (`gpt-4o-mini`) and TTS (`tts-1`, voice `alloy`). |
| A [Deepgram](https://console.deepgram.com) API key | Used for STT (`nova-3`, `language="multi"`). |
| A phone to test with | For the outbound path, any number you control. For the inbound path, a Vobiz number routed to your LiveKit trunk. |

No public tunnel is needed. The worker connects outbound to LiveKit over
WebSocket and media flows through LiveKit's SIP service, so nothing has to be
reachable from the internet.

---

## Setup

1. **Clone the repository.**

   ```bash
   git clone https://github.com/vobiz-ai/Vobiz-Livekit-IVR-DTMF-Example.git
   cd Vobiz-Livekit-IVR-DTMF-Example
   ```

2. **Create and activate a virtual environment.**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate          # Windows: .venv\Scripts\activate
   ```

3. **Install the dependencies.**

   ```bash
   pip install -r requirements.txt
   ```

4. **Create your `.env` from the template.**

   ```bash
   cp .env.example .env
   ```

5. **Fill in the six values.** See [Configuration](#configuration) for what each
   one is and where to find it. `agent.py` and `make_call.py` both call
   `load_dotenv(".env")` with a relative path, so run every command from the
   repository root.

6. **Download the Silero VAD weights** (first run only — `silero.VAD.load()`
   fetches them, so this just gets it out of the way before you are on a call):

   ```bash
   python -c "from livekit.plugins import silero; silero.VAD.load()"
   ```

---

## Configuration

Every variable below is read by this repository's code. Copy `.env.example` to
`.env` and fill them in; `.env` is gitignored.

| Variable | Required | Default | Description |
|---|---|---|---|
| `LIVEKIT_URL` | Yes | — | LiveKit server WebSocket URL, e.g. `wss://your-project.livekit.cloud`. Read explicitly by `make_call.py`; read from the environment by the agent worker CLI. |
| `LIVEKIT_API_KEY` | Yes | — | LiveKit API key (`API…`). Same two consumers as above. |
| `LIVEKIT_API_SECRET` | Yes | — | LiveKit API secret. Same two consumers as above. |
| `OPENAI_API_KEY` | Yes | — | Read by `livekit-plugins-openai` for both `openai.LLM(model="gpt-4o-mini")` and `openai.TTS(model="tts-1", voice="alloy")`. |
| `DEEPGRAM_API_KEY` | Yes | — | Read by `livekit-plugins-deepgram` for `deepgram.STT(model="nova-3", language="multi")`. |
| `OUTBOUND_TRUNK_ID` | For outbound calls | `None` | LiveKit SIP outbound trunk ID (`ST_…`) for your Vobiz trunk. Passed as `sip_trunk_id` to `create_sip_participant()`. Not needed if you only take inbound calls. |
| `VOBIZ_SIP_DOMAIN` | No | `""` | Your Vobiz SIP domain, e.g. `xxxx.sip.vobiz.ai`. Loaded into the module-level `SIP_DOMAIN` constant and available to any dialling logic you add; the shipped outbound path addresses the trunk by ID, so it is informational as the code stands. |

`make_call.py` checks `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET`
up front and exits with an explicit message if any are missing.

The agent name is not an environment variable — it is hardcoded as
`agent_name="ivr-agent"` in `WorkerOptions` and as `AGENT_NAME = "ivr-agent"` in
`make_call.py`. If you rename one, rename the other.

---

## Running it

### Start the worker

From the repository root, with the virtual environment active:

```bash
python agent.py start
```

You should see the worker register:

```
INFO  registered worker  agent_name=ivr-agent
```

Because `agent_name` is set, this worker uses **explicit dispatch** — LiveKit will
not automatically assign it to new rooms. It runs only when something creates a
dispatch for `ivr-agent`, which is exactly what `make_call.py` does.

For local iteration you can use `dev` instead of `start` to get file-watch reload:

```bash
python agent.py dev
```

### Place an outbound call

In a second terminal, same virtual environment, same directory:

```bash
python make_call.py --to +15550003333
```

`make_call.py` accepts one argument, `--to`, which must be an E.164 number
starting with `+`. It prints the agent name, the destination, and the generated
room name, then the dispatch ID:

```
Agent  : ivr-agent
Calling: +15550003333
Room   : ivr-agent-15550003333-4821
--------------------------------------------------
Dispatched — ID: AD_xxxxxxxxxxxx
```

Watch the worker terminal. It logs the room name, then `Dialing +15550003333 …`,
then `Call answered — IVR menu will play via on_enter().` once the SIP participant
is connected — `wait_until_answered=True` means that line does not print until
the callee actually picks up.

### Take an inbound call

Point a Vobiz number at your LiveKit SIP trunk and dispatch rule. The worker logs
`Inbound call — IVR menu fires via on_enter().` when no `phone_number` is present
in the job metadata, and `IVRAgent.on_enter()` reads the main menu.

### Test both input paths

- **Keypad:** press `3`, then `2`. Each press logs
  `DTMF from <identity>: digit=3 code=3` in the worker terminal.
- **Speech:** say "support", then "software". No DTMF log line appears — instead
  the LLM calls `route_choice`, which reaches the same router. Try "press two",
  "billing", "go back", and "repeat that" as well.

---

## DTMF reference

DTMF moves in two directions in this example, and the two are handled by
completely different APIs. Keeping them straight is most of the work.

### Direction 1 — receiving digits from the caller

Caller presses a key → the Vobiz trunk carries the RFC 4733 event → LiveKit
raises `sip_dtmf_received` on the room. `agent.py` registers the listener inside
`entrypoint()`, after the session exists but before `session.start()`:

```python
@ctx.room.on("sip_dtmf_received")
def on_dtmf(dtmf: rtc.SipDTMF):
    logger.info("DTMF from %s: digit=%s code=%s",
                dtmf.participant.identity, dtmf.digit, dtmf.code)
    state: IVRState = session.userdata
    asyncio.ensure_future(
        _handle_digit(dtmf.digit, state, session, ctx)
    )
```

Three details matter here:

- The handler is **synchronous**. LiveKit's event emitter calls it directly, so it
  cannot be `async def`. That is why the async router is scheduled with
  `asyncio.ensure_future()` rather than awaited.
- `dtmf.digit` is the character (`"1"`, `"#"`); `dtmf.code` is the numeric RFC
  4733 event code (`0`–`11`). The router uses `digit`.
- `dtmf.participant.identity` tells you *who* pressed the key. On an outbound call
  the SIP participant identity is `sip_<phone_number>`, set in
  `create_sip_participant()`.

The `rtc.SipDTMF` fields:

| Field | Type | Meaning |
|---|---|---|
| `digit` | `str` | The pressed character: `0`–`9`, `*`, `#`. |
| `code` | `int` | RFC 4733 event code: `0`–`9` for digits, `10` for `*`, `11` for `#`. |
| `participant` | participant | The participant that sent the tone. |

### Direction 2 — emitting tones out through the trunk

The agent's own LiveKit participant can publish DTMF, which the SIP service
converts to RFC 4733 events on the outbound leg. `IVRTools.send_dtmf()` wraps it
as an LLM function tool:

```python
@llm.function_tool(
    description=(
        "Send DTMF tones to an upstream system on behalf of the caller. "
        "Use this to navigate a carrier IVR or enter an extension."
    )
)
async def send_dtmf(self, digits: str) -> str:
    local = self._ctx.room.local_participant
    for ch in digits:
        code = DTMF_MAP.get(ch)
        if code is not None:
            await local.publish_dtmf(code=code, digit=ch)
            await asyncio.sleep(0.15)  # 150 ms gap between tones
    logger.info("Sent DTMF: %s", digits)
    return f"Sent DTMF: {digits}"
```

Notes on this direction:

- Both `code` and `digit` must be supplied and must agree — hence `DTMF_MAP`,
  which is the authoritative digit-to-code table in this repo.
- Unmapped characters are **skipped silently** by the `if code is not None` guard,
  so `send_dtmf("1-2-3")` sends `1`, `2`, `3` and drops the hyphens. Letters and
  spaces are dropped the same way.
- The 150 ms `asyncio.sleep()` between tones is what makes the sequence readable
  to the far end. Sending a burst with no gap frequently registers as a single
  keypress or as nothing at all.
- This publishes from the agent participant to the room, so it reaches the
  connected SIP leg. It is not a per-participant targeted send.

### The function-tool surface

Both tools live on `IVRTools` and are handed to the session via
`tools=tools.flatten()`:

| Tool | Argument | What it does |
|---|---|---|
| `route_choice` | `digit: str` — one of `0`–`9`, `*`, `#` | Looks up `session.userdata`, calls `_handle_digit()`. This is how spoken choices enter the same router as keypresses. |
| `send_dtmf` | `digits: str` — e.g. `"1234#"` | Emits each mapped character as a DTMF tone, 150 ms apart. |

### Menu routing

`_handle_digit()` is a flat `if`/`elif` chain branching first on
`state.menu_level`, then on the digit. Unrecognised digits fall through to an
apology plus a re-read of the current menu, so a caller can never get stuck:

```python
else:
    return await _reply(session, f"Sorry, {digit} is not a valid option. " + MAIN_MENU)
```

Every terminal option resets `menu_level` back to `"main"`, so a caller who
reaches "Routing you to Hardware Support" and then presses `2` gets the main-menu
Billing branch rather than a stale sub-menu.

### Customising the menu

Add an option to the main menu — one branch in `_handle_digit()` and one line of
prompt text:

```python
# In _handle_digit(), main menu section:
elif digit == "4":
    return await _reply(session, "Connecting you to Finance.")
```

```python
MAIN_MENU = (
    "Welcome to ACME Corp. "
    "Press 1 for Sales. "
    "Press 2 for Support. "
    "Press 4 for Finance. "
)
```

Also update the `instructions=` block in `IVRAgent.__init__` — that prompt is what
lets the LLM map "finance" or "accounts payable" onto the digit `4`. The DTMF path
and the speech path each need their half of the change.

### Reference links

- [LiveKit DTMF](https://docs.livekit.io/telephony/features/dtmf/)
- [`SipDTMF` reference](https://docs.livekit.io/reference/python/livekit/rtc/)
- [`publish_dtmf`](https://docs.livekit.io/reference/python/livekit/rtc/#livekit.rtc.LocalParticipant.publish_dtmf)
- [Vobiz SIP trunking docs](https://docs.vobiz.ai)

---

## Traversing another carrier's IVR

This is the part that does not exist in a conventional phone menu. Receiving DTMF
makes your agent an IVR. *Emitting* DTMF makes your agent a caller — one that can
sit through somebody else's phone tree and press the keys, while your human waits
or does something else.

The mechanism is the `send_dtmf` tool from the previous section. The LLM decides
when to call it, based on what it hears through Deepgram. Because the far end's
menu prompts arrive as ordinary call audio, they get transcribed like any other
speech, and the model can act on them.

### Worked example

Suppose a caller reaches your agent and says: *"Call my electricity provider and
get me to the billing department."* With `route_choice` left alone and a prompt
that describes the task, the sequence is:

```
 1. Agent dials the provider through the Vobiz trunk
    (create_sip_participant → sip_call_to=<provider number>)

 2. Far-end IVR speaks:
    "Welcome. For new connections press 1. For billing press 3.
     For technical faults press 4."
         ↓ audio flows through the trunk into the room
 3. Deepgram nova-3 transcribes it
         ↓
 4. GPT-4o-mini reads the transcript, matches "billing" → "3",
    and calls the tool:

         send_dtmf(digits="3")
         ↓
 5. local_participant.publish_dtmf(code=3, digit="3")
         ↓ RFC 4733 event out over the Vobiz trunk
 6. Far-end IVR advances:
    "Please enter your ten digit account number followed by hash."
         ↓
 7. GPT-4o-mini calls:

         send_dtmf(digits="4471028853#")

    → eleven tones, 150 ms apart:
      4 4 7 1 0 2 8 8 5 3 #
      codes: 4 4 7 1 0 2 8 8 5 3 11
         ↓
 8. Far-end IVR: "Connecting you to a billing advisor."
```

Steps 4 and 7 are both a single tool call. The `DTMF_MAP` lookup turns `"#"` into
code `11`, the `if code is not None` guard would drop any stray formatting
characters, and the 150 ms gaps keep the eleven-tone string legible to the far
end's detector.

### Making the model do this reliably

The shipped `IVRAgent` prompt describes the Vobiz menu, not an upstream-navigation
task, so out of the box the model will only reach for `send_dtmf` if asked
directly. To make upstream traversal the agent's job, extend the `instructions=`
block in `IVRAgent.__init__` with something along the lines of:

- what the caller is trying to reach on the far end,
- an instruction to listen for menu prompts and call `send_dtmf` with the matching
  digit rather than speaking the choice aloud,
- an instruction to wait for the next prompt before sending more tones,
- what to do when the far end asks for something the agent does not have.

The last point matters: `send_dtmf` has no way to know whether the tone was
accepted. It returns as soon as the tones are published. Confirmation only comes
from the next thing the far end says.

### Automatic upstream IVR detection

LiveKit can flag when a called number turns out to be an automated system rather
than a person. The option is present but commented out in `entrypoint()`:

```python
session = AgentSession[IVRState](
    ...,
    # ivr_detection=True,  # Uncomment to auto-detect upstream IVR systems
)
```

Uncomment it to have the session signal your agent when it detects an IVR on the
far end, instead of relying on the transcript alone to work out that nobody human
has answered.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ERROR: Missing LIVEKIT_URL / LIVEKIT_API_KEY / LIVEKIT_API_SECRET in .env` | `make_call.py` calls `load_dotenv(".env")` with a relative path and you ran it from another directory, or `.env` does not exist yet. | Run from the repository root, and `cp .env.example .env` if you have not. |
| `ERROR: Phone number must start with + (E.164 format)` | `--to` was passed without the leading `+`. | Use full E.164, e.g. `--to +15550003333`. |
| Dispatch succeeds but the worker never picks up the job | `agent_name="ivr-agent"` means explicit dispatch only, and no worker is registered — or the worker is registered under a different name. | Confirm `python agent.py start` printed `registered worker agent_name=ivr-agent`, and that `AGENT_NAME` in `make_call.py` matches `agent_name` in `WorkerOptions`. |
| Worker logs `Dialing …` and then errors on `create_sip_participant` | `OUTBOUND_TRUNK_ID` is unset (`os.getenv` returned `None`) or does not match a LiveKit SIP outbound trunk for your Vobiz trunk. | Set `OUTBOUND_TRUNK_ID` to the `ST_…` ID of the outbound trunk configured against your Vobiz SIP domain. |
| Keypresses do nothing; no `DTMF from …` line in the logs | The DTMF events are not reaching the room — commonly because the trunk leg is negotiating in-band tones rather than RFC 4733 telephone-event. | Check the SIP trunk's DTMF settings on both the Vobiz and LiveKit sides; `sip_dtmf_received` fires on RFC 4733 events. |
| The caller hears the menu but spoken choices are ignored | The LLM is not calling `route_choice` — usually because a newly added option was added to `_handle_digit()` and `MAIN_MENU` but not to the `instructions=` prompt. | Describe every option in `IVRAgent.__init__`'s prompt as well; the prompt is what maps words to digits. |
| Tool replies `"Session not ready."` | `IVRTools._session_ref` is still empty, meaning a tool fired before `session_ref.append(session)` ran. | This should not happen in normal flow; if you have reordered `entrypoint()`, make sure the append happens immediately after `AgentSession(...)` and before `session.start()`. |
| Upstream IVR ignores a long `send_dtmf` string, or hears only the first digit | The far end's detector needs longer gaps than the 150 ms used in `send_dtmf()`. | Increase the `asyncio.sleep(0.15)` in `IVRTools.send_dtmf`, or split the string into several tool calls. |
| Some characters in `send_dtmf` never arrive | Anything outside `DTMF_MAP` — hyphens, spaces, letters — is skipped by `if code is not None`. | Pass only `0`–`9`, `*`, `#`. |
| Long silence after the caller stops speaking | Silero VAD weights are being downloaded on first `silero.VAD.load()`. | Run the pre-fetch from step 6 of [Setup](#setup) before taking calls. |
| `SyntaxError` on the `dict[str, int]` annotation, or a `livekit-agents` install failure | Python older than 3.10. | Upgrade; `requirements.txt` notes the 3.10+ floor. |

---

## Security notes

- **`.env` holds five API credentials** — LiveKit key and secret, OpenAI, Deepgram,
  and your trunk ID. It is listed in `.gitignore`; keep it that way, and never
  commit a filled-in copy. Only `.env.example`, with placeholders, belongs in git.
- **Call audio leaves your infrastructure.** Caller speech goes to Deepgram for
  transcription and transcripts go to OpenAI for routing; TTS audio comes back
  from OpenAI. If callers may speak account numbers, card details, or health
  information, review those providers' data-handling terms before going live.
- **DTMF digits are often sensitive.** `dtmf.digit` is written to the log at INFO
  level, and `send_dtmf` logs the full string it sent. On a flow where callers key
  in PINs, card numbers, or account references, redact or drop those log lines —
  the default `logging.basicConfig(level=logging.INFO)` will otherwise put them in
  plain text wherever your logs go.
- **Outbound dialling is a cost and abuse surface.** `make_call.py` will dial any
  E.164 number given to it. If you expose dispatch behind an HTTP endpoint or a
  queue, authenticate it and constrain the destinations.
- **`send_dtmf` is driven by an LLM.** The digits sent upstream are chosen by the
  model from call audio. Do not give the agent access to a flow where an
  incorrectly chosen tone sequence has irreversible consequences without a
  confirmation step you control.
- **Restrict inbound SIP.** Configure your Vobiz trunk and LiveKit dispatch rules
  so only expected sources can reach the agent.

---

## Roadmap

> Planned improvements to this example. Ideas and pull requests are welcome —
> open an issue to discuss anything here.

- [ ] **Config-driven menu tree.** Move `MAIN_MENU`, `SUPPORT_MENU`, and the
      `_handle_digit()` branches into a YAML or JSON tree so a new option, or a
      third menu level, is a config edit rather than a code change — and so the
      LLM prompt can be generated from the same source.
- [ ] **DTMF timing knobs.** Expose the 150 ms inter-digit gap in `send_dtmf()` as
      a parameter or environment variable, and add an interdigit timeout on the
      receive side so multi-digit entries such as extensions can be collected into
      `IVRState.digits_collected` rather than routed one keypress at a time.
- [ ] **Menu analytics.** Emit a structured event per menu impression and per
      selection so drop-off at each level can be measured — right now the only
      record of a caller's path is the INFO log line.
- [ ] **Tests.** There are none. `_handle_digit()` is a pure-ish function over
      `IVRState` and is the obvious first target: a table-driven test over
      (menu_level, digit) pairs would cover the whole tree, with a fake session.
- [ ] **Multi-language prompts.** Deepgram already runs with `language="multi"`,
      so speech in several languages is transcribed today, but the menu text and
      TTS voice are English-only. Add per-language prompt sets and voice selection
      driven by the detected language.
- [ ] **Confirmation before terminal actions.** "Connecting you to Sales" currently
      just speaks — wire the terminal branches to a real transfer, with a
      read-back-and-confirm step before the caller is moved.
- [ ] **Upstream navigation recipes.** Ship a small library of known menu
      traversals (with the prompt fragments that drive them) so the
      carrier-IVR case has a worked starting point rather than a blank prompt.

---

## Contributing

Issues and pull requests are welcome. If you are changing behaviour rather than
prose, please:

1. Fork and branch from `main`.
2. Keep the change focused; this is a teaching example, so clarity beats cleverness.
3. Verify it imports and the worker registers:
   ```bash
   python -m compileall agent.py make_call.py
   python agent.py start          # expect: registered worker agent_name=ivr-agent
   ```
4. Test both input paths on a real call — a keypress and a spoken choice — before
   opening the PR, and say in the description which you exercised.
5. Never commit a `.env`, a real phone number, or a live API key.

For anything larger, open an issue first so we can talk it through.

## License

Released under the [MIT License](./LICENSE) © Vobiz.

MIT is permissive: you may use, modify, and redistribute this code, including in
closed-source commercial products, provided the copyright notice and licence text
are retained. There is no warranty. If your organisation needs a different
licensing arrangement, contact [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

## Built by Team Vobiz

[Vobiz](https://vobiz.ai) is a programmable voice and SIP-trunking platform for
voice APIs, SIP trunking, and AI voice agents. This repository is built and
maintained by the Vobiz team.

**Maintainer:** Piyush Sahoo — [piyush@vobiz.ai](mailto:piyush@vobiz.ai) · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)

Questions, or want to talk through an integration? Open an issue on this repo,
or reach out directly at [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

**Useful links:** [Docs](https://docs.vobiz.ai) · [API reference](https://docs.vobiz.ai/api-reference) · [Sign up](https://vobiz.ai)
