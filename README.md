# ZeroWake

**The voice-first on-call agent that fixes the 3 AM page with your words — and lets you sleep through the next repeat.**

ZeroWake can change production only when the engineer's own transcript contains the required consent phrase.

[![CI](https://github.com/meghali54/ZeroWake/actions/workflows/build.yaml/badge.svg)](https://github.com/meghali54/ZeroWake/actions/workflows/build.yaml)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.12-3776ab)](pyproject.toml)
[![Built on AWS](https://img.shields.io/badge/built%20on-AWS-ff9900)](docs/architecture.md)
[![Author](https://img.shields.io/badge/created%20by-meghali54-181717?logo=github)](https://github.com/meghali54)

**Architecture:** [the voice path](#architecture) · **Business case:** [docs/business-case.md](docs/business-case.md) · **Built on AssemblyAI:** [the transcript is the authorisation](#built-on-assemblyai--the-transcript-is-the-authorisation) · **Try it locally, no AWS:** `make setup && make local`

> **HackOdisha 6.0 Pitch:** ZeroWake turns an AWS 3 AM incident into an evidence-backed, voice-approved remediation. AssemblyAI powers the live speech, turn-taking, barge-in and transcript; AWS provides the incident evidence and a tightly scoped, verified execution path. The transcript—not a model's claim—must contain the engineer's exact consent phrase. Run the full demo locally with moto; no AWS account is required.

## HackOdisha 6.0 Overview

Created and modified by **[Meghali Dutta (`@meghali54`)](https://github.com/meghali54)** for **HackOdisha 6.0**, focused on real-world production reliability and zero-trust execution boundaries:

- **Voice-gated production safety:** An LLM can suggest a tool call, but only exact spoken/typed phrases verified against the AssemblyAI transcript—with per-word confidence scoring and channel isolation—can unlock a change.
- **Zero-trust blast-radius control:** Strict code and data allowlists (`sg.restore_ingress`, `sg.revoke_ingress`, `ecs.force_redeploy`), golden security-group snapshots, dry-runs under a scoped remediator role, and Step Functions verification before marking an incident resolved.
- **Sleep Contracts for repeat faults:** Time-bounded, scoped contracts resolve recurring incidents automatically without waking the engineer a second time, while logging an audit certificate and opening a CloudFormation + postmortem pull request.
- **Judge-ready in two minutes:** Full local simulation via `make setup && make local` (`?night=1` unattended night run or `make judge`), requiring no AWS account or live billing to evaluate.

It is 3 AM. Payments are failing. You are alone, half-asleep, phone in hand. You need four answers — *is it real, what changed, what do I do, can I go back to sleep* — and today's tools answer, at most, the first one.

ZeroWake finds the CloudTrail change behind the alarm, proves it against a golden snapshot of the security groups, proposes exactly one allowlisted fix and dry-runs it under a locked-down role. Then it waits for your voice. You say **"approve fix one"**; those words — the ones AssemblyAI actually transcribed, not an argument a model wrote — are what unlock the change. A Step Functions loop applies it and refuses to say *recovered* until CloudWatch agrees. You say **"grant contract for seven days"**, and the next time the same fault fires it is fixed while you sleep. You say **"open the pull request"**, and the rule is restored in the CloudFormation template with the postmortem attached — because the alarm clearing was never the end of the incident.

> ### Judge this in 90 seconds (HackOdisha 6.0 Demo Guide)
>
> 1. **With a microphone** — start the console (`make local` or deployed stack), enter the session passcode, press **Connect** and say *"what happened"*, then *"fix it"*. **Interrupt the read-back while it speaks** — the fix is withdrawn and the approval phrase stops working. Say *"fix it"* again, then *"approve fix two"*, and watch the verify loop.
> 2. **Without a microphone** — press **Connect** anyway and refuse the permission: the session still opens and the composer takes typed lines, under the identical consent rules (*"yes, do it"* is refused; the exact phrase is not, and the certificate records it as **typed**, never as heard). Or skip the conversation entirely — the board and the *Audit* page need no microphone and no passcode.
> 3. **In a terminal, if you would rather read than click** — `make setup && make local`, then `make judge` in another shell (or open `http://localhost:8000/?night=1` and the whole night plays unattended; the scripted night is local-mode only, because it breaks its own infrastructure to do it). It drives the real tools with the real consent rules and prints the night: the cause, the change behind it, the proposal, *"yes, do it"* being **refused**, the exact phrase working, CloudWatch agreeing, and the consent certificate that justifies the change. No AWS account; the only thing simulated is AWS.
> 4. **The proof, on the *Audit* page** — **▶ Listen** plays the AssemblyAI session recording behind any approval. **◎ How clearly was it heard?** re-transcribes that recording *per channel* and scores the phrase by its **weakest word** — on a live phone approval: **95 %**, weakest word `fix`, found at 40.1 s **on the caller's channel**, because the agent reads the phrase back too and its own voice is not consent.
> 5. **Low-confidence gating in action** — an approval heard at 75 % is refused, heard again at 74 % and refused again, and typed instead. Nothing reaches production until the words were certain.
>
> Latency, measured from the calls the suite actually placed rather than asserted: [docs/assets/benchmark.md](docs/assets/benchmark.md) (`make bench` regenerates it).

<table><tr>
<td width="52%"><img src="docs/assets/bargein.gif" alt="Speaking over the read-back withdraws the proposed fix" /></td>
<td><b>Interrupt it, and the fix is withdrawn.</b><br/><br/>
ZeroWake is reading the blast radius back; the engineer speaks over it.
The reply is marked <i>interrupted</i>, <code>cancel_proposal</code> runs, and the console says
<i>“Fix 1 withdrawn — you spoke over the read-back, so nothing was applied.”</i><br/><br/>
Saying <code>approve fix 1</code> now is refused: the proposal is gone until it is proposed again.
Turn-taking, with a safety meaning.<br/><br/>
<sub>Test: <code>tests/test_voice_tools.py::test_cancel_proposal_withdraws_the_pending_fix</code></sub></td>
</tr></table>

![ZeroWake](docs/assets/landing.gif)

<table><tr>
<td><img src="docs/assets/night-board.png" alt="Night Board" /></td>
<td><img src="docs/assets/analytics.png" alt="Analytics" /></td>
</tr><tr>
<td align="center"><sub>Night Board: the incident, the conversation, the evidence</sub></td>
<td align="center"><sub>Analytics: recovery, sleep and cost across nights</sub></td>
</tr></table>

## Try it in two minutes, no AWS account

```bash
make setup            # once: uv venv, CPU torch, the package, npm ci
make local            # console + FastAPI + in-process moto on http://localhost:8000

Open http://localhost:8000/?night=1 (or press ▶ Run the night on the board). ZeroWake types the engineer's lines for you: can you fix it → approve fix 1 → yes → grant contract for seven days; then the same fault fires again and is fixed under the contract with nobody woken. Every tool call, dry run, verification and contract you see is the production code path against moto — only Bedrock is scripted.

What it does, in one incident

CloudWatch alarm fires ──▶ Lambda (Nova 2 Lite on Bedrock)   RCA + change correlation
                            │  + Cordon / Nova Embeddings      (keeps the anomalous log sections)
                            │  + security-group drift check    (deterministic, exact resource ids)
                            │  + CloudTrail change ledger      (EventBridge-fed: what changed, by whom)
                            ▼
                     DynamoDB incident ──▶ Night Board (S3 + CloudFront)
                                                │
              you, in the browser ◀────────────▶ Strands agent on Nova 2 Lite
              (Transcribe streaming STT,          seven tools · every sentence cites its evidence
               Polly TTS with speech marks)       "can you fix it?"  → propose_fix (dry run, blast radius)
                                                  "approve fix one"  → approve_fix (checked against YOUR transcript)
                                                                         │
                                                  Step Functions  DryRun → RequireApproval → Execute → Wait → Verify ×6
                                                  (write-only remediator role, tag-scoped IAM, idempotent)
                                                                         │
                                                  Resolved ⟵ alarm OK *after* the fix · error metric 0 · rule present
                                                  Escalate ⟵ anything else pages a human
              "handle this yourself next time?" → grant_sleep_contract (read-back, then the exact phrase)

## AssemblyAI APIs Used in ZeroWake

| AssemblyAI API | What it does here | Where |
|---|---|---|
| **Voice Agent API** (`wss://agents.assemblyai.com/v1/ws`) | Full duplex in the browser: Universal-3 Pro STT, turn detection, barge-in, the managed LLM, TTS, and the nine ZeroWake tools declared as client-side functions — every `tool.call` comes back to the browser, which runs it on the voice Lambda with the transcript the API produced. English and Hinglish in and out. | `web/src/voice/assemblyai.ts`, `voice_turn.py` (`POST /tools/<name>`) |
| **Voice Agent API, on a telephone line** (`audio/pcmu`) | The same socket, the same nine tools, with a phone call on the other side instead of a laptop. The API takes **G.711 µ-law natively**, and a phone line is µ-law already, so the carrier's frames are forwarded **untouched in both directions** — no resampling, no transcoding. Turn detection is loosened for a noisy line and the agent is told there is no screen. An engineer in bed reaches the same agent, under the same consent rules. | `beacon/phone/` ([docs/phone.md](docs/phone.md)) |
| **Pre-recorded transcription** (`/v2/transcript`, language detection, `keyterms_prompt`) | Telegram voice notes: the file is uploaded from the Lambda, transcribed with **word-level confidence**, and a mumbled "approve fix one" is refused with the confidence it was heard at. | `telegram.py`, `telegram_bot.py` |
| **Dual-channel transcription** (`dual_channel`) | The agent reads the approval phrase back, so it is in the recording twice — once from each party. A phone call is recorded with the caller on one channel and the agent on the other, and every utterance is labelled by channel, so **the sentence that changed production is attributable to the human** without inferring speakers. A change whose phrase appears only on the agent's channel fails the check. | `aai.py` (`transcribe_call`), `beacon/phone/attest.py` |
| **Session recordings** (`GET /v1/sessions/{id}`) | Every approval and contract made in a live session stores the session id; the audit page plays the recording behind the quote (**▶ Listen**), and the postmortem cites it. | `voice_turn.py` (`GET /recordings/<id>`), `web/src/components/Reports.tsx` |
| **Summarization** (`summary_model: conversational`) | *"Summarise the session"* on an audit row: AssemblyAI transcribes its own recording of the conversation and summarises it, redacted; the result is kept on the incident and printed in the postmortem as **the night in the engineer's words**. | `aai.py`, `voice_turn.py` (`POST /sessions/<id>/summary`) |
| **PII redaction** (`redact_pii`, hashed) | A voice note at 3 AM can carry a colleague's name or a customer's number. Consent is checked against the words as heard, in memory; what is *written* to the approval row, the audit and the pull request is the redacted text. | `telegram.py`, `voice_tools.py` (`_quote`) |
| **Word-level confidence on every channel** (`/v2/transcript`, `words[].confidence`, `dual_channel`) | A live turn carries **no** confidence — `transcript.user` has text and no number — so a browser or phone approval was applied without one, while the same words on Telegram had to clear 85 %. AssemblyAI now re-transcribes **its own recording of the session** afterwards, **per channel**, and scores each phrase that unlocked a change by its **weakest word**; a poor score is flagged in the audit. Per channel matters twice over: the agent reads the phrase back, so a mono transcript would happily score the agent's own voice as the engineer's consent — and the agent is the louder of the two, so a downmix buried the side that matters. One standard, whichever channel carried the words. | `aai.py` (`audit_session`), `phone/attest.py`, `voice_turn.py` (`POST /sessions/<id>/attest`) |
| **Multilingual transcription** (Universal-3 Pro, Devanagari output) | The engineer can work in Hinglish, and on a narrowband line AssemblyAI writes an English consent phrase in Devanagari often enough to matter: live calls returned `अप्रूव फिक्स टू` and `अप्रूव फिक्स थ्री।` for "approve fix two/three". One definition of the consent vocabulary maps those before matching, so the same words unlock the same change in either script — while `इसको फिक्स कर दो` (*please fix this*) still does not, because Hindi cardinals are deliberately not mapped: `दो` is both "two" and "give". | `consent_phrase.py`, `voice_tools.py`, `phone/attest.py` |
| **Temporary tokens** (`GET /v1/token`) | The browser never sees the API key; the Lambda mints a 10-minute token per session. | `voice_turn.py` (`POST /assemblyai/token`) |

Three behaviours the socket makes possible, each with a test or a harness run behind it: **barge-in withdraws the fix** (`cancel_proposal`, the interrupted read-back cannot be approved), **drop-safety** (an approval spoken before the socket dies never executes — execution is a Lambda call after `tool.call`, never socket state), and **the night ends with a pull request** (`open the pull request` → `open_fix_pr` restores the rule in the CloudFormation template and files the postmortem; nothing is merged). Details and measured latencies: [docs/assemblyai.md](docs/assemblyai.md); the plan: [docs/assemblyai-roadmap.md](docs/assemblyai-roadmap.md); Telegram: [docs/telegram.md](docs/telegram.md); the PR: [docs/fix-at-source.md](docs/fix-at-source.md).

## Tests that speak

Unit tests prove the tools are safe. They cannot prove that *saying* something runs the right tool, that agreement is not consent, or that interrupting a read-back really withdraws a fix — those properties live in speech and turn-taking.

```bash
make local && make voice-test        # six spoken scenarios in the browser path
make local && make phone-test        # five scripted calls down a telephone line

Each scenario renders the engineer's lines with Polly, streams them into the AssemblyAI Voice Agent API as microphone audio, runs every resulting tool.call against the local ZeroWake instance exactly as the browser would, and asserts on what was heard, which tools ran, and how the incident ended.
