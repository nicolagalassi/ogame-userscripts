# OGame userscripts

A small collection of userscripts for **OGame v13** (they still run on v12). Each one is a single,
self-contained file: install the file, that is the whole tool. They share no code and no settings —
you can run one, all of them, or none.

> **Status: nothing here has been submitted for toleration.** Any tool that runs inside the OGame
> page must be reviewed and tolerated by the OGame Origin team *before* being published. Until that
> happens this repository is private and none of these scripts are distributed. See
> [AGENTS.md](AGENTS.md) §5.

---

## The scripts

| Script | What it does |
|---|---|
| [**Item Helper for OGame**](https://github.com/nicolagalassi/OGItemHelper) | Moved to its own repository, [nicolagalassi/OGItemHelper](https://github.com/nicolagalassi/OGItemHelper), with its full history. A searchable inventory box on the shop page: what you own, what is already active on this planet, item durations grouped under one button, and a jump to the same item on the next planet. |
| [`OGLightRedirectPlus.user.js`](OGLightRedirectPlus.user.js) | **OGLight Redirect Plus** — two options for OGLight's "Redirect to the next planet/moon" after an expedition: move on only after N sends from the same planet/moon (e.g. 5 from each moon), and a skip list of planets/moons the redirect jumps over. A small bar on the fleet page sets both. It never sends anything — every fleet still leaves on your own Enter — and it only acts while OGLight's own redirect option is on. **Gray area: needs ToolDev approval before publishing** (AGENTS.md §3). |
| [`OrionAddonsForOGLight.user.js`](OrionAddonsForOGLight.user.js) | **OGLight Orion Addons** — add-ons for **OGLight** for Project Orion, on every OGame universe. Keeps OGLight starting while an Orion building is in the build queue; real costs for the Orion buildings (Interstellar Anomaly Scanner, control center), which OGLight shows as 0 or not at all, drawn in OGLight's own cost grid with its level arrows and to-do list. (The wave simulator button moved to OGame Orion Calculator 1.7.0.) Display only; no requests to the game. |
| [`OrionCalculator.user.js`](OrionCalculator.user.js) | **OGame Orion Calculator** — Project Orion, on every OGame universe; texts in Italian or English. On the scanner and on the active missions, laid out like Future's Orion module in OGLight's colours: a tile per reward and for the lithium, what each anomaly pays in MSU per hour of lithium production (best first, gold outline), a launch plan per scanned anomaly that holds back the lithium the anomalies already under way will need, a switch on each mission to count it in that planning or not, and on every wave a button, in place of the game's Sim, that opens the simulator chosen in OGLight pre-filled with the wave (exact, from the game's API data) against your fleet at the anomaly. Above the scanner and the missions overview, a **Lithium** box: production, scans possible, free lithium, held back, in the bar, and every anomaly remembered with its switch. Keeps an **anomaly archive** in this browser (level, stars, PvP/PvE, type, waves, lithium paid and back, rewards collected, fuel, ships received and lost). **With OGLight** the archive lives inside OGLight's own stats window: day bars, Total, Average and ship grid include Orion's rewards and ships received (ships lost and fuel are already in OGLight's Raids and Consumption), an "Orion" line after Raids, and the Orion tiles and anomaly list under the table, for the period chosen in OGLight; OGLight's daily box includes today's Orion figures. Without OGLight: "Orion stats" in the left menu and a daily box under it. Display only; no requests to the game. |
| [`OGSeasonTracker.user.js`](OGSeasonTracker.user.js) | A panel beside the game menu with the running season's achievements: tier ladder, progress per tier, and the prize each tier pays out shown as artwork (avatar, planet skin, title). Pin the ones you are working on. Read-only, and it disables itself on universes without a season. |
| [`OGExpeditionStats.user.js`](OGExpeditionStats.user.js) | A panel beside the game menu that turns your expedition reports into a distribution: each resource find as a percentage of its own cap (metal = cap, crystal = cap/2, deuterium = cap/3), a histogram over the 5-100% range with the rarity bands drawn in, and the most hit slice called out per band — what actually paid inside 5-25%, not just "common". Keeps a per-day history indefinitely (about 230 kB a year) so today can be read against the days before or against last season, and compares universes on the one figure that travels between them — how much of your own cap an expedition brings back, which ignores cap size, slots and active items. Reads only reports you already have open; it makes no server call at all. |

They all read the pages you already have open; where one needs more, it is a single read you
trigger with a click, never a background loop.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Open the `.user.js` file you want and install it. Repeat for each script you want.

## Compliance

Everything here is built against the rules in [AGENTS.md](AGENTS.md) — the OGame Origin team's
constraints for third-party tools. The load-bearing ones:

- **1 click = 1 game action.** No automation, no macros, no queued or scheduled sends. These scripts
  display; the game action stays yours.
- **No auto-refresh and no polling.** Background calls happen on page load or on an explicit click,
  never on a timer; every interval in the code is a local UI timer that never talks to the server.
- **No `cp=` in background calls** — nothing mutates session state behind your back.
- **No automatically registered alarms.** Nothing watches the game and notifies you.
- **No direct probing** attached to our own lists; new targets go through the game's galaxy view.
- **Monetization and legal content untouched** — ads, banners, footer, Merchant, Officers, Shop are
  never hidden, moved, resized or covered.
- **No fees, paywalls or injected ads.** Nothing leaves your machine.

[API-NOTES.md](API-NOTES.md) documents which OGame endpoints are usable and the compliance
constraint attached to each one. Read it before adding anything that touches game data.

## PrOGect

**PrOGect**, the full companion tool this repository started as (planet overview, fleet helpers,
expeditions, statistics, empire view), forked from [OGLight](https://openuserjs.org/users/nullNaN)
5.3.3, lives in its own repository again: [nicolagalassi/PrOGect](https://github.com/nicolagalassi/PrOGect).

## Credits

- **OGLight** by Oz — the base PrOGect was forked from (MIT).
- Reference implementations consulted while porting to v13: OGLight 5.4.2 and OGame-One.

Licensed under the [MIT License](LICENSE); the original OGLight copyright notice is retained as the
licence requires.
