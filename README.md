# Native IP VPS: How to Verify a Native IP in Four Steps, How Many IPs You Need, and What SixtyNet's Residential Plans Cost (Full Plan Table)

Across the sellers I priced for this piece, a single-IP native VPS runs roughly **$8 to $31 a month**, and price tracks IP count far more than RAM. SixtyNet sits at the low end of that range with US residential IPs on Los Angeles servers: **$200/yr for LAX-STARTER** and **$260/yr for Residential-STARTER**, both quoted annually on its VPS page. There is one restriction to read before anything else: ports 80 and 443 stay closed on every residential plan.

What follows is how to test whether an IP is genuinely native, where SixtyNet's lineup lands against four other sellers' verified prices, how many IPs each kind of job actually needs, and what your options are when a platform flags the address you were given.

> **Quick pick:** one account, one bot, one streaming desktop or one scraper that needs a US-looking address → **Residential-STARTER**, $260/yr for 2 vCPU, 2 GB RAM, 40 GB NVMe and 5 TB of traffic. If you need to serve a website on 80/443, price the LAX line instead. 👉 [Check SixtyNet's current VPS pricing](https://sixtynet.net/aff.php?aff=39)

## SixtyNet's full VPS lineup and prices

All prices below are the annual figures shown on SixtyNet's VPS hosting page, with the crossed-out list price where the page shows a discount.

| Plan | IP line | vCPU / RAM / NVMe | Traffic & port | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Residential-STARTER | Residential, 80/443 closed | 2 / 2 GB / 40 GB | 5 TB, 2 Gbps | $260.00/yr (list $300.00, save 13%) | [Order Residential-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-STARTER | LAX, DDoS protected | 2 / 2 GB / 40 GB | 5 TB, 2 Gbps | $200.00/yr (list $240.00, save 17%) | [Order LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | LAX, DDoS protected | 8 / 8 GB / 160 GB | 20 TB, 10 Gbps | $800.00/yr (list $960.00) | [Order LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | LAX, DDoS protected | 8 / 16 GB / 320 GB | 40 TB, 10 Gbps | $1,600.00/yr (list $1,920.00) | [Order LAX-LARGE](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | BGP / AS9929 | Compute not published on the plan card | 100M base, 3x burst, 95th-percentile billing | $2,500.00/yr (list $3,000.00) | [Order the China Unicom Premium plan](https://sixtynet.net/aff.php?aff=39) |

Seven more configurations appear on the same page at tier prices shown on each plan card, so I have listed their specs rather than guess at figures:

| Configuration | vCPU / RAM / NVMe | Traffic & port | Order |
| --- | --- | --- | --- |
| Residential 4-core | 4 / 4 GB / 80 GB | 10 TB, 4 Gbps, 80/443 closed | [See tier price](https://sixtynet.net/aff.php?aff=39) |
| Residential 8-core | 8 / 8 GB / 160 GB | 20 TB, 10 Gbps, 80/443 closed | [See tier price](https://sixtynet.net/aff.php?aff=39) |
| Residential 16-core | 16 / 16 GB / 320 GB | 40 TB, 10 Gbps, 80/443 closed | [See tier price](https://sixtynet.net/aff.php?aff=39) |
| Residential AS9929, 2-core | 2 / 2 GB / 40 GB | 5 TB, China-optimised route | [See tier price](https://sixtynet.net/aff.php?aff=39) |
| Residential AS9929, 4-core | 4 / 4 GB / 80 GB | 10 TB, China-optimised route | [See tier price](https://sixtynet.net/aff.php?aff=39) |
| RAID10 4-core | 4 / 4 GB / 300 GB + 200 GB bonus | 10 TB, 10 Gbps, DDoS protected | [See tier price](https://sixtynet.net/aff.php?aff=39) |
| RAID10 8-core | 8 / 8 GB / 700 GB + 300 GB bonus | 15 TB, 10 Gbps, DDoS protected | [See tier price](https://sixtynet.net/aff.php?aff=39) |

Two footnotes from the page that change how you use these machines. The AS9929 residential plans reject all external probes and scans, and only whitelisted or port-forwarded devices can reach them, which makes them reachable for your own tooling and little else. Refunds on those AS9929 plans are issued as website balance, not money back to your card.

There is also a mobile line: dynamic mobile IPs with 50 GB of high-speed data, described by the company as slow next to fibre and meant for light Windows work where the mobile address is the point. A third-party writeup quotes **$50/yr** and **$100/yr** for the two mobile plans; treat those two numbers as second-hand and confirm at checkout.

## What "native" actually means, and how to check an IP in four steps

Native describes where an address is registered and where the machine really sits. The four properties have to agree: the country in the registry, the network announcing the address, the country in public geolocation databases, and the physical location of the server.

|  | Native IP | Broadcast or borrowed IP |
| --- | --- | --- |
| Registered country | The country where the server runs | Often a different country |
| Announced from | A local network in that country | Announced in one place, labelled as another |
| Geolocation databases | Show the server's country | May disagree between databases |
| Server's real location | Matches the IP's country | Can be far from what the IP claims |
| Consistency over time | Stable | Can shift when databases update |

You can run the check yourself on any VPS, including a test IP before you buy:

1. **Run whois.** On Linux or macOS, `whois 203.0.113.10` with your own address. Read the *country* field and the network owner. Japan and Korea fall under APNIC, the US under ARIN.
2. **Cross-check two or three geolocation databases.** A native IP reports the same country in all of them. If one says the US and another says the Netherlands, you have a borrowed address.
3. **Check the ASN.** The announcing network should be one that operates in that country. A hosting ASN registered abroad is the classic giveaway.
4. **Give new IPs time.** Databases refresh on different schedules, so a freshly assigned address can show stale data for a while.

One boundary worth stating plainly, because sellers rarely do: a native IP describes where your server is. It does not guarantee access to any third-party service, and it is not a way around anyone's terms or region rules. Any page promising that a native IP "bypasses geo-restrictions" is overselling.

## Native, residential and data center get used interchangeably

Three sellers, three definitions, and the words do not mean the same thing across them.

Mondoze and Casbay both sell what they call **data center native IPs** in Malaysia, assigned by their own IDC. Casbay's pitch is that other sites will read you as a regular Malaysian local. Neither product is residential, and both call it native, which fits the four-part test above.

ServerGigabit labels its product "Native IP VPS" and then states in the spec sheet that the address is a **dynamic residential IP**. Its FAQ pushes further, claiming residential IPs are less likely to be associated with spam, harder to trace and less attractive DDoS targets than data center IPs. No figures support those three claims, and they sit awkwardly against the fact that Mondoze and Casbay sell data center addresses under the same "native" banner. Take the useful part (residential addresses come from consumer ISP blocks) and leave the performance claims.

Now apply the test to SixtyNet. A US carrier residential address on a Los Angeles server is registered in the US, announced by a US ISP network, and geolocated to the US, so it passes all four checks. That consistency is what the label buys you. What actually matters for account work is the second property: the address belongs to a consumer ISP block rather than a hosting provider's range.

## Ports 80 and 443, and why the cheap residential plan can't host a site

SixtyNet closes ports 80 and 443 on every residential plan and says so on the plan card, citing IP risk control. No amount of configuration gets around it. If your project is a storefront, a landing page or anything a browser needs to reach over HTTPS, the residential and AS9929 residential plans are the wrong purchase.

The LAX plans are the alternative. SixtyNet does not label them residential, they are advertised with DDoS protection, and they carry no port restriction. LAX-STARTER is $200/yr for the same 2 vCPU, 2 GB and 5 TB as Residential-STARTER, so the port restriction costs you $60/yr less rather than more. The trade is the address type: you get a Los Angeles server address, not a consumer ISP one.

If you are unsure which of the two you need, answer one question. Does anything have to connect to your server from the public internet on a standard web port? Yes means LAX. No means residential is fine.

## How many IPs does your job actually need?

Every plan in SixtyNet's lineup gives you one IP. That single number decides more purchases than CPU does, and it is the part comparison posts skip.

One account, one app, one streaming desktop, one scraping job: one IP is enough, and the cheapest plan that fits your RAM need is the right buy. For most people reading this, Residential-STARTER at $260/yr or LAX-STARTER at $200/yr is the whole decision.

One IP per account across a matrix: you cannot scale by adding addresses to a single box at most of these sellers. Mondoze states outright that it supports one IP per VPS and does not provide multiple IPs on one machine. The same seller only swaps an address if you report it unusable within 24 hours of purchase. SixtyNet's VPS page lists no extra-IP add-on either, so a 20-account matrix means 20 VPS instances, or a conversation with support before you assume otherwise.

Run the arithmetic before you commit to a matrix. Twenty Residential-STARTER instances cost $5,200/yr for 20 US residential addresses. A dedicated server with a native /24 in Tokyo from another seller costs $418/mo, about $5,016/yr, for 253 addresses. Per IP that is roughly $260/yr against roughly $20/yr, a gap of more than ten times. The cheap-per-IP route gets you data center addresses in Japan; the expensive route gets you consumer ISP addresses in Los Angeles. Neither is wrong. Knowing which one your use case needs is the point.

## When an address gets flagged, who replaces it

Check the replacement policy before you pay, because it sets your real cost of ownership.

Mondoze replaces an IP only if you report it unusable within 24 hours of buying. JUSTG states that it does not replace IPs for free and that you buy an additional address through the upgrade options if you want a different one. SixtyNet's practical protection is the refund window: a third-party writeup reports a **3-day money-back period**, well short of the 30 days common elsewhere, and the AS9929 residential plans refund to account balance instead of cash. Confirm both terms on the site before ordering, then plan your testing around them. If the 3-day figure holds, you have 72 hours to run the checks in this article on the actual address you were assigned.

## Where SixtyNet's prices sit against other sellers

Verified prices only, no links, no vouchers. Every figure below comes from the seller's own page.

| Seller | IP type and location | Entry price | What to know |
| --- | --- | --- | --- |
| Mondoze | Malaysia data center native | $8.33/mo (2 GB, promo; list $9.99) | One IP per VPS, no extra IPs; swap only within 24 h; all VPS bandwidth is shared |
| ServerGigabit | Dynamic residential | $30.99/mo (4 GB, 5 Mbps) | 18–24 h provisioning; port forwarding only from the $40.99 tier |
| JUSTG | Native Japan / Korea | $19.99/mo or $119.99/yr (512 MB) | One IPv4 on cloud VPS; no free IP replacement; /24 blocks only on dedicated servers from $418/mo |
| Casbay | Malaysia data center native | No public pricing | Claims instant deployment after payment |
| SixtyNet | US residential, Los Angeles | $260.00/yr Residential-STARTER; $200.00/yr LAX-STARTER | 80/443 closed on residential; DDoS-protected LAX line has no port restriction |

On raw specs per dollar, SixtyNet's residential tier is competitive: 2 GB RAM with 5 TB of traffic at $21.67/mo equivalent undercuts ServerGigabit's 4 GB at $30.99/mo with a 5 Mbps port, and lands close to JUSTG's $19.99/mo entry plan that ships with 512 MB.

## Which SixtyNet line fits which job

**Single social or marketplace account, ad verification, a scraper that needs a US consumer-looking address:** Residential-STARTER, $260/yr. One IP, 2 GB RAM, no web ports. 👉 [Start with Residential-STARTER](https://sixtynet.net/aff.php?aff=39)

**Small site, API endpoint, or anything that must answer on 443:** LAX-STARTER at $200/yr, or LAX-MEDIUM at $800/yr once 8 GB and 20 TB are in play.

**China-route traffic with BGP:** the Los Angeles China Unicom-Premium plan at $2,500/yr, which includes a free BGP session setup, limited BGP technical support and 95th-percentile billing on a 100M base port. This is an network-engineering purchase, not a starter VPS.

**Heavier residential workloads:** the 4-core, 8-core and 16-core residential tiers, all still single-IP and still closed on 80/443.

**Mobile carrier addresses:** the mobile line, 50 GB of high-speed data, chosen for the address rather than the throughput.

## Before you order

Four things to confirm on the page and in the terms, in this order:

1. **Ports.** Residential means no 80, no 443. If your plan needs them, you are on the wrong line.
2. **Billing period.** The prices on the VPS page are annual. Budget the year, not the month.
3. **Refund terms and the balance-only clause** on AS9929 residential plans. Run your whois, geolocation and ASN checks inside the window.
4. **The IP itself.** Ask support which carrier the residential address comes from before you buy. A 2025 third-party review of a Cox Communications address noted a $5/mo surcharge for that carrier over the base single-ISP price, so the carrier is worth naming in your ticket. The same review reported card payments suspended for fraud screening at the time; check what the checkout actually accepts before you rely on a card.

## FAQ

**Is a residential IP the same as a native IP?**
Not automatically, but they can overlap. Native means the registry, the announcing network, the geolocation databases and the server location all agree. A US residential address on a Los Angeles server meets that test. A Malaysian residential address on a German server would not.

**Will a native IP unlock Netflix, ChatGPT or a regional store?**
Not guaranteed. JUSTG's own documentation says a native IP "does not guarantee access to any third-party service," while also publishing an October 2026 test in which five services worked on its Japanese and Korean addresses. Both statements come from the same seller, and the honest reading is that a clean, consistent address improves your odds and no provider can promise the outcome. Policies change without notice.

**How many IPs come with one VPS?**
One, on every SixtyNet plan and on the entry plans at Mondoze and JUSTG. Multi-IP setups start at dedicated servers with a /24 or 256 addresses.

**What happens if the IP is already flagged when I get it?**
Run the four checks immediately, open a ticket with the results, and use the refund window if the answer is unsatisfactory. SixtyNet's reported window is three days, so do not sit on it.

**Can I run Windows on it?**
The control panel SixtyNet uses advertises one-click rebuilds across a large OS template library plus VNC console access. If you need licensed Windows rather than a template, confirm with support before ordering.

**Is 5 TB of traffic real, or throttled?**
The residential and LAX plans list a traffic allowance and a port speed (2 Gbps on the small plans, 10 Gbps higher up), which is different from the "unmetered" label some sellers use to hide a shared pipe. Mondoze, for comparison, states plainly that all its VPS bandwidth is shared.

Pick by IP count first, port requirements second, RAM third. That order gets most people to Residential-STARTER at $260/yr or LAX-STARTER at $200/yr in under a minute, and keeps everyone who needs a website off a plan that cannot serve one. 👉 [See all SixtyNet VPS plans and current prices](https://sixtynet.net/aff.php?aff=39)
