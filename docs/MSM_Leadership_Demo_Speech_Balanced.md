# Multi-Site Manager (MSM): 20-minute presentation script

Deck: MSM_Leadership_Demo_2_Slides (2 slides). About 15 minutes talking over the slides, plus a 5-minute live demo. Cues in *[brackets]* are for the presenter. Don't read them aloud.

| Part | What | Time | Running total |
|---|---|---|---|
| Opening | How many times should we write the same page? | 1 min | 1:00 |
| Slide 1 | Why, objectives, scope, outcome | 6.5 min | 7:30 |
| Slide 2 | Technical solution, experience, business impact | 6.5 min | 14:00 |
| Live demo | Edit once, detach, merge | 5 min | 19:00 |
| Close | Summary and three asks | 1 min | 20:00 |

## Opening (1 min): Slide 1

"Good morning, everyone, and thank you for your time.

I'll start with one question: how many times should we write the same page? For most of our markets today, the honest answer is once per market. The same page is copied, edited and published again and again.

In the next 20 minutes I'll show you how Multi-Site Manager, MSM for short, changes that to **once**. I'll explain the approach on two slides and then show it working live on the WKND site, so you can judge for yourselves."

## Slide 1: Why, objectives, scope and outcome (6.5 min)

### Why we did this (1.5 min)

"Let me start with a real example. WKND has an adventure page called Bali Surf Camp. It appears on our main site, on our Canada site and on our United States site.

Without MSM, those are three separate documents. When the camp dates change, someone edits three documents, checks three and publishes three. That's three times the effort and three chances to get it wrong. If one is missed, customers in that market see outdated information, and nobody notices until someone complains.

WKND has 65 pages. With three sites, that's 195 documents to keep aligned. Every new market adds another full set, so the cost grows with every market we open. That's what this proof of concept set out to fix."

### Objectives (2 min)

*[Point to OBJECTIVES]*

"We set three objectives, kept simple on purpose because they describe what authors actually need.

**First, reuse content: one base site feeds many markets.** The base site, WKND, holds the master content. Canada and United States are child sites. A child site doesn't start with copies. It borrows its pages from the base. So Bali Surf Camp is written once, and both markets show it.

**Second, stay in sync: merge or replace from the base.** Content changes over time. When the base team updates a page, markets need that change. When a market has made its own edits, it gets a choice: merge the base change into its version, or replace its version with the base.

**Third, stay local: detach only the pages that must differ.** Markets do need some local content. Canada needs its own legal text and contact details, and a market may run its own offers. So a market can detach a page and make it its own. The key word is *only*. In practice it's a short list: navigation, footer, offers and legal pages. Everything else stays shared.

So the principle is: **share by default, localize by exception.**"

### Scope and approach (1.5 min)

*[Point to SCOPE AND APPROACH]*

"Here's exactly what we built:

- **In scope:** the WKND base site plus two markets, Canada and United States.
- **Out of scope:** inheritance at component level. A page is either shared or local, and a market can't share half a page. That's deliberate. It keeps things simple, because authors always know whether the page in front of them is the shared one or their own.
- **Setup:** five configuration steps: create the base and child sites, add the MSM tab, switch on the MSM content provider, and enable the Prepare and Apps menus authors use.
- **Author actions:** five words to learn: Inherit, Detach, Reconnect, Sync and Publish.
- **Team:** one site admin with access to the organization's configuration. No developers."

### Outcome (1.5 min)

*[Point to the numbers]*

"Here's the result. Without MSM, three sites times 65 pages is **195 documents**. With MSM, authors maintain **65**, plus only the few pages each market chooses to localize.

That's three times fewer documents. More importantly, it changes how cost grows. A fourth market doesn't mean 65 more documents. It means one row of configuration and a handful of local pages. The more markets we add, the bigger the saving."

*[Move to slide 2]*

## Slide 2: Technical solution, experience and business impact (6.5 min)

"This slide answers three questions: how is it built, what does it change for authors, and what does the business get?"

### Technical solution (3 min)

*[Point to the left column]*

"**Base and child sites in one repository.** All three sites run on the same code: one design, one set of components, one place to fix a bug. Markets differ in content, not in code.

**The MSM tab.** A configuration sheet with three columns: base, satellite and title. Each row connects a market to its base, so there's one row for Canada and one for United States. To add a market, you add a row.

**The MSM content provider.** This is the engine, and it follows one rule. When a market page is previewed or published, it asks: *does this market have its own copy of this page?* If yes, it uses the market's copy. If no, it uses the base page.

That rule gives us two practical benefits. First, **no broken pages**: if a market page is missing, the base page is shown. Second, **no slowdown for visitors**: the decision is made once, at preview and publish, not every time someone opens the page.

**The Prepare menu and MSM app.** This is what authors click: detach, sync, reconnect and publish.

And two points on risk at the bottom of the column: there's **no code change**, only configuration sheets and one shared repository. And it's **fully reversible** with a guided prompt, so if we change our minds, we can back out."

### Experience impact (2 min)

*[Point to the middle column]*

"For authors and site admins:

- **Author once.** The base team writes a page one time, and it appears in every market.
- **Local where needed.** Market teams detach only what's truly local, such as navigation, footer, offers and legal pages. Their time goes into local content, not into maintaining copies.
- **Choose the sync mode.** When the base changes, a market's local pages are never overwritten without warning. Merge brings in the change and keeps local edits, and that's the normal choice. Replace resets the page to the base. If a page no longer needs to be different, **Reconnect** makes it shared again, so detaching isn't a one-way door.
- **Bulk actions.** In the MSM app, authors tick pages and act on all of them at once. Publishing 20 pages across two markets is one action, not 40 clicks.

One more point leaders often ask about: a base change doesn't go live in every market automatically. Each market publishes when it's ready, which gives local teams control over timing, for example around a local campaign."

### Business impact (1.5 min)

*[Point to the right column]*

"For the business, this adds up to four things:

1. **Lower cost to run many markets.** Fewer documents means less editing, less checking and fewer mistakes. On WKND, 195 documents became 65.
2. **One source of truth.** A product or legal change is made once on the base, and every market can pick it up.
3. **Faster new markets.** A new market is a complete working site from day one, because it inherits everything. The team builds only what's different.
4. **Simple, safe operations.** It's configuration, not code, and it's reversible.

Now let me show it to you."

## Live demo (5 min)

*[Open these tabs before the session: base Bali Surf Camp, Canada Bali Surf Camp, US Bali Surf Camp, base footer, Canada footer, MSM app.]*

**Step 1: Edit once (1.5 min).** "I'm on the base Bali Surf Camp page, and I'll change the camp dates. *[Edit, preview.]* Now Canada: *[switch, refresh]* it shows the new dates. United States: *[switch, refresh]* the same. Neither market has its own copy, so both show the base. One edit instead of three."

**Step 2: Make one page local (1.5 min).** "Canada needs its own footer with a Canadian contact. *[Open the Canada footer → Prepare → Detach → edit the contact line → preview.]* Canada shows its own footer, and United States *[switch]* still shows the base one. One page became local, and the other 64 stay shared."

**Step 3: The base changes, so we merge (2 min).** "Now the base team adds a new social link to the footer. *[Edit the base footer, preview.]* Canada's footer doesn't change by itself, because its local work is protected. The Canada author decides. *[MSM app → select the Canada footer → Sync → Merge.]* Canada now has the new link **and** keeps its Canadian contact. To drop its changes instead, Canada would choose Replace.

That's the whole idea in three steps: write once, localize by exception, and sync on the market's terms."

## Close (1 min)

"To summarize: one base site, many markets. Authors write once and localize only what must be local. Markets stay in sync on their own terms. It's all configuration, with no code, and it's reversible.

On WKND, that turned 195 documents into 65.

We'd like three things from this group:

1. **Agreement** to make this the standard approach for new markets.
2. **A pilot market** to onboard next, so we can measure the time to launch.
3. **A content owner** in each market who decides which pages go local.

Thank you. I'm happy to take questions."

## Backup Q&A

| Likely question | Short answer |
|---|---|
| Does this need developers? | No. Configuration sheets and one shared repository. |
| What if a market page is missing? | The base page is shown, so there are no broken pages. |
| Can we undo it? | Yes. The setup is fully reversible with a guided prompt. |
| Can a market change one banner on a shared page? | Not by itself. Inheritance is per page, so the whole page becomes local. |
| Does a base edit go live everywhere immediately? | No. Each market publishes when ready. Bulk publish keeps that quick. |
| Is this translation? | No. MSM reuses content across markets. Translation is a separate step that works alongside it. |
| Does it slow the site down? | No. Pages are resolved at preview and publish, not on each visit. |
| How big was the test? | 65 pages on three sites: base, Canada and United States. |

## Before you present

- On both slides, replace "Detail PPT – Link" and `{org}` with the real values.
- Make sure the Canada footer isn't already detached and the base footer doesn't already have the new social link.
- Open all browser tabs and sign in beforehand.
- Keep screenshots of each demo step as a backup in case the network fails.
