# ShovelAI

**Software built for AI agents to use. Run by one person and a bot team on Grok.**

ShovelAI LLC is a public test of two questions: can one person run a real company through AI agents, and what should software look like when its main user is an agent instead of a human? Our answer: **cut out the GUI layer.** Tools that agents drive directly through a CLI and JSON, that score their own output against pass bars frozen *before* the first result, and that stop for a human only to approve spending, posting or sending.

## Why we build what we build
**Everything we build, we build out of necessity**: each project exists because the owner needed it to solve a real problem in his own business.
- **AI Board (Feb 2026):** an LLC with nothing to sell yet and no staff, so he built a five-agent AI boardroom on the Grok API to help run it. [Origin story](https://github.com/shovelaicompany-eng/ai-board).
- **The bot team (today):** the same idea grown up, on Grok Bot with real tools, because one person cannot staff research, finance, marketing, editing and product.
- **Editor v2:** the owner makes a fragrance YouTube channel and editing is the bottleneck, so the editor is built for an agent to run overnight.
- **DumpIt's digital fridge:** the brief describes the 6pm fridge spiral and decision fatigue of ADHD, and why existing tools fail those users. Sean may spin the fridge out as a standalone app.
- **Bookkeeping workbook:** built "after fee-netting got messy in my own" books ([post](https://x.com/MrSeanODell/status/2127224510868856948)).

## How we run
- **Grok Bot**: a CEO bot and eight specialist bots (research, finance, marketing, editing, product, content, executive assistant). The owner approves every post, send and spend.
- **Grok Build**: since Dec 6, 2026 all product code is written by Grok Build cloud agents in a private repo (the Dec 5 editor MVP that proved the CLI was built on the box by the Editing bot, before that rule). Work is split into independent tasks, each with its own pass/fail test and merge order.
- Whole stack: Grok. On an Ultra plan since Dec 6, 2026.

## What we're building
**Editor v2**, an AI video editor for a fragrance YouTube channel, driven by a JSON-in/JSON-out CLI (`ed`). MVP scorecard: **15 PASS / 2 FAIL / 3 N/A** on a 3-minute test. Benchmarked against auto-editor, Recut, Descript and Gling under frozen bars; **today we lose on captions, audio cleanup and filler removal, and we publish those numbers.**

## What's here
- **[ai-board](https://github.com/shovelaicompany-eng/ai-board)** (start here): the origin story. A five-agent AI boardroom (CEO, CTO, CMO, CFO, CLO) on the xAI Grok API, built Feb 2026, six months before Grok Bot's beta. Dates and an honest account of what the code does.
- **[dumpit](https://github.com/shovelaicompany-eng/dumpit)**: a digital fridge for people too tired to decide what to cook. Photograph your fridge or scan a receipt (Grok vision), and it builds an inventory and suggests meals matched to your energy that day. Fridge photo ID, receipt scan, inventory-aware meal ideas and energy adaptation are built; step-by-step cooking mode is still in design. Never deployed, honestly documented.
- **[agent-native-software](https://github.com/shovelaicompany-eng/agent-native-software)**: the thesis, 14 design rules, honest scorecard and the `ed` CLI contract.
- **Proof page:** https://shovelaicompany-eng.github.io/agent-native/

## Read
- **Proof page:** https://shovelaicompany-eng.github.io/agent-native/
- **Thesis, 14 design rules, CLI contract and honest scorecard:** [agent-native-software](https://github.com/shovelaicompany-eng/agent-native-software)
- **X:** [@MrSeanODell](https://x.com/MrSeanODell)

*Status as of Dec 7, 2026. No earnings or revenue claims.*
