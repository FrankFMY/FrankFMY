# Artem Prianishnikov

![I build software. I grow teams.](assets/product-engineering.jpg)

I'm CTO at [Totsoft](https://totsoft.net/) and the founder of [Frank Systems](https://frankfmy.com), where I built a distributed team of 15 across several countries. I work with customers to decide what to build, design the architecture and lead the team through launch and beyond.

**[Try AURA](https://aura.frankfmy.com)** · [Explore a 3D configurator (RU)](https://frankfmy.github.io/frank-object-01/) · [Arcana SDK](https://github.com/FrankFMY/Arcana/tree/main/sdk) · [Get in touch](https://t.me/FrankFMY)

## What can the user trust?

- **A delivery receipt.** A server can accept a message while the recipient is offline. In [AURA](https://github.com/FrankFMY/AURA), I made that distinction explicit. If the connection drops, the app retries the same encrypted message rather than creating another copy.
- **A profit figure.** Say a broker’s export shows a sale of ten units, but purchase records for only eight. My [Python library](https://github.com/FrankFMY/fifo-cost-basis) calculates the result for those eight and flags the missing history. A subtotal shouldn't pass for the final answer.
- **An approval rule.** Changing “more than” to “at least” can send a request to the wrong person. I led the rebuild of [Bize Studio](https://totsoft.net/#bize) so authors can check the effect on existing documents before a new rule goes live.

## Open source

I fixed [an infinite update loop in Svelte](https://github.com/sveltejs/svelte/pull/17645), added [precompression for text files in SvelteKit](https://github.com/sveltejs/kit/pull/15259) and corrected false positives for [async generators in Biome](https://github.com/biomejs/biome/pull/8978) and [formatter directives in Oxc](https://github.com/oxc-project/oxc/pull/19008).

- [Viewbraid](https://github.com/FrankFMY/viewbraid) detects missing updates in live views. Its Rust core runs natively and in the browser via WebAssembly.
- [Arcana](https://github.com/FrankFMY/Arcana) streams PostgreSQL query updates from a Go backend to React, Vue and Svelte via a TypeScript SDK.
- [Order Risk Engine](https://github.com/FrankFMY/order-risk-engine) checks proposed orders against portfolio limits using decimal arithmetic in Python.
- [Typed Document Runtime](https://github.com/FrankFMY/typed-document-runtime) validates, runs and replays programs defined in a single document.

<details>
<summary>More libraries, interactive work and engineering tools</summary>

- **Runtime and data:** [schema-evolution-planner](https://github.com/FrankFMY/schema-evolution-planner), [typed-unit-system](https://github.com/FrankFMY/typed-unit-system), [canonical-json-fingerprint](https://github.com/FrankFMY/canonical-json-fingerprint).
- **Allocation and scheduling:** [Centbraid](https://github.com/FrankFMY/centbraid) splits a total without losing a cent. [Slotquilt](https://github.com/FrankFMY/slotquilt) finds the times a crew and equipment are both available.
- **Software delivery:** [exact-source-audit](https://github.com/FrankFMY/exact-source-audit), [service-slo-watchdog](https://github.com/FrankFMY/service-slo-watchdog), [git-activity-analysis-core](https://github.com/FrankFMY/git-activity-analysis-core).
- **Application development:** [connector-contracts](https://github.com/FrankFMY/connector-contracts), [async-control](https://github.com/FrankFMY/async-control), [totp-recovery-kit](https://github.com/FrankFMY/totp-recovery-kit), [fmy-stack](https://github.com/FrankFMY/fmy-stack).
- **Graphics and interaction:** [state-motion](https://github.com/FrankFMY/state-motion), [canvas-geometry](https://github.com/FrankFMY/canvas-geometry), [deterministic-sphere-network](https://github.com/FrankFMY/deterministic-sphere-network), [svg-sprite-toolkit](https://github.com/FrankFMY/svg-sprite-toolkit).
- **Field data and documents:** [Modbus edge agent](https://github.com/FrankFMY/modbus-edge-agent), [ru-procurement-toolkit](https://github.com/FrankFMY/ru-procurement-toolkit).
- **Interaction design:** [FRANK / OBJECT 01](https://github.com/FrankFMY/frank-object-01), a 3D speaker configurator with interchangeable finishes and an exploded view. [Freight calculator](https://vostok-logistic.vercel.app/#calculator) for [Vostok Logistic](https://github.com/FrankFMY/Vostok-Logistic).

</details>

## Building and running products

**TenderHQ.** Our notification queue kept growing. Before adding workers, I checked who was waiting for those messages. Some jobs had no recipients. I fixed how we created subscriptions and filtered out empty jobs before calling the language model. The backlog fell by **90.6%**.

**TenderCheck AI.** Some suppliers just need to decide whether to bid on one contract. I built a way to check a tender without adopting a new CRM. [See the clause that rules out a bid (RU)](https://tendercheck-ai.ru/#demo-report).

**Totsoft ID.** Customers wanted to try Bize and EnergyGuard for themselves. I built a single sign-in for both products. Each visitor gets an isolated two-hour sandbox with sample data, so they can change settings without affecting anyone else's work.

**EnergyGuard.** Running procurement for three manufacturers taught me that a part can leave the warehouse without ever reaching a machine. In [EnergyGuard](https://totsoft.net/#energyguard) I separated reservations, pickups and actual use. The repair bill counts only what the crew used.

![Two parts issued, one returned. Only the part used counts toward the repair.](assets/repair.png)

## How I work

I use Python and FastAPI for AI services, and Python for market analysis and server automation. I've paired SvelteKit with Rust on new projects and Next.js with Go on larger systems. I choose a database based on how we read and write the data, how we recover it and what the team can maintain.

I measure my work as a manager by the decisions people can make without me. I hire and mentor engineers, agree on what each person owns and revisit their role and pay as that responsibility grows.

I'm interested in leading an engineering team or taking on a senior engineering role with a say in product decisions. I also take on selected projects through Frank Systems. Tell me what you want to launch or what's getting hard to change.

[Telegram](https://t.me/FrankFMY) · [LinkedIn](https://www.linkedin.com/in/frankfmy/) · [Email](mailto:Pryanishnikovartem@gmail.com) · [Proton](mailto:frankfmy@proton.me) · [npm](https://www.npmjs.com/~frankfmy) · [X](https://x.com/FrankFMY) · [GitHub](https://github.com/FrankFMY)

Profile content: [MIT](LICENSE).
