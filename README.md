# DediOne Los Angeles VPS: Which Plans Are Actually in Stock, What CN2, CMIN2 and CUII Change, and Is the $12.99 Annual Special Worth Waiting For? (Full Price Table)

DediOne's cheapest Los Angeles VPS is **$12.99/year**, and at the time of writing both versions of it, the international one and the China Direct one, show **0 Available** on the order page. The cheapest plan you can actually order today is the **$25.99/year 2 vCore, 2GB, 40GB China Direct** special with 21 units on the counter. The one with the deepest stock is the **$39.99/year CMIN2 + CUII** box at 209 units.

That gap between the advertised entry price and what is orderable is the most practical thing to know about this catalog, because DediOne sells four different networks out of the same Los Angeles building at prices that look interchangeable and are not. What follows: every plan on the two official Los Angeles pages, what each route is and which test IP to ping, what "unlimited transfer" is worth on a 5Mbps port, the current stock counters, the third-party benchmark numbers and how far they can be trusted, and a one-line rule per buyer type.

> **Quick pick:** For China-bound traffic on a budget, the $25.99/year 2C·2G·40G China Direct special is the value pick: 200Mbps unmetered, 1 IPv4 + 2 IPv6, instant provisioning. If your users are nowhere near China, the $3.99/month 2C·1G·20G international plan gives you a 1Gbps port and month-to-month billing instead of a year-long commitment.
>
> 👉 [Check current DediOne Los Angeles VPS stock and pricing](https://dedione.com/aff.php?aff=786)

## Every DediOne Los Angeles plan, side by side

Stock counters below are as displayed on 18 December 2026. They move, sometimes within a day.

**Los Angeles annual specials**

| Plan | Specs (vCPU · RAM · SSD) | Transfer / Port | Route | Price / Stock | Order |
| --- | --- | --- | --- | --- | --- |
| CMIN2 Special | 1 · 1GB · 10GB | Unlimited / 5Mbps | CMIN2 + CUII | $19.99/yr · 0 available | [Order](https://dedione.com/aff.php?aff=786) |
| CMIN2 Special | 1 · 2GB · 10GB | Unlimited / 10Mbps | CMIN2 + CUII | $39.99/yr · 209 available | [Order](https://dedione.com/aff.php?aff=786) |
| INTL Special | 1 · 1GB · 20GB | 1TB / 1Gbps | International BGP | $12.99/yr · 0 available | [Order](https://dedione.com/aff.php?aff=786) |
| CN Special | 1 · 1GB · 20GB | Unmetered / 100Mbps | China Direct | $12.99/yr · 0 available | [Order](https://dedione.com/aff.php?aff=786) |
| CN Special | 2 · 2GB · 40GB | Unmetered / 200Mbps | China Direct | $25.99/yr · 21 available | [Order](https://dedione.com/aff.php?aff=786) |

**Los Angeles monthly plans (international BGP, test IP 77.73.14.1)**

| Plan | Specs (vCPU · RAM · SSD) | Transfer / Port | Price | Order |
| --- | --- | --- | --- | --- |
| LAX.VPS.INTL.2C1G20G | 2 · 1GB · 20GB | 1TB / 1Gbps | $3.99/mo | [Order](https://dedione.com/aff.php?aff=786) |
| LAX.VPS.INTL.2C2G40G | 2 · 2GB · 40GB | 2TB / 1Gbps | $7.99/mo | [Order](https://dedione.com/aff.php?aff=786) |
| LAX.VPS.INTL.2C4G80G | 2 · 4GB · 80GB | 3TB / 1Gbps | $15.99/mo | [Order](https://dedione.com/aff.php?aff=786) |
| LAX.VPS.INTL.4C8G160G | 4 · 8GB · 160GB | 4TB / 1Gbps | $29.99/mo | [Order](https://dedione.com/aff.php?aff=786) |
| LAX.VPS.INTL.UM.2C4G40G | 2 · 4GB · 40GB | Unmetered / 200Mbps | $39.00/mo | [Order](https://dedione.com/aff.php?aff=786) |
| LAX.VPS.INTL.UM.4C8G80G | 4 · 8GB · 80GB | Unmetered / 500Mbps | $79.00/mo | [Order](https://dedione.com/aff.php?aff=786) |

Every plan above ships with 1 IPv4 + 2 IPv6, KVM virtualisation and SSD storage, and every special is marked Instant Delivery / Automatic Provisioning.

The same special-plans page also carries four Missouri (Kansas City) packages, which are not Los Angeles. They are cheaper per gigabyte of storage because the storage is NVMe, but the network location is different and the latency to Asia is worse.

| Kansas City plan | Specs | Transfer / Port | Test IP | Price | Stock | Order |
| --- | --- | --- | --- | --- | --- | --- |
| KC CN Special | 1 · 1GB · 30GB NVMe | Unmetered / 100Mbps | 144.225.6.1 | $12.99/yr | 0 available | [Order](https://dedione.com/aff.php?aff=786) |
| KC CN Special | 2 · 2GB · 50GB NVMe | Unmetered / 200Mbps | 144.225.6.1 | $25.99/yr | 28 available | [Order](https://dedione.com/aff.php?aff=786) |
| KC Special | 1 · 2GB · 40GB NVMe | 4TB / 1Gbps | 185.34.144.8 | $20.99/yr | not shown | [Order](https://dedione.com/aff.php?aff=786) |
| KC Special | 2 · 4GB · 80GB NVMe | 8TB / 1Gbps | 185.34.144.8 | $40.99/yr | not shown | [Order](https://dedione.com/aff.php?aff=786) |

If Los Angeles stock is the blocker and you mainly need China-optimised bandwidth rather than a California IP, the Kansas City 2C·2G·50GB at $25.99/year had 28 units when the Los Angeles equivalent had 21.

## What the routes actually change

All four Los Angeles networks sit in the same facility and run the same KVM stack. The difference is the path back to China and the port speed bolted onto it.

**International BGP (test IP 77.73.14.1).** No China-specific peering, no premium transit. Ports are 1Gbps with 1TB to 4TB monthly allowances on the standard monthly plans, and unmetered at 200Mbps or 500Mbps on the two $39 and $79 monthly boxes. The upstream is AS7488, which is DediOne itself. This is the line with the most generous bandwidth per dollar and the least interesting latency to Shanghai.

**China Direct Optimized (test IP 195.242.178.1).** Peering across AS4134 (China Telecom 163), AS4837 (China Unicom 169) and AS58453 (China Mobile International). The two specials on this route are unmetered but hard-capped at 100Mbps and 200Mbps. A $12.99/year unmetered 100Mbps port is the single most aggressive number in the whole catalog, which is exactly why it has no stock.

**CMIN2 + CUII (test IP 188.255.157.8).** CMIN2 is AS58807, China Mobile's premium international path; CUII covers AS10099 and AS9929 on the China Unicom side. This is the best of the affordable tiers for China Mobile and China Unicom visitors, and it is also where DediOne has put the two smallest ports in the lineup: 5Mbps and 10Mbps.

**CN2 GIA (test IP 77.73.8.1).** The premium China Telecom return path, a separate and more expensive product line. The entry annual plan is $59/year for 1 vCore, 1GB RAM, 10GB disk and 500GB at 200Mbps; the 2C·2G·20G with 1TB runs $118/year. These do not appear on the two catalog pages tabled above and stock on the larger configurations is thin.

Which one to buy comes down to where your users are, not which plan looks cheapest:

- Visitors mostly on China Mobile: CMIN2, and accept the small port or move up to the monthly CN plans.
- China Telecom-heavy audience: CN2 GIA, at roughly 2.3× the China Direct annual price.
- Mixed or unknown China audience: China Direct, since it peers with all three carriers.
- Users outside China: international BGP. Paying for CMIN2 to serve Frankfurt is money burned.

## What "unlimited transfer" is worth on a 5Mbps port

The $19.99 and $39.99 specials advertise unlimited monthly transfer on 5Mbps and 10Mbps ports. Do the arithmetic and the port becomes the real limit: 5Mbps sustained for 30 days is about **1.6TB**, and 10Mbps is about **3.2TB**. Those are my calculations from the published port speeds, not allowances DediOne states anywhere.

Put the same maths on the rest of the lineup and the tradeoffs get clearer. The $12.99 international annual gives you 1TB on a 1Gbps port, so a backup that takes 20 minutes there takes most of a day on a 10Mbps CMIN2 box. The China Direct $12.99 plan offers 100Mbps unmetered, roughly 32TB if you saturate it around the clock.

Practical consequences:

- A single 1080p stream eats most of a 5Mbps port. Two people sharing it will notice.
- At 5Mbps, a website with images serves a handful of concurrent visitors before the port, not the CPU, becomes the bottleneck.
- SSH, a control panel, a small API, monitoring, a VPN endpoint, or one person's remote desktop all run comfortably inside 5Mbps.
- The 200Mbps unmetered China Direct special is the only annual plan here where bandwidth stops being the constraint.

## Stock is the real story in this catalog

Three of the five Los Angeles specials were at zero on 18 December 2026: both $12.99 annuals and the $19.99 CMIN2 box. That leaves two orderable annual options, and they are not close in availability: the $39.99 CMIN2 plan had 209 units and the $25.99 China Direct plan had 21.

A third-party catalog that tracks the same SKUs showed the monthly international plans as partially stocked on the same day, so the $3.99 to $79 monthly line is not the bottleneck. The annual loss-leaders are.

That catalog also explains a confusing number you will see if you shop around: an "from $2.16/mo" headline for DediOne Los Angeles. There is no $2.16 monthly plan. It is $25.99 divided by twelve, which is $2.17, attached to an annual-only SKU. The cheapest plan you can actually pay monthly for is $3.99.

👉 [See which Los Angeles specials still have stock](https://dedione.com/aff.php?aff=786)

## Reading the third-party benchmark numbers

The only published performance test I could find on this provider is a 22 May 2026 review of the **international BGP** line, not the China-optimised routes. Its numbers:

| Test | Result |
| --- | --- |
| UnixBench, single core | 7,228 |
| FIO 4K random read/write | ~17.97MB/s, ~4.4K IOPS |
| Sequential I/O | ~397.3MB/s |
| CPU | Unknown model, 2.7GHz |
| Virtualisation / congestion control | KVM, BBR enabled |
| Upstream | AS7488 (DediOne) |

The reviewer's own verdict was that overall performance "appears to be either relatively weak or limited," and flagged the FIO 4K figure as a sign of weak performance or throttling.

How much weight to put on each number:

- **Sequential 397MB/s** says the storage array itself is not slow. Serving files, static sites and package installs will feel fine.
- **4K random at 4.4K IOPS** is the number that matters if you plan to run MySQL, Redis or anything with a busy write path. That figure is low, and it is the one to take seriously.
- **UnixBench 7,228 single-core** puts it in low-mid territory for a shared vCore. Adequate for a panel, a small app, a tunnel; not for compiling or video transcoding.
- **The unlock results** from the same review: native US IP clearing TikTok, ChatGPT, Gemini, Claude, Netflix, Disney+, Reddit and Steam currency detection. That is one test box on one route in May 2026. Streaming and AI-service detection changes monthly, so treat it as a starting point rather than a guarantee.

## Who should skip these plans

Being honest about the exit is more useful than another paragraph of praise.

**Skip the annual specials entirely if you only need a US IP.** The whole point of the $19.99 and $25.99 boxes is the China return path. If you are running a US-only service, a proxy endpoint, or a small app for non-China users, the $3.99/month 2C·1G·20G on a 1Gbps port is cheaper per month, faster on paper, and you are not locked in for a year.

**Skip anything with a 5Mbps or 10Mbps port if you move bulk data.** Backups, mirrors, downloads, media transcodes and anything with a large image payload will spend their life waiting on the port. Pay $25.99/year for 200Mbps unmetered, or $39/month for 200Mbps unmetered on the monthly side.

**Skip the $12.99 international annual if you assume it matches the monthly.** It has one vCore, while the $3.99/month plan at the same 1GB and 20GB has two. The annual saves you money over roughly 3.3 months of monthly billing (annual $12.99 against monthly $47.88 for a year), but the core count is not the same.

**Skip the 4C·8G·160G at $29.99/month if you want unmetered.** It carries a 4TB cap. The $39.00/month box has half the cores and half the disk but unmetered transfer at 200Mbps. Pick based on whether your limit is compute or bytes.

## FAQ

**Does it come with IPv6?**
Every Los Angeles plan is listed as 1 IPv4 + 2 IPv6 on DediOne's own product pages. The May 2026 third-party review of the international line reported no IPv6 support on its test box. Both can be true if IPv6 was added after the test or provisioned on request. If IPv6 is part of your plan, confirm with support before paying for a year.

**Will it unlock ChatGPT, Netflix and regional streaming?**
One review of the international BGP line reported a native US IP clearing TikTok, ChatGPT, Gemini, Claude, Netflix, Disney+, Reddit and Steam currency checks. That was a single box in May 2026. No current data exists for the CMIN2 or China Direct routes.

**What does renewal cost?**
DediOne does not publish renewal pricing on the plan pages. The $12.99 and $25.99 figures are the prices shown for the annual term today. Ask support what the second year costs before you commit, since annual specials are commonly first-term pricing.

**Is there a refund or a trial?**
Nothing about refunds or trials appears on the plan or product pages reviewed. Ask before ordering, and pay with a method that gives you recourse if the answer is no.

**How fast is setup?**
All special plans are marked Instant Delivery and Automatic Provisioning, which is the standard automated provisioning promise. Nothing in the published material gives an exact minute figure.

**Which payment methods work?**
The plan pages do not list them. A June 2026 write-up reports Alipay, PayPal and USDT. Confirm at checkout before you fill a cart.

## The decision rule

Work down this list and stop at the first line that fits:

1. You need China-optimised bandwidth and the $25.99/year 2C·2G·40G China Direct plan is in stock → take it. It is the best bandwidth-per-dollar in the Los Angeles lineup by a wide margin.
2. That one is out of stock, or you need more RAM per dollar → the $39.99/year CMIN2 + CUII plan, which had 209 units and double the RAM of the $19.99 box.
3. You want the $12.99 annual and it is out of stock → do not wait on a restock you cannot date. Either take the $25.99 plan or drop to monthly billing at $3.99.
4. Your traffic never touches China → $3.99/month international, month to month, 1Gbps port.
5. You need real compute or real bandwidth → $29.99/month for 4 vCores and 8GB, or $39.00/month for unmetered at 200Mbps.
6. Your users are China Telecom-first and latency is the product → CN2 GIA at $59/year and up.

Two things to check on the order page before you pay: the live stock counter on the specific SKU, and IPv6 availability if you need it. Everything else on this list is a preference; those two are the ones that turn into a support ticket.

👉 [Open the DediOne Los Angeles VPS catalog and check the current counters](https://dedione.com/aff.php?aff=786)
