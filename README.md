# Artem Prianishnikov

**Product Engineering Lead · Industrial IoT & procurement software**

I'm CTO at [Totsoft](https://totsoft.net/) and founder of [Frank Systems](https://frankfmy.com), where I built a distributed team of 15 across several countries. I hire and coach engineers, make architecture decisions and take responsibility for what ships.

Running procurement for three manufacturers taught me that a spare part can leave the warehouse and never reach the machine. That's why I designed [EnergyGuard](https://totsoft.net/#energyguard) to track what a crew reserved, what it picked up and what it actually used. Only the parts used count toward the cost of a repair.

[Modbus edge agent](https://github.com/FrankFMY/modbus-edge-agent) · [Arcana SDK](https://github.com/FrankFMY/Arcana/tree/main/sdk) · [Try AURA](https://aura.frankfmy.com) · **[Let's talk](https://t.me/FrankFMY)**

![Two parts issued, one returned. Only the part used counts toward the repair.](assets/repair.png)

## Product decisions

**Bize Studio.** I led the rebuild so a process owner can see which existing documents a new approval rule would affect before publishing it. [Try the approval example (RU)](https://totsoft.net/#bize): add one kopeck and watch who gets the final say.

**Totsoft ID.** Customers wanted to try both products. I built a single sign-in that gives each visitor an isolated two-hour sandbox with sample data, so a change to an approval rule never touches another visitor’s work.

**TenderHQ.** Our notification queue kept growing. I checked who was waiting for those messages and found jobs with no recipients. I fixed how we created subscriptions and filtered out empty jobs before calling the language model. The backlog fell by **90.6%**.

**TenderCheck AI.** Some suppliers just need to decide whether to bid on one contract. I built a way to check a tender without adopting a new CRM. [See the clause that rules out a bid (RU)](https://tendercheck-ai.ru/#demo-report).

## Public code

- [Arcana](https://github.com/FrankFMY/Arcana) sends PostgreSQL updates to React, Vue and Svelte applications through a Go backend and a TypeScript SDK.
- [AURA](https://github.com/FrankFMY/AURA) saves encrypted messages before sending them. A relay accepting a message and a person receiving it are two different things.
- [Viewbraid](https://github.com/FrankFMY/viewbraid) keeps live views in sync across Rust and WebAssembly. A missing predecessor triggers a request for a fresh snapshot.
- [typed-document-runtime](https://github.com/FrankFMY/typed-document-runtime) validates, runs and replays programs using the same document.
- [ru-procurement-toolkit](https://github.com/FrankFMY/ru-procurement-toolkit) handles tender IDs, document classification and money. Dropping a decimal point can turn kopecks into rubles.

## I fix the tools I use

I fixed [an infinite update loop in Svelte](https://github.com/sveltejs/svelte/pull/17645), added [text file precompression to SvelteKit](https://github.com/sveltejs/kit/pull/15259) and corrected false positives in [Biome](https://github.com/biomejs/biome/pull/8978) and [Oxc](https://github.com/oxc-project/oxc/pull/19008).

<details>
<summary>More libraries and engineering tools</summary>

- **Runtime and data:** [schema-evolution-planner](https://github.com/FrankFMY/schema-evolution-planner), [typed-unit-system](https://github.com/FrankFMY/typed-unit-system), [canonical-json-fingerprint](https://github.com/FrankFMY/canonical-json-fingerprint).
- **Allocation and scheduling:** [Centbraid](https://github.com/FrankFMY/centbraid) splits a total without losing a cent. [Slotquilt](https://github.com/FrankFMY/slotquilt) finds the times a crew and equipment are both available.
- **Software delivery:** [exact-source-audit](https://github.com/FrankFMY/exact-source-audit), [service-slo-watchdog](https://github.com/FrankFMY/service-slo-watchdog), [git-activity-analysis-core](https://github.com/FrankFMY/git-activity-analysis-core).
- **Application development:** [connector-contracts](https://github.com/FrankFMY/connector-contracts), [async-control](https://github.com/FrankFMY/async-control), [totp-recovery-kit](https://github.com/FrankFMY/totp-recovery-kit), [fmy-stack](https://github.com/FrankFMY/fmy-stack).
- **Graphics and interaction:** [state-motion](https://github.com/FrankFMY/state-motion), [canvas-geometry](https://github.com/FrankFMY/canvas-geometry), [deterministic-sphere-network](https://github.com/FrankFMY/deterministic-sphere-network), [svg-sprite-toolkit](https://github.com/FrankFMY/svg-sprite-toolkit).
- **Financial calculations:** [order-risk-engine](https://github.com/FrankFMY/order-risk-engine), [fifo-cost-basis](https://github.com/FrankFMY/fifo-cost-basis).

</details>

## Working together

I measure my work as a manager by the decisions people can make without me. I make scope, trade-offs and acceptance criteria explicit, then check what happens when the system goes live.

I'm open to Engineering Manager and Head of Engineering roles, and to selected projects through Frank Systems. Tell me what needs to work and where it gets difficult.

[Telegram](https://t.me/FrankFMY) · [LinkedIn](https://www.linkedin.com/in/frankfmy/) · [Email](mailto:frankfmy@proton.me) · [Gmail](mailto:Pryanishnikovartem@gmail.com) · [npm](https://www.npmjs.com/~frankfmy) · [X](https://x.com/FrankFMY) · [GitHub](https://github.com/FrankFMY)

Profile content: [MIT](LICENSE).
