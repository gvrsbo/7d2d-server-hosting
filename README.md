# 7 days to die server hosting free: what actually costs nothing, which free options survive horde nights, and when 7d2d.net is worth paying for

If you want a server that stays online after everyone logs off without paying anything, you have three realistic routes: a credit- or ad-supported host, a small free cloud tier, or your own Linux machine. None gives you a large, heavily modded community server with no compromises. Paid hosting starts to make sense when the group is tired of keeping a PC awake, farming credits, or troubleshooting performance before blood moon.

**7d2d.net is paid hosting, not a free host.** Its entry plan costs **$5.99/month**, and new purchases have a **48-hour refund window**, not a free trial. Payment-processor fees are excluded from refunds, so the amount returned may be smaller than the amount charged.

I may earn a commission if you buy through my links, at no extra cost to you. That does not make 7d2d.net the automatic answer: for a two-person vanilla world, a free option may be perfectly adequate.

If you already know you want paid hosting with one-click overhaul mods and console crossplay on the appropriate plans, 👉 [check the current 7d2d.net plans and pricing](https://7d2d.net?fpr=li-878011).

## 7d2d.net plans and prices

Prices below are monthly rates. Prepaying also reduces the effective monthly cost: **10% off for 3 months, 15% for 6 months, and 22% for 12 months**. Since longer prepayment commits you to a server you have not lived with yet, testing on monthly billing first is the more conservative choice.

| Plan | Monthly price | Recommended players and world size | Mod and crossplay differences | Purchase |
| --- | ---: | --- | --- | --- |
| **Plan S — Starter** | **$5.99/mo** | Up to about **8 players**; random world generation up to **6K** | Vanilla focus. Do not assume its advertised crossplay label overrides the restriction described on the rental page; for a PS5 or Xbox group, Plan M is the explicitly documented starting point. | [Start with Plan S on 7d2d.net](https://7d2d.net?fpr=li-878011) |
| **Plan M** | **$9.99/mo** | Up to **16 players**; random world generation up to **10K** | Modlets, Darkness Falls and Vanilla Plus; FTP/imports; daily backups. The rental page identifies M as the first plan with console crossplay. | [Choose Plan M for a small or crossplay group](https://7d2d.net?fpr=li-878011) |
| **Plan L** | **$17.99/mo** | Up to **32 players**; random world generation up to **12K** | One-click support for major overhaul packs including Darkness Falls, Vanilla Plus, PROJECT Z, War3zuk, Asylum and Rebirth, plus compatible imported worlds. | [Compare Plan L for a larger modded group](https://7d2d.net?fpr=li-878011) |
| **Plan XL** | **$29.99/mo** | Up to **64 players**; random world generation up to **16K** | Full overhaul stack, larger random worlds and compatible larger imports, aimed at public communities and streamers. | [Check Plan XL for a public community](https://7d2d.net?fpr=li-878011) |

Slot counts are recommended limits, not magic capacity numbers. The provider’s pre-sales FAQ says you can raise maximum slots in the panel if performance allows. A 64-slot server that spends its life lagging is not cheaper per player in any meaningful sense.

## The genuinely free options, and the catch attached to each

“Free” on a hosting page can mean four very different things: a permanent free tier, credits you have to earn, a short trial, or free software running on hardware you already own.

| Free route | What you actually get | Main limitation | Who it suits |
| --- | --- | --- | --- |
| **Enzonic Cloud free tier** | **2 GB RAM, 200% CPU (2 vCores), 10 GB SSD storage**, 24/7 uptime, full panel access, USA or Spain, Cloudflare Spectrum DDoS protection; RAM, CPU and storage can be added later | 2 GB is very little for this game. Its free page describes a private squad server for 4–10 friends, but hardware capacity and a smooth experience are not the same promise | Testing server administration or running an extremely light, temporary setup |
| **AxentHost credits** | No card; **4 GB costs 20 credits per hour**. Credits are earned on the site and in its Android/iOS apps. Unlimited player slots are advertised, with EU and North American nodes and no idle shutdown while credits last | It is free of card charges, not free of work. You must keep earning credits to keep the world running | A small group willing to manage a credit balance and start with a modest map |
| **Squadnox** | Ad-supported free hosting through its app, no artificial slot limits, and advertised capacity of up to 8 CPU cores and 16 GB RAM using NVMe storage | You start the server from the app and friends can “boost” it. The headline hardware capacity is not the same as reserving 16 GB for every free server | Friends comfortable with app-based launching and an ad-supported model |
| **NodeMesh on your own Linux host** | One host free with no time limit, including panel, console, config editor, mod manager, crash auto-restart and traffic relay | Runs on **Linux only**, needs **at least 8 GB RAM and 12 GB recommended for the game server alone**, and goes offline when your PC does. Its 7 Days to Die support is still described as beta pending full hardware testing | Someone with a spare Linux PC, home server or Linux VPS |

AxentHost publishes useful planning figures for its own environment: **4 GB for a small group on Navezgane, around 6 GB for an eight-player crossplay world, 8 GB for generated worlds, and 12 GB or more for overhaul mods**. Those figures explain why a 2 GB free tier should not be treated as a dependable eight-player solution.

Enzonic is the easiest free service here to describe precisely, but also the easiest to outgrow. It charges nothing for its base allocation and can be upgraded without reinstalling. AxentHost is more credible on memory planning, but its hourly credit consumption means “24/7” lasts only while your credits do. Squadnox shifts part of the convenience cost onto app management and friend boosts. NodeMesh removes the hosting bill while leaving electricity, hardware and uptime entirely with you.

## The best free option for many groups: run the server yourself

The **7 Days to Die Dedicated Server** is a free Steam download, **app 294420**. It is separate from the game client, app **251570**, and you do not need to buy another copy of the game on the machine running it.

A practical self-hosted setup looks like this:

1. Use a **64-bit Windows or Linux PC** with a modern processor and an SSD. Set aside **6–8 GB of RAM for most groups**, and **12 GB or more** for a 10K map, an old world or an overhaul. That memory is for the server; if you play on the same machine, the client needs additional memory.
2. Install app **294420**, copy and edit `serverconfig.xml`, and keep a backup of the save folder before changing major settings or installing mods.
3. Forward and allow **TCP 26900 and UDP 26900–26903** by default. If you change `ServerPort`, adjust the associated UDP ports to match; for example, a server on port 26920 uses 26921–26922.
4. Keep the web dashboard on **TCP 8080** and telnet on **TCP 8081** closed to the internet unless you genuinely need remote access. Lock them down rather than simply forwarding them.
5. Give players the **game port**, not the query port shown in some server lists. Using the query port can produce “Could not retrieve server information.”

Self-hosting fails for some home connections for a reason no panel setting fixes: **carrier-grade NAT**. If your ISP shares a public IP among customers, ordinary router port forwarding will not work. You need a public IP from the ISP, a relay such as NodeMesh’s, or a rented server with reachable ports.

There is also an administrative benefit to a dedicated process. Co-op hosted from your game client disappears when you stop playing and puts the whole load on your PC. A dedicated server keeps its own world and exposes configuration and admin tools that co-op does not.

## Settings that break after an update, and crossplay rules that block consoles

Since **V3.0**, about thirty gameplay properties moved out of their old `serverconfig.xml` roles. Changing `GameDifficulty` or `BloodMoonFrequency` may do nothing, with no warning. Difficulty, day length, blood moon behavior, loot and XP now come from **SandboxCode**.

To set them correctly:

1. Start a new game and open **Sandbox Options**.
2. Configure your rules in the game.
3. Copy the generated code.
4. Put it in `<property name="SandboxCode" value="..." />` on the server and restart.

Server name, password and visibility still belong in `serverconfig.xml`, alongside settings such as world, seed and zombie caps. Maximum players may be controlled from your host’s settings page rather than only from XML.

PS5 and Xbox players see a much narrower set of servers. The crossplay checklist published by hosts and 7d2d.net’s own guidance adds up to this:

- `ServerAllowCrossplay` set to **true**
- `EACEnabled` set to **true**, so Easy Anti-Cheat stays on
- `IgnoreEOSSanctions` set to **false**
- **8 player slots or fewer**, including PC players in the total
- **No mods**
- Public visibility so console users can find it through the server browser
- An **8K world or smaller**, which 7d2d.net specifically recommends for smoother console compatibility

A server can meet every other requirement and remain invisible to consoles because EAC is off or a mod is loaded. If console players cannot see a correctly configured server, check that everyone’s game version matches, then check region and active server-browser filters.

## Mods: what works on a free server and what you pay for

The rule is simple even when installation is not:

- **Server-side XML modlets** generally need nothing on each player’s computer.
- **Mods with their own assets or code** normally must be installed on both server and clients. They are also incompatible with console crossplay.
- **Total overhauls such as Darkness Falls** must be installed consistently on the server and every client. They commonly require a **fresh world**.
- Put each modlet folder containing its configuration into `Mods/`. Uploading random archives without checking their folder structure is a common way to produce a server that will not start.

Free hosting is least attractive at exactly this point. Once a group wants Darkness Falls, a generated world larger than 6K, daily backups, easy file uploads and predictable memory, the “free” option often becomes a series of unpaid maintenance sessions.

7d2d.net’s paid proposition is strongest here. It advertises one-click installation for **Darkness Falls, Asylum, Undead Legacy, War3zuk, Rebirth, PROJECT Z and Vanilla Plus**, with FTP for other packs. Supported packs are described as version-pinned so the server build matches the pack’s supported game release. Before installing a particular overhaul, ask support which game release it currently pins to; a one-click installer cannot make an incompatible modpack compatible.

The provider also says it **migrates saves, mods and configs for free** for people already running a server. Migrating regions is less automatic: its pre-sales documentation says worlds do not transfer automatically when you switch regions and must be uploaded again via FTP. Available deployment locations include **Canada/US-East, US-West (Portland), the United Kingdom, France and Australia (Sydney)**.

## Is 7d2d.net the right paid choice?

It is a sensible candidate when you value game-specific administration over the lowest monthly price. Its own comparison describes a 7 Days to Die-specific panel, telnet/RCON access, daily backups, automated restarts, DDoS protection, wipe helpers and one-click overhauls. Plan M at **$9.99/month** is the group’s default recommendation on its rental page and the first plan explicitly documented there for console crossplay.

For a private PC-only vanilla group of two to six players, **Plan S at $5.99/month** is the cheaper fit. For most groups asking for both mods and crossplay, Plan M is the safer starting point—but crossplay itself still requires a vanilla server capped at eight total players. You cannot buy Plan M, install Darkness Falls, and expect console players to join that particular world.

There are reasons to hesitate:

- **Reputation evidence is mixed and the review sample is small.** Trustpilot showed **2.4/5 from 13 reviews** in a June 2026 snapshot. Individual reviews complained about a cluttered interface, hidden controls and poor support responses; other user feedback quoted on hosting documentation praised setup speed and support. A handful of reviews cannot prove how your experience will go, but it is enough reason to test rather than prepay for a year.
- **It is not free after two days.** The refund window is 48 hours from a new purchase, processor fees are not returned, and refunds can be denied for Terms violations.
- **Renewal is automatic.** Cancellation is done through **Manage → Cancel Subscription**. Set a reminder shortly after purchase if you only want to evaluate it.
- **Promotional comparisons are vendor-authored.** Treat claims such as “3-minute setup” or superiority over generic control panels as vendor positioning. Your world size, mod list and distance to the node will matter more.

That leads to a straightforward buying strategy: choose the smallest plan that matches today’s world and mod list, pay monthly, and use the first 48 hours to test joining, latency, save restoration, backups and your actual modpack. Do not use a refund window as permission to skip those tests.

👉 [Open 7d2d.net through my link to review the current plans before ordering](https://7d2d.net?fpr=li-878011)

## What I would choose

- **No budget and only a few friends on Navezgane:** try AxentHost’s credits or self-host on a machine you already own. Accept the credit requirement or the uptime dependence before inviting everyone.
- **A free public test server:** Enzonic’s 2 GB tier is a real, specified free allocation, but treat it as a starting tier rather than proven capacity for 4–10 demanding players.
- **A spare Linux machine that can stay on:** NodeMesh’s free single-host plan is the most generous software offer, especially with its traffic relay removing port forwarding. Remember that its 7 Days to Die support is still marked beta.
- **A small vanilla PC group that does not want to administer Linux:** 7d2d.net Plan S costs $5.99/month.
- **A private group wanting mods, backups and easier administration:** Plan M at $9.99/month is the balanced choice. For console crossplay, keep that server vanilla, EAC-enabled and at eight slots or fewer.
- **A large public overhaul community:** compare L and XL, but budget for testing and realistic memory requirements rather than selecting by maximum slot count alone.

Free hosting works best when someone in the group is willing to provide the missing resource—time, hardware, credits or attention. Paid hosting is worth $9.99 or $17.99 when removing that ongoing obligation is what actually lets the group keep playing.
