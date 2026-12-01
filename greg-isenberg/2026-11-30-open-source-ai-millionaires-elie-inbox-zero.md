---
title: "Open Source + AI is Creating Millionaires"
podcast: "The Startup Ideas Podcast"
host: "Greg Isenberg"
guest: "Elie (founder of Inbox Zero and Rakazo)"
feed: "https://rss2.flightcast.com/ordbkg8yojpehffas7vr7qpc.xml"
transcript_url: "https://rss.flightcast.com/transcripts/01M8NGMNWKD83XX1YS8ZY6WS0H.vtt"
published: 2026-11-30
captured: 2026-12-01
duration: "37:39"
transcript: "publisher VTT (flightcast), ~7,300 words — full episode, one garbled gap at 08:07–08:26"
related: "2026-10-29-saas-is-dead-free-tool-upsell-intelligence.md, 2026-10-08-eight-github-repos-viral-make-money.md"
---

# Open source SaaS is ordinary SaaS with the code on GitHub

> Open source SaaS earns money like any SaaS: a monthly subscription for the hosted
> version. The open code is a marketing lever and a differentiator in a crowded market
> with closed-source leaders. Big money comes from on-premise contracts with enterprises.
> In a niche whose buyers do not care about code, it adds nothing.

**Source note:** every revenue number is the guest's own claim (his products, his
friends' products), shown on slides or said in passing. None is verified here. The
transcript is machine-made: "Rikazo/Rekazzo/Ricasso" = Rakazo, "Post-Is/Posties" =
Postiz, "Navarre/Nouveau" = Postiz's founder, "Darb/Dubb" = Dub, "Documento" =
Documenso.

## Insights

### 1. Three kinds of open source — only one is a business for a small team
- **Packages** (Zod, Lodash): *"super hard to monetize"*. They pay off as CV or consulting.
- **Infrastructure** (MongoDB, HashiCorp, databases): huge companies, but *"difficult for
  like a regular person to go and create the next MongoDB"*.
- **SaaS** (Postiz, Papermark, PostHog, Supabase, GitLab, Inbox Zero, Rakazo): a full app
  with database, server and front end. This is where the money is right now.

### 2. The business model is plain subscription
*"It's SaaS, the same way as any business in the world."* Rakazo $15/month, Inbox Zero
$20, Papermark €24 for the hosted version; self-hosting is free. Claimed revenue:
Papermark 4M ARR (couple, three years), Postiz 5M ARR, Cal.com 7M+ (maybe 12M now, closed
since), Inbox Zero *"tens of thousands of dollars per month"*, Rakazo ~5k/month in its first
weeks of charging.

### 3. Open source is not in the sales copy
Papermark and Postiz mention it only in testimonials. *"Almost no one would know it's open
source coming to the landing page."* Many users do not know PostHog is open source. The
buyer pays for the product; the open code works on developers, GitHub and X.

### 4. Why people pay when they could self-host
- Self-hosting means a server and security work and *"can easily cost $20 to $100 a month"*.
  The hosted version is cheaper than doing it yourself.
- Self-hosters are mostly not the customer: *"the 0.1% of the world"*.
- *"99% of people are never going to self-host."* Security fears push people toward hosted.
- Enterprises pay *"thousands of dollars a month literally just for support"* to self-host
  Inbox Zero safely.

### 5. Why now: code is cheap
If a product took a few days and tokens to build, the code is no secret. AI also lowers
the bar to contribute: Inbox Zero has 13,000 stars and *"barely had any contributions"*;
Rakazo has almost 300 contributors and merges *"thousands of pull requests"*. People
contribute for their CV, or to make the product work the way they want and fix bugs with
their own agents.

### 6. Agents prefer open source (one claim, three hours old)
Theo (T3) said agents pick the open product when two are otherwise equal. Elie had read it
*"three hours ago"*. He adds that quality still decides, and that Postiz's growth levers
*"could apply to a closed source startup as well"*. Treat as a hypothesis.

### 7. How the stars came: trend-jacking
Rakazo was built *"the day after Grokbot was launched"* and announced as an open-source
Grokbot built in a day: thousands of stars from day one. Greg adds: open-source a product
with many haters. Kevin Rose's launch post: DocuSign *"wants $8,100 a year from a 15-person
team just to sign PDFs"*, open-source clone, one-click deploy to your own Vercel, 4.4M
views. Pattern: price anger + a named enemy + a playful name. Both cases rest on an existing
large following (Kevin Rose; Elie's 13k-star repo and X account).

### 8. The license is the defence
- MIT, Apache 2.0: anyone may do anything.
- **AGPL v3**: forks must stay open — *"if you're a bigger company, you're definitely not
  going to want to go and do that"*. Common choice for open source SaaS.
- BUSL (Terraform): use for free, but no competing product. SSPL (MongoDB): aimed at AWS.
- An `ee/` folder (Papermark, Cal.com): part of the code is not free.
- Copying is possible anyway: *"you can literally take screenshots of any SaaS and build it anyway"*.

### 9. Why Cal.com and Dub went closed
Both founders told Elie: security. Open code lets any agent read every line. Elie disagrees
in part (more eyes = safer) and uses AI reviewers on every PR; OpenAI and Snyk ran a free
pen test on both his repos. Outside view: they closed to stop competitors.

### 10. Enterprise on-premise is the big money
Banks and agencies run GitLab or Inbox Zero inside their own network. Arithmetic: GitLab
$100 × thousands of developers = $10M contract; Inbox Zero $20 × 400 seats ≈ $100K a year.
Closed products can do on-premise too, but open source fits it more naturally.

### 11. When to open source — and when not
- **Yes:** a broad market with many alternatives and a closed-source leader. Being the open
  one *"massively cut down the competition"*: any model, customisable, on-premise.
- **No:** a niche app (plumbers, realtors) — *"you're not going to get the GitHub trending
  to push your marketing"*. Also no for an established business: closed → open is a big move.
- **Best:** at the start, as a marketing boost.

### 12. Forecast
Small teams (<5 people) with open source SaaS above $1M ARR in 2027: *"in the tens"*.

## What it means for Jens

- **ExtCharge is the one product that fits Elie's "yes" case.** Its buyers are developers
  (they read GitHub), there is an incumbent whose client `ExtPay.js` is open source while the
  server is not public (ExtCharge's own README premise; a quick search found no open-source
  server alternative), and ExtCharge is already drop-in compatible with that client. The
  enemy line writes itself: a per-transaction fee on your extension's revenue. An AGPL server
  plus a hosted version is exactly the model of insight 2 and 8. Caveat: it is a payment
  server handling other developers' Stripe access — the Cal.com security argument (insight 9)
  weighs most here, and an AI review per PR is the minimum.
- **Under the bet rules this is not a new bet.** A changed channel or positioning is the same
  bet continued — no new budget, no new two weeks. ExtCharge's positioning rule (never name
  ExtensionPay in cold copy) would also need rethinking for a developer launch.
- **The distribution in this episode needs a following Jens does not have.** Rakazo and Kevin
  Rose launched to large audiences. Without one, the open-source channels are one-shot: Show
  HN, GitHub trending, r/selfhosted, r/chrome_extensions. That is a lottery with no measurable
  volume up front — closer to an exploration bet, and that slot is taken by invented-sports.
- **Everything else is the "no" case.** The extensions (FinGrab, InvoiceGrab …) serve
  end users who do not care about code, and they already sell — Elie keeps both cases closed.
  The one argument for them: open code would prove "your data never leaves the browser". Low value.
- **The agent harness (otto, assistant, Fabrik) sits in the most crowded market of all.**
  Elie names *"hundreds of like these GrokBot alternatives"*. otto is already public and has 0
  stars. Being one more open harness is no differentiator.
- **Launch Kit and e-invoice: no closed leader to undercut.** Auth and mailing have strong open
  projects already; XRechnung/ZUGFeRD has open libraries (e.g. Mustangproject).
- **Small tools** (verify-quotes, klartext, jobctl, agent-commit-guard; ticket-forge is already
  public) are "packages": CV value, no revenue.
