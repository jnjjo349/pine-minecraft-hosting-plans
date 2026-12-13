# Pine Hosting Plans: Is $3/GB Real, Which Minecraft Tier Fits Your Player Count, and What Do the Annual Discount and 48-Hour Refund Actually Cover?

Pine Hosting prices Minecraft servers by the gigabyte of RAM: **$3 per GiB per month**, so 1GB is $3, 2GB is $6, 4GB is $15, 8GB is $30, and a 64GB build runs $192. Annual billing takes 30% off, which brings the $15 plan to roughly **$10.50 a month, or $126 for the year**.

Most friend groups should buy the 4GB Performance plan. It covers vanilla with plugins for a small community, includes 25GB of NVMe, and the CPU allocation is high enough that chunk generation doesn't stall the server when someone sprints into new terrain. The rest of this page is about the cases where that advice is wrong, and about the two details (refund timing and CPU add-on pricing) that catch people after they've paid.

> **Quick picks**
> - **One to four friends, vanilla:** Essential 2GB, $6/mo
> - **Five to fifteen players, vanilla or light plugins:** Performance 4GB, $15/mo
> - **ATM8-class modpack:** 8GB is the documented floor, not a comfortable size
> - **ATM9 or anything with 400+ mods:** 12GB custom build, $44.50/mo
>
> 👉 [See the current plan prices and pick your server location](https://pinehosting.com/clientarea/aff.php?aff=1399)

## All four Minecraft plans side by side

Prices below were verified against Pine Hosting's Minecraft page on 2026-11-26. Everything is monthly, USD, with unlimited player slots on every tier.

| Plan | RAM & CPU | Storage | Price | Order |
| --- | --- | --- | --- | --- |
| Custom 1GB | 1GB RAM, entry CPU* | NVMe | **$3.00/mo** ($3.00/GB) | [Order the 1GB server](https://pinehosting.com/clientarea/aff.php?aff=1399) |
| Essential 2GB | 2GB RAM, 150% CPU | 25GB NVMe | **$6.00/mo** ($3.00/GB) | [Order Essential 2GB](https://pinehosting.com/clientarea/aff.php?aff=1399) |
| Performance 4GB | 4GB RAM, 200% CPU | 25GB NVMe | **$15.00/mo** ($3.75/GB) | [Order Performance 4GB](https://pinehosting.com/clientarea/aff.php?aff=1399) |
| Extreme 8GB | 8GB RAM, 300% CPU | 25GB NVMe | **$30.00/mo** ($3.75/GB) | [Order Extreme 8GB](https://pinehosting.com/clientarea/aff.php?aff=1399) |

*The 1GB tier's CPU allocation is listed as shared on Pine Hosting's own plan card, while a HostAdvice test published in July 2026 describes the $3 entry configuration as 1GB with 150% CPU. If the exact allocation matters for your build, ask support before ordering.

Billing cycles discount the same plans: **10% off quarterly, 20% off semi-annual, 30% off annual**. On the 2GB plan that shows up in the order form as $6.00 monthly, $16.20 quarterly, $28.80 semi-annually and $50.40 annually.

## What the $3/GB headline leaves out: CPU is priced separately

Pine Hosting's configurator treats RAM, CPU boost and storage as separate line items. RAM is $3 per GiB per month. The CPU boost is where the per-gigabyte rate on the bigger presets comes from:

- 150% CPU is included
- 200% adds $3/mo
- 300% adds $6/mo
- 400% adds $12/mo
- 500% adds $18/mo

So Performance 4GB is $12 of RAM plus $3 of CPU boost, which is the $15 on the card. Extreme 8GB is $24 plus $6. Nothing is bundled at a discount, and nothing is marked up either. The three plans on the homepage are shortcuts into the same configurator, not cheaper packages.

That matters if you're building something the presets don't cover. The 12GB configuration that HostAdvice tested (12GB RAM, 300% CPU, 50GB NVMe) came to $44.50: $36 of RAM, $6 of CPU, $2.50 of extra storage. If you need more disk, extra NVMe runs from 50GB for $2.50/mo up to 200GB for $12.50/mo.

One thing to check on the pricing page rather than take from any review, including this one: the RAM ceiling. Pine Hosting's plan summary gives a range of 1–16GB while the same page's price line runs to 64GB at $192, and the configurator is the only place that settles it. The linear $3/GiB rate holds either way, so the arithmetic above scales.

👉 [Configure your own RAM and CPU boost tier](https://pinehosting.com/clientarea/aff.php?aff=1399)

## Which plan matches your server

The useful sizing numbers come from a HostAdvice test published in July 2026, which ran live servers on two configurations and watched the resource meters. Their findings, not mine:

**1GB ($3): one player, vanilla, nothing else.** With a single player walking into unexplored terrain to force chunk generation, memory sat at about **882MB of the 1GB** allocation and CPU moved between roughly 31% during movement and chunk generation and 15% at idle. The server handled it. Two to four friends on vanilla is the realistic ceiling here, and any mod at all pushes you past it.

**2GB ($6): two to four friends, vanilla, maybe a lightweight plugin.** The extra gigabyte is breathing room rather than headroom.

**4GB ($15): five to fifteen players, vanilla or with plugins.** This is the tier where the test found a real difference between 150% and 200% CPU, because startup and chunk generation are the moments that spike. At 200% the server absorbs those spikes without players noticing the pause.

**8GB ($30): the entry point to modded.** All the Mods 8 documents 8GB as its minimum, so Extreme gets you to the floor of that pack rather than above it. Plan on 10GB ($36/mo) if you want people actually online in an ATM8 world.

**12GB ($44.50): heavy modpacks with margin.** HostAdvice ran All the Mods 9 (over 400 mods, 36 dimensions) on this build for more than two and a half hours: **20.0 TPS sustained across all 36 dimensions**, memory settling from around 12.5GiB at load down to **10.55GiB**, idle CPU around 4.6%, boot time about seven minutes. CPU peaked above 370% during mod loading without the server throttling.

That last figure is worth sitting with. A 300% allocation is not a hard ceiling during mod loading, which means a heavy pack won't get killed at boot, but it also means the percentage on the plan card describes an allocation on shared hardware rather than dedicated cores. Pine Hosting's own listing names shared CPU as a limitation, and it's the honest way to read those numbers.

Storage is rarely the constraint. 25GB covers a vanilla world with plugins and a rotating backup set. Add disk if you're running several worlds, keeping a long archive of backups, or installing a pack that expands a lot on first boot.

## What a year actually costs

Annual billing is the single biggest lever on price, and the discount is real rather than a first-invoice teaser. No promo codes were published as of the October 2026 check, and the cart totals on the order form match the plan cards, so the only discount stack available is the billing cycle one.

Running the numbers on the two plans most people will pick:

| Plan | Monthly | Quarterly (10% off) | Semi-annual (20% off) | Annual (30% off) |
| --- | --- | --- | --- | --- |
| Essential 2GB | $72/yr | $64.80/yr | $57.60/yr | **$50.40/yr** |
| Performance 4GB | $180/yr | $162/yr | $144/yr | **$126/yr** |

The 4GB plan at $126 a year works out to about $10.50 a month, which is cheaper than the 8GB plan's monthly price and less than a single game copy for a whole year of server time. For a stable group that plays most weeks, annual is the obvious choice.

For a new modpack you've never run, it isn't. Buy monthly first, confirm the pack boots and holds TPS with your actual mod list, then switch cycles. Upgrades and downgrades are handled from the client area, so you're not locked into a size you guessed wrong.

## The 48-hour refund, and why "buy annual, then refund" doesn't work

Pine Hosting offers a **48-hour money-back guarantee on first orders for newly registered clients**. Four conditions decide whether you qualify:

1. **The clock starts when the server is created, not when you pay.** If provisioning takes time, your window is shorter than 48 hours from the receipt.
2. **It's first orders only.** A second server or a re-order after cancelling doesn't get the guarantee.
3. **You have to open a support ticket and state a reason.** It isn't an automated cancel button.
4. **Non-monthly billing cycles and cryptocurrency payments are excluded.**

That fourth point is the one that changes behaviour. If you pay annually to capture the 30% discount, you've opted out of the refund window on the same invoice. Test on a monthly plan, then commit to a year once you know the server runs your world. There is **no free trial**, so the 48-hour window is the only risk-free period available.

👉 [Start on a monthly plan and test your modpack before committing](https://pinehosting.com/clientarea/aff.php?aff=1399)

## Limits to weigh before you pay

**No Asian location.** The base locations are Dallas, Texas (Evocative DAL4) and Europe (Finland and Germany). If your players are in Singapore, Tokyo or Sydney, latency will be worse than a host with regional nodes. The order form's location menu has carried additional regions at various points, some with a surcharge, so check what's offered and what the cart total says at checkout rather than assuming.

**Shared CPU.** The 150% to 500% figures are allocations, not cores. Fine for Minecraft, which leans on single-thread speed, but it means a noisy neighbour can affect your peak performance.

**A short track record.** Pine Hosting is a smaller brand with less community recognition than the long-established hosts, and it isn't yet on GeyserMC's official host list. Its Trustpilot score sits at **4.9/5 across roughly 1,000 reviews** (November 2026), which is strong but worth reading rather than trusting as a single number.

**Crossplay works, with a caveat.** Each server comes with three ports, and Pine Hosting's own guide walks you through using a spare one for Geyser's Bedrock port. The setup is documented by the host rather than certified by the Geyser project.

## The same plan names cost different money on S&box

Pine Hosting also sells S&box servers, and the plan names are identical while the specs aren't. S&box Essential is **4GB at $12/mo**, Performance is **6GB at $21/mo**, and Extreme is **8GB at $30/mo**. Minecraft Essential is 2GB for $6. If you're comparing prices across the two product lines, check which game the page is quoting before you conclude anything about value.

S&box's documented minimum is 4GB of RAM with a 2GHz+ CPU and NVMe storage, so the S&box Essential tier is a genuine entry point rather than a stripped one.

## When a game server isn't enough: dedicated from $100/mo

If you're running several servers, a network, or a community that has outgrown shared allocations, Pine Hosting's bare metal starts at **$100/mo**. All machines are unmanaged, with 24/7 KVM access and OS reinstalls from the panel. Texas servers include Cosmic Guard DDoS protection and sit in the Evocative DAL4 datacenter; European machines are in Finland or Germany.

Examples at the low end: a Ryzen 5 5600 (6C/12T, 64GB DDR4, 2x1TB NVMe) in Texas for $100/mo, a Ryzen 7 7700 (8C/16T, 96GB DDR5, 2x1TB Gen4) for $140/mo, or an Intel i7 7700 (4C/8T, 64GB DDR4, 2x512GB SSD) in Finland/Germany for $100/mo. At $100 that's more than six times the 4GB plan, so it only makes sense once you're consolidating multiple game servers onto one box.

## How to choose

- **One to four friends, vanilla, no mods:** Essential 2GB at $6/mo. The 1GB tier works for a solo world but leaves no margin for a second player exploring at the same time.
- **Five to fifteen players with plugins:** Performance 4GB at $15/mo, billed annually at $126 if the group is stable.
- **A modpack you haven't run yet:** start monthly at whatever size the pack documents, verify TPS with your players online, then move to annual.
- **ATM8-class packs with people online:** 10GB ($36/mo) rather than the 8GB preset.
- **ATM9 or 400+ mods:** the 12GB build at $44.50/mo is the configuration that was actually tested at 20 TPS.

Two things to confirm on the order form before you pay: the **server location** (and whether the region you want adds a surcharge), and the **billing cycle**, because choosing anything other than monthly removes your eligibility for the 48-hour refund.

👉 [Check Pine Hosting's current plans, locations and billing options](https://pinehosting.com/clientarea/aff.php?aff=1399)
