# LiveKit IVR agent with keypad and voice input

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-livekit-ivr-dtmf-example)

Build a phone menu in a LiveKit AI agent that callers can drive with the keypad or by voice: both inputs go through one router, so they always behave the same.

**Built with:** Python, LiveKit Agents, DTMF over a Vobiz SIP trunk, OpenAI `gpt-4o-mini` and `tts-1`, Deepgram `nova-3`

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="The caller presses a key or says an option; the key press arrives as a DTMF event and the speech goes through the LLM, and both reach the same menu router.">
</picture>

1. The agent reads the main menu, and the caller presses a key or says an option.
2. The phone network carries it to Vobiz.
3. A key press reaches the room as an RFC 4733 DTMF event (`sip_dtmf_received`). Speech goes through Deepgram, and the LLM calls the `route_choice` tool with the matching digit.
4. Both paths reach the same router, which tracks the menu level and reads the next menu or routes the caller.

```text
Main menu:     1 Sales · 2 Billing · 3 Support · 0 repeat
Support menu:  1 Hardware · 2 Software · 0 back
```

An unknown digit gets an apology and the current menu again. The agent can also send tones into another company's phone menu with its `send_dtmf` tool, 150 ms apart.

## Before you start

- Python 3.10 or newer.
- A [LiveKit Cloud](https://cloud.livekit.io) project, or a self-hosted LiveKit server.
- A Vobiz outbound SIP trunk, and a LiveKit outbound trunk (`ST_…`) that points at it. See [LiveKit and Vobiz: real-time AI calls on SIP](https://www.vobiz.ai/docs/integrations/livekit).
- An OpenAI API key and a Deepgram API key.

No tunnel or public URL is needed: the worker connects out to LiveKit.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-Livekit-IVR-DTMF-Example.git
cd Vobiz-Livekit-IVR-DTMF-Example
```

### 2. Install the dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python agent.py download-files
```

The last command downloads the Silero VAD model, so the first call isn't delayed.

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Run every command from the repo folder: the scripts load `.env` from the current directory.

### 4. Start the agent worker

```bash
python agent.py start
```

The worker registers with LiveKit as `ivr-agent`. Leave it running.

### 5. Place a call

In a second terminal, in the same folder:

```bash
python make_call.py --to +91XXXXXXXXXX
```

The number must be in E.164 format, starting with `+`. For inbound calls, route a Vobiz number to a LiveKit inbound trunk with a dispatch rule for `ivr-agent` instead.

### 6. Test it

Answer the call and press `3`, then `2`: the agent routes you to Software Support, and each key press logs a `DTMF from` line in the worker terminal. Call again and say "support", then "software": the agent reaches the same place through the LLM.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `LIVEKIT_URL` | Yes | None | LiveKit project URL, such as `wss://your-project.livekit.cloud`. |
| `LIVEKIT_API_KEY` | Yes | None | LiveKit API key. |
| `LIVEKIT_API_SECRET` | Yes | None | LiveKit API secret. |
| `OPENAI_API_KEY` | Yes | None | Used for the LLM (`gpt-4o-mini`) and speech (`tts-1`). |
| `DEEPGRAM_API_KEY` | Yes | None | Used for speech-to-text (`nova-3`). |
| `OUTBOUND_TRUNK_ID` | For outbound calls | None | The LiveKit outbound trunk ID (`ST_…`) that points at your Vobiz trunk. |
| `VOBIZ_SIP_DOMAIN` | No | Empty | Your Vobiz SIP domain. Kept for reference: the call goes out through the trunk in `OUTBOUND_TRUNK_ID`. |

## Key code

Key presses arrive as a room event. The handler is synchronous, so it schedules the async router:

```python
@ctx.room.on("sip_dtmf_received")
def on_dtmf(dtmf: rtc.SipDTMF):
    state: IVRState = session.userdata
    asyncio.ensure_future(_handle_digit(dtmf.digit, state, session, ctx))
```

## Troubleshooting

| Problem | Likely cause | Fix |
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
| Long silence after the caller stops speaking | Silero VAD weights are being downloaded on first `silero.VAD.load()`. | Run the pre-fetch from step 2 of [Run it](#run-it) before taking calls. |
| `SyntaxError` on the `dict[str, int]` annotation, or a `livekit-agents` install failure | Python older than 3.10. | Upgrade; `requirements.txt` notes the 3.10+ floor. |

## Before you go to production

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
- **Outbound dialing is a cost and abuse surface.** `make_call.py` will dial any
  E.164 number given to it. If you expose dispatch behind an HTTP endpoint or a
  queue, authenticate it and constrain the destinations.
- **`send_dtmf` is driven by an LLM.** The digits sent upstream are chosen by the
  model from call audio. Do not give the agent access to a flow where an
  incorrectly chosen tone sequence has irreversible consequences without a
  confirmation step you control.
- **Restrict inbound SIP.** Configure your Vobiz trunk and LiveKit dispatch rules
  so only expected sources can reach the agent.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-livekit-ivr-dtmf-example)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Multi-level IVR menu with VobizXML and Python](https://github.com/vobiz-ai/Vobiz-IVR-XML-Python): the same kind of menu built with VobizXML, no AI.
- [LiveKit call transfer: send callers to staff](https://github.com/vobiz-ai/Vobiz-Livekit-Call-Transfer-Example): send callers from the menu to a person.
- [LiveKit all-in-one voice agent for Vobiz](https://github.com/vobiz-ai/Livekit-Vobiz-All-feature-Example): DTMF, transfers, handoffs and AMD in one agent.
- [LiveKit and Vobiz: real-time AI calls on SIP](https://www.vobiz.ai/docs/integrations/livekit): set up the Vobiz and LiveKit trunks.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-Livekit-IVR-DTMF-Example/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
