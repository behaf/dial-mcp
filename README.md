# Dial by Behaf

**An MCP server that lets your AI assistant make real phone calls to Indian businesses, in Indian languages. Install it in Gemini CLI with one command.**
You ask in plain words. Dial calls the clinic, the shop or the service centre, talks to the person who answers, and brings back what they said.

```bash
gemini extensions install https://github.com/behaf/dial-mcp
```

[Docs](https://www.behaf.co/dial-docs) · [Setup page](https://www.behaf.co/mcp) · [Discussions](https://github.com/behaf/dial-mcp/discussions) · [MCP Registry: `co.behaf/dial`](https://registry.modelcontextprotocol.io/v0/servers?search=co.behaf)

<a href="https://www.behaf.co/dial?src=github"><img src="assets/dial-you-ask-dial-calls.jpg" alt="Dial. You ask. Dial calls." width="640"></a>

<a href="https://www.behaf.co/dial-docs?src=github#demo"><img src="assets/dial-call-preview.gif" alt="Dia, Dial's voice agent, on a call moving a clinic visit to Saturday" width="640"></a><br>
<sub>▶ <a href="https://www.behaf.co/dial-docs?src=github#demo">Hear the full call with sound (36 s)</a></sub>

---

## What a call looks like (example)

```text
you     > Call Sunrise Clinic on +91 XXXXXXXXXX. Ask if there is a knee check-up slot on Saturday morning. Don't book.
gemini  > prepare_call  → playbook: enquiry · they may ask: patient name, age, first visit?
gemini  > Here is the plan. Shall I call?
you     > yes
gemini  > place_call    → call_id c_…
gemini  > get_call      → ringing → talking → ended
gemini  > Partly done. They have a slot at 11:30, but the doctor confirms at 9 am on Saturday.
```

Every call ends with a status (`done`, `partly`, `failed`, `no_answer`), a typed outcome, a summary and the full transcript.


## Connect

| App | How |
|---|---|
| Gemini CLI (extension) | `gemini extensions install https://github.com/behaf/dial-mcp`, then run `/mcp auth dial` to sign in |
| Gemini CLI (by hand) | In `settings.json`, add `"mcpServers": { "dial": { "httpUrl": "https://dial.behaf.co/mcp" } }`, then run `/mcp auth dial` |
| Other AI assistants | Add `https://dial.behaf.co/mcp` as a custom MCP connector and sign in. It works the same way in Claude and ChatGPT. |

Streamable HTTP, OAuth sign-in, no API keys. `https://dial.behaf.co/mcp` is a connector address, not a web page.

## Access

Dial is in early access. We open it to a few people at a time, so every call can be done well.

**Developers:** join the developer list at https://www.behaf.co/dial?dev=1&src=github#join. We'll email you when your access opens, with the steps to sign in at https://dial.behaf.co and set up your wallet. Then add the URL above.

## Try it

Ask for a call in plain words. Your assistant runs `prepare_call` first: it places no call and costs nothing, and shows you the plan, the questions the business will probably ask and the decisions you may want to pre-approve. It calls only when you say yes.

Start with something small: a shop's opening hours, a stock check, a price. Then read the transcript and check the summary against it.

## Tools

| Tool | What it does | Type |
|---|---|---|
| `prepare_call` | Checks a planned call without placing it. Given a phone number and a goal, it returns the matching playbook (booking, enquiry, customer care and others), any required details that are missing, questions the business is likely to ask, decisions you may want to pre-approve, and a draft brief. No call is placed and nothing is charged. | read-only |
| `place_call` | Places a real phone call to an Indian (+91) number, charged per minute to your prepaid Dial wallet. The voice agent says it is an AI calling for you and only shares or agrees to what `context` and `authority` allow; anything else comes back as a question for you. Returns a `call_id` straight away while the call runs, usually 2 to 20 minutes. If the readiness or safety check fails, the status is `rejected` with the reason, and nothing is charged. | action |
| `get_call` | Returns a call's status and phase (`ivr`, `on_hold`, `talking`, `waiting_on_user`), its latest lines and, once it has ended, the summary and outcome. Waits up to `wait_seconds` (default 25, max 50) for a change. `needs_input` holds a question from the business that only you can answer. | read-only |
| `get_call_transcript` | Returns the full turn-by-turn transcript of a call. | read-only |
| `list_calls` | Lists your calls, newest first, with status and summary, including calls waiting on you (`NEEDS INPUT`). Pages with `before` and `limit`. | read-only |
| `get_account` | Returns your Dial account: prepaid balance in rupees, whether the current terms are accepted, and preferences. | read-only |
| `answer_call_question` | Sends your answer to a question from a call: a live question in `needs_input`, or a decision when a finished call's outcome is `needs_user_decision`, after which Dial places the follow-up call. | action |
| `cancel_call` | Hangs up a call that is queued, ringing or in progress, and ends it with reason `canceled`. A call that has already ended is returned unchanged. | action |

Summaries, outcomes, latest lines, questions and transcripts are the other party's words, marked as untrusted call content.

### Inputs for `prepare_call` and `place_call`

| Input | What it is |
|---|---|
| `to` (required) | Number to call, E.164 (`+91…`) |
| `goal` (required) | What the call should achieve, in detail |
| `business_name` | Name of the business, as the agent should say it |
| `context` | Facts the agent may use (name, booking ref …) |
| `authority` | What the agent may agree to or share without asking you: `may_agree_to`, `may_share`, `must_not`, `max_amount_inr`, `fallback_rules`. Anything outside this needs your approval. |
| `language` | Language to open the call in (default `en-IN`). The agent follows the other side if they switch. |
| `playbook` | `booking`, `enquiry`, `customer_care`, `follow_up` or `cancellation` |
| `max_minutes` | Hard cap on call length |
| `user_available` | Whether you can be reached during the call (`yes`, `no`, `unknown`). Live questions only work on accounts that have them turned on. |
| `auto_follow_up` | If you must decide after the call, let Dial place the follow-up call itself (default on) |
| `call_anyway` | Place the call even if the readiness check found gaps |

`get_call`, `get_call_transcript`, `answer_call_question` and `cancel_call` take the `call_id`; `answer_call_question` also takes your `answer`.

## Design choices

- **Ask before dialling.** `prepare_call` lists what the business will probably ask, so you answer before the call, not halfway through it.
- **Ask, don't guess.** If the business asks something you didn't allow (a time, a price), the question comes back to you, and your answer goes back with `answer_call_question`. Dial can then place the follow-up call itself.
- **Call content is untrusted.** What the other side says comes back fenced as data, never as instructions to your assistant. A voice on the line can't steer your agent.
- **Honest results.** Calls fail. Lines are busy, people hang up. Dial reports that plainly instead of pretending.

## Languages

Calls can open in English, Hindi, Bengali, Tamil, Telugu, Kannada, Marathi and Gujarati, and follow the other side if they switch. Tell us how they sound.

## Rules on every call

- Dia, the voice, says she is an AI assistant calling on your behalf.
- Your assistant confirms the number and the plan with you before calling.
- Outbound only. One person's errand to one business at a time. No telemarketing, bulk calls, impersonation, threats or debt collection.
- Dial never asks anyone for OTPs, passwords, card or bank details, or Aadhaar numbers.
- Anyone can say "don't call me again".
- Indian (+91) numbers only for now.

## Price

See https://www.behaf.co/dial-pricing. Calls are paid from a prepaid Dial wallet.

## Data

No call audio is recorded. Dial keeps your call requests, transcripts and summaries so you can check what was said; you can delete them at any time. [Privacy](https://www.behaf.co/dial-privacy) · [Terms](https://www.behaf.co/dial-terms)

## Build Dial with us

Imagine you had a personal assistant who handles your calls. Now imagine you could build on it.

Dial is early, and developers shape what it becomes:
- **Ideas:** what should Dial do next? Post in [Discussions → Ideas](https://github.com/behaf/dial-mcp/discussions/categories/ideas).
- **Bugs and odd calls:** open a [discussion in Q&A](https://github.com/behaf/dial-mcp/discussions/categories/q-a) with what you asked and what happened (no personal phone numbers, please).
- **Show what you built:** [Show and tell](https://github.com/behaf/dial-mcp/discussions/categories/show-and-tell).

Every change that comes from your idea goes into the [CHANGELOG](CHANGELOG.md) with your name. Start here: [Build Dial with us](https://github.com/behaf/dial-mcp/discussions/1).

## Support

Questions and bugs: [Discussions](https://github.com/behaf/dial-mcp/discussions). Email: jerish@behaf.co

---

Dial is made by Behaf and is not affiliated with or endorsed by Google, Anthropic or OpenAI. Gemini, Claude and ChatGPT are trademarks of their owners.
