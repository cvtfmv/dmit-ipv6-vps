# DMIT IPv6 VPS: Native IPv6 /64 On Every Plan From $88.88/Year, 20% Recurring Discount On Quarterly+ Billing

A few months ago a friend messaged me in a small panic. He'd just spun up a side project — a tiny Status page and a personal WireGuard relay — and kept running into the same wall: his bargain VPS had a single shared IPv4 behind CGNAT, no real IPv6 to speak of, and the moment he tried to expose a service on a clean port, something upstream would block it. He wasn't doing anything fancy. He just wanted a box with a *real* IP he could point a domain at.

That conversation is basically why I ended up spending a weekend reading about **DMIT IPv6 VPS** options. If you've ever gone down this rabbit hole, you already know the appeal: a VPS that hands you a native IPv6 /64 — 18 quintillion addresses, all yours — is suddenly a very different animal than the same spec sheet without it. You can run real services, test IPv6-only deployments the way the modern internet is actually heading, and stop fighting NAT hairpins.

DMIT is one of those providers that kept coming up in those conversations. They've been around since 2017, run their own network backbone, and — the part that matters for this article — every single plan across their Eyeball, Premium, and Tier 1 series ships with at least one IPv6 /64 attached. No "IPv6 available on request" form, no upsell. It's just there, sitting next to your IPv4 from day one. 👉 [See the current DMIT IPv6 VPS lineup and pricing](https://bit.ly/DMIt)

## Why a dedicated IPv6 /64 actually matters in 2026

Here's the thing most "cheap VPS" comparison posts gloss over. Mobile carriers in much of Asia-Pacific, big chunks of Europe's mobile networks, and an increasing slice of US cellular traffic are IPv6-first now. If your box only speaks IPv4, you're paying a translation tax — sometimes a latency tax, sometimes a "this service just doesn't load" tax. A native IPv6 /64 sidesteps all of it.

A /64 isn't just "an IPv6 address." It's a whole subnet. You can assign different addresses to different containers, run parallel services on different IPs, do proper IPv6-only testing of your app before you ship it, or set up things like a personal mail server with clean reverse DNS over IPv6 — stuff that's actively painful on a single shared IPv4.

DMIT's positioning here is unusually clean: they don't treat IPv6 as a checkbox feature. It's bundled, it's native (not tunneled), and on the Eyeball series in particular it comes with CMIN2 routing that gives Chinese mobile users a noticeably better path than raw Tier 1 transit would.

## DMIT's three network tiers, and where IPv6 fits in each

This is the part that confuses people, so let me lay it out plainly.

- **Premium Network** — Tier 1 transit plus China Telecom CN2 GIA and DMIT's own backbone. Best routing into mainland China, bidirectionally. Highest price. Every plan includes 1 IPv4 + 1 IPv6 /64.
- **Eyeball Network** — Tier 1 transit plus "reasonable effort" China routing via CMIN2 (China Mobile International) and similar eyeball ISPs. Middle ground. Every plan includes 1 IPv4 + 1 IPv6 /64. This is where the value story lives.
- **Tier 1 Network** — clean international routing, no China optimization. Cheapest. Still includes 1 IPv4 + 1 IPv6.

If your actual goal is "I want a real IPv6 VPS, I want it to not cost a fortune, and I'd like Chinese mobile users to actually reach me without 300ms detours," the Eyeball series is the sweet spot. That's what the rest of this article is going to focus on.

## The LAX Eyeball plans, line by line

DMIT's Los Angeles Eyeball lineup runs on AMD EPYC hardware (7003 / 9004 / 9005 series depending on platform tier) with NVMe storage and KVM virtualization. Every plan below includes 1 IPv4 and 1 IPv6 /64, free instant setup, full root access, and basic DDoS protection. The promotional launch pricing on the LAX EB TINY — $88.88/year — has become something of a reference point in low-end-VPS discussions, and for good reason: that works out to about $7.41/month equivalent for a real box with a real /64.

Here's the full plan table. All purchase links go to the official DMIT cart with the affiliate parameter attached, so you don't have to hunt around.

| Plan | vCPU | RAM | SSD | Port | Monthly Transfer | IP | Annual Price | Monthly Price | Buy |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LAX.EB.TINY | 1 | 2GB | 20GB | 2Gbps | 1200GB | 1 IPv4 + 1 IPv6 /64 | $88.88/yr | $28.88/quarter | [Get LAX.EB.TINY](https://www.dmit.io/cart.php?a=add&pid=189&billingcycle=annually&aff=13832) |
| LAX.EB.Pocket | 1 | 2GB | 40GB | 4Gbps | 2000GB | 1 IPv4 + 1 IPv6 /64 | $159.98/yr | $14.90/mo | [Get LAX.EB.Pocket](https://www.dmit.io/cart.php?a=add&pid=190&billingcycle=annually&aff=13832) |
| LAX.EB.STARTER | 2 | 2GB | 40GB | 10Gbps | 4500GB | 1 IPv4 + 1 IPv6 /64 | $322.99/yr | $29.90/mo | [Get LAX.EB.STARTER](https://www.dmit.io/cart.php?a=add&pid=191&billingcycle=annually&aff=13832) |
| LAX.EB.MINI | 2 | 4GB | 80GB | 10Gbps | 8000GB | 1 IPv4 + 1 IPv6 /64 | $629.99/yr | $58.88/mo | [Get LAX.EB.MINI](https://www.dmit.io/cart.php?a=add&pid=192&billingcycle=annually&aff=13832) |
| LAX.EB.MICRO | 4 | 4GB | 80GB | 10Gbps | 10000GB | 1 IPv4 + 1 IPv6 /64 | $799.99/yr | $74.99/mo | [Get LAX.EB.MICRO](https://www.dmit.io/cart.php?a=add&pid=193&billingcycle=annually&aff=13832) |
| LAX.EB.MEDIUM | 4 | 8GB | 160GB | 10Gbps | 20000GB | 2 IPv4 + 1 IPv6 /64 | $1799.99/yr | $168.88/mo | [Get LAX.EB.MEDIUM](https://www.dmit.io/cart.php?a=add&pid=194&billingcycle=annually&aff=13832) |
| LAX.EB.LARGE | 8 | 16GB | 320GB | 10Gbps | 40000GB | 2 IPv4 + 1 IPv6 /64 | $3599.99/yr | $338.88/mo | [Get LAX.EB.LARGE](https://www.dmit.io/cart.php?a=add&pid=195&billingcycle=annually&aff=13832) |
| LAX.EB.GIANT | 8 | 24GB | 640GB | 10Gbps | 80000GB | 3 IPv4 + 1 IPv6 /64 | $6695.99/yr | $619.99/mo | [Get LAX.EB.GIANT](https://www.dmit.io/cart.php?a=add&pid=196&billingcycle=annually&aff=13832) |

A couple of things worth pointing out in that table, because they're easy to miss:

The jump from **TINY to Pocket** doubles your SSD (20GB → 40GB), bumps the port from 2Gbps to 4Gbps, and adds 800GB of monthly transfer — for an extra $70/year. If you're going to actually run anything heavier than a static site or a WireGuard node, that's the upgrade that pays for itself fastest.

The **STARTER tier** is where you hit 10Gbps ports and 2 vCores. At $322.99/year it's not the cheapest, but you're getting a genuinely capable box: enough CPU for a small Docker host or a build server, enough transfer for a mid-traffic site, and that native /64 to do real IPv6 work on.

Above MICRO, you start getting **multiple IPv4 addresses** (MEDIUM and above), which is useful if you're separating services onto clean IPs but doesn't change the IPv6 story — you still get one /64, which is already more address space than you'll ever enumerate.

## The promo code that actually works right now

There's one discount code that has stayed live through DMIT's various sales cycles and applies directly to the Eyeball series we're talking about:

- **`LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF`** — 20% recurring discount on quarterly or annual billing for LAX Eyeball TINY and higher plans. The "recurring" part is the important bit: this isn't a first-year teaser, it sticks on renewals.

Drop that into the promo code field at checkout. On the TINY annual plan it takes $88.88 down to roughly $71/year, locked in for as long as you keep the box. On the STARTER annual it brings $322.99 to around $258. That's a real, durable price drop on a plan that already includes a native IPv6 /64 — which is the whole reason you'd be reading this in the first place.

👉 [Apply the 20% recurring discount on a DMIT IPv6 VPS](https://bit.ly/DMIt)

There are also seasonal codes that surface around Christmas and Black Friday — for example, the 2025 Christmas event offered an additional 10–15% recurring discount plus 5–10% account creditback on LAX Pro & EB annual STARTER-and-higher plans (code `2025-XMAS-LAX-PRO-EB-ANNUALLY-STARTER-AND-HIGHER-15OFF-RECURRING`). These are time-boxed, so the always-on `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` code is the safer one to plan around. Check the promo page for whatever's currently live before you check out.

## What you can actually do with a DMIT IPv6 VPS

This is where I'd usually rather show than tell. Some realistic workloads people run on these boxes:

- **A personal WireGuard / Xray relay with both stacks.** Because you have a native /64, you can bind your tunnel endpoint to a clean IPv6 address and not worry about it sharing a flagged IPv4 with someone else's noisy traffic. CMIN2 routing on the Eyeball tier means China Mobile users specifically get a clean path.
- **A self-hosted status page, Gitea, or static blog.** The TINY plan (1 vCPU, 2GB RAM, 20GB SSD) is plenty for any of these. Slap Cloudflare in front for IPv4 reachability if you need it, and let the origin speak IPv6 natively.
- **An IPv6-only test environment for an app you're shipping.** Spin up your stack, force it onto IPv6, find every place your code still hardcodes an IPv4 assumption. This is genuinely useful and surprisingly hard to do on providers that treat IPv6 as an afterthought.
- **A small Docker host or CI runner.** The STARTER and MINI tiers have enough CPU and transfer for this. The 10Gbps port isn't a marketing number — DMIT's VirtIO port peaks are real, even if real-world throughput depends on the workload.
- **A download mirror or file-sharing backend with moderate China traffic.** Eyeball routing isn't as premium as CN2 GIA, but it's noticeably better than raw Tier 1 for residential Chinese users, and the traffic allowances are generous.

One honest caveat: the LAX AS3 platform (the AMD EPYC 7003 series, DMIT's value-tier hardware) is still being built out, and DMIT themselves flag that you may see reduced disk performance and a lower SLA on it during this period. If you pick a plan on the AN4 (EPYC 9004) or AN5 (EPYC 9005) platforms instead, you're on the mature hardware. The product page lets you select the platform when you check out.

## How DMIT compares on the things that actually matter

I'm not going to pretend DMIT is the cheapest VPS on the planet. It isn't. You can find $2/year IPv6-only boxes on LowEndTalk if you hunt. But the comparison only works if you ignore everything except the sticker price, and that's not a fair fight.

What you're paying for at DMIT, and what shows up in user reviews consistently:

- **Native IPv6 from day one**, not a ticket you have to open.
- **Real BGP routing engineering.** The CN2 GIA backbone (Premium) and CMIN2 peering (Eyeball) aren't relabeled transit — they're purpose-built paths that hold up during evening peak hours in mainland China, when most "China-optimized" providers fall apart.
- **Throttling instead of cutoff.** When you blow through your monthly transfer, DMIT throttles the port rather than shutting you down or hitting you with overage fees. You still have a working box, just slower.
- **Permanent renewal pricing.** Promotional prices are locked in for life. The $88.88/year TINY is $88.88/year on renewal too, not a first-year bait.
- **A real SLA with real compensation.** 99% uptime backed by account credit — half a month's credit for 95–99% uptime, a full month below 95%, two months below 90%. That's not industry standard for VPS providers in this price range.

The trade-off is support speed. Unmanaged service means a 72-hour response window, and the SSH-key-only default login trips up people who've never used key-based auth. Neither is a dealbreaker, but worth knowing before you sign up so you're not surprised.

## A quick note on the IPv6-only question

A specific thing people search for under "DMIT IPv6 VPS" is an IPv6-*only* plan — no IPv4 at all, cheaper still. DMIT's standard Eyeball / Premium / Tier 1 plans all bundle IPv4 + IPv6 together, which is what most people actually want (you keep IPv4 reachability for the parts of the internet that still need it). The genuinely IPv6-only promotional tiers that occasionally surface on DMIT — small, limited-stock specials — are worth watching for if you specifically want to go IPv4-free, but they're not the core product. The Eyeball TINY at $88.88/year, with both stacks, is the more practical answer for almost everyone.

## The version of the answer I'd give my friend

If I were replying to that original message today, here's what I'd say: stop fighting CGNAT. Get the LAX.EB.TINY on annual billing, apply `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` at checkout, and you're out the door for around $71/year with a native IPv6 /64, a real IPv4, CMIN2 routing into China Mobile, and a 2Gbps port. If your project grows past the 20GB SSD or 1200GB monthly transfer, the Pocket at $159.98/year (before the discount) is the natural next step — same vCPU, double the storage, double the port speed.

That's the whole pitch. It's not the cheapest VPS you can buy, and it's not trying to be. It's the cheapest *good* VPS you can buy that takes IPv6 seriously, routes well into Asia-Pacific, and doesn't play games with renewal pricing.

👉 [Start with the LAX Eyeball TINY — $88.88/year, native IPv6 /64 included](https://www.dmit.io/cart.php?a=add&pid=189&billingcycle=annually&aff=13832)

👉 [Or browse the full DMIT IPv6 VPS plan list and pick your tier](https://bit.ly/DMIt)
