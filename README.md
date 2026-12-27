# Game Dev Vibecode Dictionary

**360 game development terms in plain English, each with a prompt you can try.** Made by [Buzz1e](https://www.youtube.com/@imbuzz1e) for people making games with AI.

[**Read A–Z on GitHub**](A-Z.md) · [**Free 68-page PDF**](https://raw.githubusercontent.com/buzz1ebee/game-dev-vibecode-dictionary/main/Buzz1e-Dictionary.pdf) · [**Download everything**](https://github.com/buzz1ebee/game-dev-vibecode-dictionary/archive/refs/heads/main.zip)

### Start with the problem

You ask for a stronger sword. The AI doubles its damage. Your sword still feels like a pool noodle.

> On contact, pause both fighters for 0.06 seconds. Keep damage at 10. On a miss, let the swing continue. Show me how to test both cases before editing.

The pause is **hit stop**. Compare a hit and a miss with the same weapon. If the miss freezes too, the pause may be attached to the button press instead of contact.

| What you want to fix | Start here | PDF |
| --- | --- | --- |
| Follow *How to Talk to AI When Making Games* | One-page glossary and four worked examples | 2–6 |
| Describe a change without knowing the term | Reusable prompt | 7 |
| Find a mechanic, tool or workflow | Production, code, game feel, art, sound and QA | 8–27 |
| Plan a game or tune a rule | Pitch, production, controls, loot, story and accessibility | 28–38 |
| Check AI output and build the game | AI evaluation, physics, online play, shaders and animation | 39–48 |
| Finish the game and its trailer | Testing, permissions, editing, release and live operations | 49–58 |
| Reach players and understand results | Store pages, ads, analytics, experiments and community | 59–68 |

### Copy this prompt

> Right now, [what happens]. I want [what should happen instead]. Keep [what already works] unchanged. What is this called in game development? Explain two options in plain English and the trade-off with each. Ask about anything unclear. Give me a normal test and an edge case. Wait before changing any files.

### Pick a format

- [A–Z](A-Z.md) works directly on GitHub. Use Find to look for a symptom.
- [PDF](Buzz1e-Dictionary.pdf) has clickable topic indexes on pages 1 and 28.
- [Editable Excalidraw board in the ZIP](https://github.com/buzz1ebee/game-dev-vibecode-dictionary/archive/refs/heads/main.zip) has 68 frames. Extract the ZIP and open **Game-Dev-Vibecode-Dictionary.excalidraw** in Excalidraw.
- [CSV](Dictionary.csv) lets you filter by topic, role, workflow or tool in a spreadsheet.
- [Offline search](https://github.com/buzz1ebee/game-dev-vibecode-dictionary/archive/refs/heads/main.zip) works by extracting the ZIP and opening **index.html** in your browser. Keep the PDF beside it.
- [Workflows and sources](Sources.md) connects each of the 60 topics to a role, example tools and further reading.

### Check the numbers before buying ads

Imagine a campaign spends **$40**, gets **8,000 impressions**, **80 clicks** and **20 attributed installs**, and earns **$60 in attributed revenue** over the same measurement window.

| Question | Calculation | Result |
| --- | --- | --- |
| How often did people click? | 80 ÷ 8,000 | 1% CTR |
| What did 1,000 impressions cost? | $40 ÷ 8,000 × 1,000 | $5 CPM |
| What did each click cost? | $40 ÷ 80 | $0.50 CPC |
| What did each install cost? | $40 ÷ 20 | $2 CPI |
| What revenue was credited per dollar spent? | $60 ÷ $40 | 1.5× ROAS |

That leaves $20 before store fees, refunds and other costs. To estimate profit, account for those costs and check how the platform credits sales. To test whether ads caused extra sales, compare against a suitable control group.

### A few words change meaning

- **Alpha** can describe image transparency or an early playable build. Ask which features work before planning an alpha test.
- **Beta** is a test phase whose scope varies by team. A beta branch is a way to deliver a separate build.
- **AI** might mean the coding assistant that helps build the game or the behaviour system that controls an enemy. Name which one you mean.
- **Post-production** for a trailer includes editing, sound and delivery. A released game may continue through patches, events and live operations.

The prompts are starting points. Use a copy of your project for experiments, inspect changes and verify outcomes in play. The platform examples are educational. Check current rules directly before release.
