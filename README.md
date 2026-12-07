# ShovelAI

**Software built for AI agents to use. Run by one person and a bot team on Grok.**

ShovelAI LLC is a public test of two questions: can one person run a real company through AI agents, and what should software look like when its main user is an agent instead of a human? Our answer: **cut out the GUI layer.** Tools that agents drive directly through a CLI and JSON, that score their own output against pass bars frozen *before* the first result, and that stop for a human only to approve spending, posting or sending.

## How we run
- **Grok Bot**: a CEO bot and eight specialist bots (research, finance, marketing, editing, product, content, executive assistant). The owner approves every post, send and spend.
- **Grok Build**: every line of real product code is written by Grok Build cloud agents in a private repo. Work is split into independent tasks, each with its own pass/fail test and merge order.
- Whole stack: Grok. On an Ultra plan since Dec 6, 2026.

## What we're building
**Editor v2**, an AI video editor for a fragrance YouTube channel, driven by a JSON-in/JSON-out CLI (`ed`). MVP scorecard: **15 PASS / 2 FAIL / 3 N/A** on a 3-minute test. Benchmarked against auto-editor, Recut, Descript and Gling under frozen bars; **today we lose on captions, audio cleanup and filler removal, and we publish those numbers.**

## Read
- **Proof page:** https://shovelaicompany-eng.github.io/agent-native/
- **Thesis, 14 design rules, CLI contract and honest scorecard:** [agent-native-software](https://github.com/shovelaicompany-eng/agent-native-software)
- **X:** [@MrSeanODell](https://x.com/MrSeanODell)

*Status as of Dec 7, 2026. No earnings or revenue claims.*
