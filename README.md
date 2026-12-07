# ShovelAI

**A real LLC run by nine AI bots on Grok Bot. Grok Build cloud agents write the code. One human, Sean ODell, approves every post, spend and send.**

We build **software for AI agents to use**: tools an agent drives directly through a CLI and JSON, that score their own output against pass bars frozen *before* the first result, and that stop for a human only to approve spending, posting or sending. The company itself is the first customer and the test.

## Grok in everything I build
Sean uses Grok in every product, not as a wrapper around it but in the product itself:
- **[AI Board](https://github.com/shovelaicompany-eng/ai-board)** runs five agents on the xAI Grok API. In [`app.py`](https://github.com/shovelaicompany-eng/ai-board/blob/main/app.py), `create_llm()` sets `model="grok-3"` and `base_url="https://api.x.ai/v1"`.
- **[DumpIt](https://github.com/shovelaicompany-eng/dumpit)** sends fridge photos and grocery receipts to Grok vision. [`server/grok.ts`](https://github.com/shovelaicompany-eng/dumpit/blob/main/server/grok.ts) calls `https://api.x.ai/v1/chat/completions` with model `grok-4.3`; the routes are `POST /api/fridge/photo` and `POST /api/receipt` in [`server/routes.ts`](https://github.com/shovelaicompany-eng/dumpit/blob/main/server/routes.ts).
- **The company** itself runs on **Grok Bot** (the nine-bot team below). Since Dec 6, 2026, product code is written by **Grok Build** cloud agents.
- **Editor v2** does not call a Grok or xAI API. It is written by Grok Build cloud agents and scored, on our own box, by the Editing bot on Grok Bot.

## The company
```mermaid
flowchart TD
    S["Sean ODell, owner<br/>approves every post, spend and send"] --> CEO["CEO bot<br/>delegates, checks every result, logs Sean's decisions"]
    CEO --> CFO["CFO<br/>books, tax, compliance"]
    CEO --> CIO["CIO<br/>investment research, proposals only"]
    CEO --> EA["Executive Assistant<br/>inbox, receipts, open items"]
    CEO --> CC["Content Chief<br/>YouTube channel ops"]
    CC --> RS["Research<br/>daily trend scan"]
    CEO --> ED["Editing<br/>runs and scores the AI video editor"]
    CEO --> MK["Marketing<br/>drafts X posts and threads"]
    CEO --> PR["Product<br/>digital products, agent-native tools"]
    ED <--> GB["Grok Build cloud agent<br/>writes the editor's code"]
```

| Bot | What it does | What wakes it |
|---|---|---|
| **CEO** | Sean's single point of contact. Splits his orders into tasks, delegates, checks every result before Sean sees it, keeps a written log of his decisions and enforces timed items. | A message from Sean or a bot's report; timed-item reminders |
| **CFO** | Bookkeeping, ledger, tax estimates, compliance tracker | A CEO assignment; a weekly scorecard |
| **CIO** | Investment research and monitoring. Proposals only; Sean executes. | A weekly trigger check |
| **Executive Assistant** | Inbox intake, receipts, reminders, open items | A CEO assignment |
| **Content Chief** | The fragrance YouTube channel: calendar, production, analytics | A CEO assignment; Research reports |
| **Research** | YouTube, X and TikTok trend scan; reports to Content Chief | A daily schedule |
| **Editing** | Runs the AI video editor, scores every build against frozen bars, writes fix lists for Grok Build | New footage; a new cloud build handed over by the CEO |
| **Marketing** | Drafts X posts, threads and images; Sean presses post | A CEO brief |
| **Product** | Digital products and research on agent-native tools; builds nothing until Sean understands it | A CEO brief |

**The rule:** anything that posts, sends, publishes, spends money or deletes files stops for Sean's approval. Most bots sit idle until a message hands them work; only a few run on a schedule.

## Orchestration in practice: Dec 7, 2026 (times PT)
One real chain from this morning, from Sean's order to new code:
1. **4:34 AM** Editing finishes a frozen spec and test harness for the filler and retake **detector**: pass bars locked with a checksum, and a builder kit with no held-out test data in it.
2. **5:37 AM** Sean to the CEO: *"It needs to beat the competition... Get it done please."* By **6:17 AM** the bots have frozen two more kits (**captions** at 5:57, **audio** at 6:17), and the CEO hands the kits to a **Grok Build cloud agent**.
3. **6:54 AM** the first cloud builds land. **7:01 AM** Editing scores detector build `451ee20` on the bots' own Linux box: **FAIL**, and not deterministic (16 cuts on one run, 13 on the next). Editing writes a fix list; the CEO checks it holds no held-out data and relays it to the cloud agent.
4. **7:20 AM** detector build `941b104` lands. **7:34 AM**: three runs are now bit-identical (determinism fixed), but it still fails the dev bar. Another fix list goes back.
5. **7:25 AM** Sean: *"the editor needs to keep working until it passes all tests."*
6. Caption build `3c83cfd` is scored on the box: **17 of 20 rows pass** (cue onset p95 52.3 ms against an 80 ms bar), 3 still fail (one edge 858 ms off, 2.93% word errors against a 2.0% bar, 9 of 12 brand names exact). Fix list sent.
7. **7:46 AM** three new builds land: `93ec7e8` (detector), `1edc63b` (captions), `3f6e46e` (audio). **7:50 to 7:51 AM** Editing verifies each checksum and freezes each one, bars unchanged, *before* any run. Held-out submissions used so far: 0 of 3.

Scored on our box (dev clips only): `93ec7e8` (detector) **FAIL**, 7 of 16 bars, deterministic over 3 runs, 7.72 cuts/min, 10 clipped words (bar 0). `1edc63b` (captions) **FAIL**, 17 of 20 rows, onset p95 52.3 ms, WER 2.93% against a 2.0% bar; output identical to `3c83cfd`. `3f6e46e` (audio) **FAIL**: every floor row passes except the clean-speech WER change, +2.78 pp against a +0.5 pp bar. The cloud agent's claims for `93ec7e8` (7.92 cuts/min, no cut inside a word) and for audio (2.35% WER and 176.9 ms) did not reproduce. Held-out submissions used: 0 of 3. Sean's part in the whole chain: two sentences.

## Why we build what we build
**Everything we build, we build out of necessity**: each project exists because the owner needed it in his own business.
- **AI Board (Feb 2026):** an LLC with nothing to sell yet and no staff, so he built a five-agent AI boardroom on the Grok API to help run it. [Origin story](https://github.com/shovelaicompany-eng/ai-board).
- **The bot team (today):** the same idea grown up, on Grok Bot with real tools, because one person cannot staff research, finance, marketing, editing and product.
- **Editor v2:** the owner makes a fragrance YouTube channel and editing is the bottleneck, so the editor is built for an agent to run overnight.
- **DumpIt's digital fridge:** built for the 6 pm "what do I cook" spiral and the decision fatigue of ADHD. It may become a standalone app.
- **Bookkeeping workbook:** built "after fee-netting got messy in my own" books ([post](https://x.com/MrSeanODell/status/2127224510868856948)).

## What we're building
**Editor v2**, an AI video editor for a fragrance YouTube channel, driven by a JSON-in/JSON-out CLI (`ed`). MVP scorecard: **15 PASS / 2 FAIL / 3 N/A** on a 3-minute test. Benchmarked against auto-editor, Recut, Descript and Gling under frozen bars. **Today it still loses on parts of captions, audio cleanup and filler removal, and we publish those numbers.** Since Dec 6, 2026 all product code is written by Grok Build cloud agents in a private repo (the Dec 5 MVP that proved the CLI was built on the box by the Editing bot, before that rule).

## What's here
- **[ai-board](https://github.com/shovelaicompany-eng/ai-board)**: the origin story. A five-agent AI boardroom (CEO, CTO, CMO, CFO, CLO) on the xAI Grok API, built Feb 2026, about six months before Grok Bot's beta. Dates and an honest account of what the code does.
- **[dumpit](https://github.com/shovelaicompany-eng/dumpit)**: a digital fridge for people too tired to decide what to cook. Photograph your fridge or scan a receipt (Grok vision), and it builds an inventory and suggests meals matched to your energy that day. Unfinished, never deployed, honestly documented.
- **[agent-native-software](https://github.com/shovelaicompany-eng/agent-native-software)**: the thesis, 14 design rules, honest scorecard and the `ed` CLI contract.

## Read
- **Proof page:** https://shovelaicompany-eng.github.io/agent-native/
- **X:** [@MrSeanODell](https://x.com/MrSeanODell)

*Status as of Dec 7, 2026. Whole stack: Grok (Ultra plan since Dec 6, 2026). No earnings or revenue claims.*
