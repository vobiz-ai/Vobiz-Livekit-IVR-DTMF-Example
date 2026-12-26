# Reference: LiveKit IVR agent with keypad and voice input

The details behind this example. To set it up and run it, start with the [README](./README.md).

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

## Architecture

| File | Responsibility |
|---|---|
| `agent.py` | The whole agent. Defines the menu text, `IVRState`, the `IVRAgent` prompt, the `IVRTools` function tools, the shared `_handle_digit()` router, the `sip_dtmf_received` listener, and the worker entrypoint. |
| `make_call.py` | Standalone dispatcher. Creates a LiveKit agent dispatch for `ivr-agent` with the destination number in the job metadata, which causes the worker to place an outbound call. |
| `.env.example` | Template for the six variables you must supply. Copy to `.env`; `.env` itself is gitignored. |
| `requirements.txt` | Pinned floor versions for `livekit-agents` 1.5+ and the OpenAI, Deepgram, Silero, and noise-cancellation plugins. |
| `LICENSE` | MIT license text. |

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
`state.menu_level`, then on the digit. Unrecognized digits fall through to an
apology plus a re-read of the current menu, so a caller can never get stuck:

```python
else:
    return await _reply(session, f"Sorry, {digit} is not a valid option. " + MAIN_MENU)
```

Every terminal option resets `menu_level` back to `"main"`, so a caller who
reaches "Routing you to Hardware Support" and then presses `2` gets the main-menu
Billing branch rather than a stale sub-menu.

### Customizing the menu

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
- [Vobiz SIP trunking docs](https://www.vobiz.ai/docs)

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

