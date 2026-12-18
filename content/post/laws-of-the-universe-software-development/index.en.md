---
type: post
build:
  publishResources: false
draft: false
translationKey: laws-of-the-universe-software-development
title: "The 11 Laws of the Universe, According to My Codebase"
subtitle: "David Epstein says to pick the one or two that fit the problem you're working on. My problem is a legacy service, so I picked all eleven."
description: "Eleven mental models from David Epstein's 'laws of the universe' reel, each one translated into software development — sprint boards, estimates, code review, and the fence nobody remembers building."
date: 2026-12-18
lastmod: 2026-12-18
slug: laws-of-the-universe-software-development
author: Thiago MadPin
image: cover.webp
imageAlt: "Cartoon illustration of a tired developer at a laptop in front of a chaotic whiteboard of tangled flowcharts, a wooden fence built across the office, a squirrel perched on it, and a printer spilling paper"
categories: [Tech]
tags: [mental-models, software-engineering, sarcasm, estimation, code-review, adhd]
showtoc: true
---

A 58-second video showed up in my feed the other day: [David Epstein](https://davidepstein.com/) with **"11 Laws of the Universe"**. Eleven mental models, rattled off at speed, with a list on the left that fills in as he goes. It ends with the advice:

> Pick the one or two that fit a problem you're working on right now and keep them close.

Lovely advice. I work in software. I don't have "one or two" problems — I have a backlog. And every single one of these eleven laws is already in it, wearing a lanyard.

So here they are, in Epstein's order, each translated from ancient wisdom into *why your pull request is like that*. I've linked the original sources so you can verify I didn't make the laws up — only the sarcasm is mine.

> [!NOTE] TL;DR
> - **[Parkinson's Law](https://en.wikipedia.org/wiki/Parkinson%27s_law)** — work stretches to fill the time you give it. Your two-week sprint is proof.
> - **[Hofstadter's Law](https://en.wikipedia.org/wiki/Hofstadter%27s_law)** — it always takes longer than you expect, even after you've read this sentence.
> - **[Hanlon's Razor](https://en.wikipedia.org/wiki/Hanlon%27s_razor)** — assume incompetence before malice. Especially in pull requests.
> - **[The Pareto Principle](https://en.wikipedia.org/wiki/Pareto_principle)** — 80% of the bugs live in 20% of the code. It's the file called `utils`.
> - **[The Peter Principle](https://en.wikipedia.org/wiki/Peter_principle)** — everyone rises until they're bad at their job, then gets promoted to calendar owner.
> - **[Hick's Law](https://en.wikipedia.org/wiki/Hick%27s_law)** — more choices, slower decisions. That's why choosing a framework takes a quarter.
> - **[Goodhart's Law](https://en.wikipedia.org/wiki/Goodhart%27s_law)** — when a metric becomes a target, everyone games the metric. Hello, velocity.
> - **[The Dunning–Kruger Effect](https://en.wikipedia.org/wiki/Dunning%E2%80%93Kruger_effect)** — confidence rises faster than competence. See: every rewrite proposal.
> - **[Occam's Razor](https://en.wikipedia.org/wiki/Occam%27s_razor)** — the simplest explanation is usually right. It's the config change.
> - **[Chesterton's Fence](https://en.wikipedia.org/wiki/Chesterton%27s_fence)** — don't delete the weird line until you know why it's there.
> - **[Brooks's Law](https://en.wikipedia.org/wiki/Brooks%27s_law)** — adding people to a late project makes it later. Every quarter, a spreadsheet learns this for the first time.

## 1. Parkinson's Law 🕰️

> [!QUOTE] Work expands so as to fill the time available for its completion.
> — Cyril Northcote Parkinson, *The Economist*, 1955

Parkinson wrote it as a satirical essay about the British civil service, which is the most damning thing about it: it has been 70 years, and the joke is still in production.

In software, this law is so reliable it might as well be a build step. A four-day task with a Friday deadline will be delivered Friday at 16:58, complete with a fix for the bug that was introduced on Thursday. Give the same task two weeks and it will also take two weeks — it just gets a slower start, one extra architecture document and a "spike" that is mostly a nap with a shared doc.

Agile did not defeat Parkinson's Law. A two-week sprint is Parkinson's Law with a ceremonial burndown chart and a retrospective about why the burndown chart is flat.

**What to do with it:** make the box smaller than the task. A one-day spike that must end in a yes or no is a better brief than "investigate auth" with a fortnite in front of it. (Yes, fortnite. You know who I'm talking about.)

## 2. Hofstadter's Law 🔁

> [!QUOTE] It always takes longer than you expect, even when you take into account Hofstadter's Law.
> — Douglas Hofstadter, *Gödel, Escher, Bach* (1979)

Look at that sentence. It contains its own correction and still gets ignored. It's a README for a law: everybody opens it *after* the deadline has already been missed.

Estimation is where this law does stand-up comedy. We estimate in story points, which are Fibonacci numbers in a trench coat, so nobody can be held responsible for a number that looks like a date. We add a buffer. Then we add a buffer for the buffer. Then we "take into account Hofstadter's Law" — and we ship in March the thing we promised for January, and call the difference "scope creep".

Story points are not a unit of time. They're a unit of collective optimism with a sprint board attached.

> [!TIP] The only estimate that survives
> The one that ends in a range and names its biggest unknown. "Three to five days, assuming the vendor API behaves" can be wrong *honestly*. "Five days" is a wish with Jira formatting.

## 3. Hanlon's Razor 🪒

> [!QUOTE] Never attribute to malice that which is adequately explained by stupidity.
> — attributed to Robert J. Hanlon, 1980

Keep this razor in your pocket at all times. The pull request that renames your pristine `UserService` to `UserServiceV2New` was not an act of war. It was someone fighting a merge conflict at 18:40 on a Friday.

Every legacy codebase is a museum of good intentions at the wrong time: the caching layer added during an incident, the `try/catch` around everything, the field called `data2`. The person who wrote it wasn't trying to ruin your week. They were trying to ship, which is a faster way of ruining your week.

The corollary is important too: Hanlon's Razor does not cover the colleague who force-pushed to `main` during a release. That's not incompetence. That's a choice.

**What to do with it:** before typing "why on earth…" into a review comment, run `git blame` and look at the date. It was probably 2021. It was probably Friday. They were scared.

## 4. The Pareto Principle (80/20) 📊

The Pareto principle says that, for many outcomes, roughly **80% of the consequences come from 20% of the causes** — [Vilfredo Pareto's observation](https://en.wikipedia.org/wiki/Pareto_principle), later turned into a management slogan by Joseph Juran.

![A Pareto chart of late arrivals by reported cause: six blue bars in descending order from Traffic to Emergency, with an orange cumulative-percentage line rising to 100%](pareto-chart.png "A Pareto chart of late arrivals by reported cause. The bars are counts, the orange line is cumulative percentage. Image: Dense2013, CC BY-SA 4.0, via Wikimedia Commons.")

In software:

- **80% of your bugs** live in 20% of your files. You already know which files: the longest ones, with the fewest tests. They are always called `utils`.
- **80% of your sprint** goes to 20% of the tickets. And it is never the 20% anyone prioritised — it's the one labelled "small tweak".
- **80% of a feature's value** comes from 20% of its code. The other 80% is settings, error handling, a loading spinner and a tooltip.
- **80% of your CI minutes** go to one integration test that nobody can name. You're welcome for the science.

**What to do with it:** find your 20% and put tests around it. Then keep the other 80% from sharing a function with it.

## 5. The Peter Principle 📈

> [!QUOTE] People in a hierarchy tend to rise to a level of respective incompetence.
> — Laurence J. Peter, *The Peter Principle* (1969)

In engineering, the Peter Principle arrives in the form of a promotion. The best engineer on the team becomes the engineering manager. The team loses its best engineer and gains a manager whose calendar has 23 meetings called "Sync" and who is now expected to be excellent at a completely different job, with no training and no undo button.

Read an org chart with the Peter Principle in mind and it looks less like a hierarchy and more like a collection of people occupying the job they're least good at, managing the person one level better than them.

The fix is radical only to people who've never asked for it: let people be paid like managers without being forced to become one. Some people want to write code for forty years. Some people want to lead. Those are two different jobs. Promote for the job you need filled, not the job somebody was good at.

## 6. Hick's Law 🎛️

**Hick's Law** (with Ray Hyman's version of it) says the time it takes to make a decision grows **logarithmically** with the number of choices — [more options, slower decision](https://en.wikipedia.org/wiki/Hick%27s_law).

Software is Hick's Law with a scrollbar. Every added option has a cost, and the cost gets paid by whoever has to choose.

- Choosing a new file takes two seconds. Choosing a state management library takes a quarter, two committees and a blog post.
- The admin dropdown with 47 environments, 46 of which are broken, and one of which is `prod` at 17:00 on a Friday.
- The framework decision: 14 state managers, four CSS strategies, three bundlers, and one senior engineer who quietly wants to use what's already in the repo.
- Architecture review squaring the law: with twelve microservices, choosing which one to fix is logarithmic; arguing about it is exponential.

**Design corollary:** a settings screen with 40 toggles isn't "flexible". It's a hostage negotiation with a default. Good defaults are a feature; fewer choices are a better product.

## 7. Goodhart's Law 🎯

> [!QUOTE] When a measure becomes a target, it ceases to be a good measure.
> — Charles Goodhart (1975), in the phrasing made famous by anthropologist Marilyn Strathern

Software has metrics dashboards the way cathedrals have frescoes: expensive, impressive and mostly there for reassurance. And for every dashboard, Goodhart's Law has a crowbar.

- **Story points.** The moment velocity becomes a target, points inflate: 8 becomes 13, "we didn't estimate that part" becomes a ritual, and the team is suddenly faster without shipping more. Congratulations: the metric improved. The product did not.
- **Code coverage.** A test that asserts `expect(true).toBe(true)` counts towards coverage. The number goes up; the confidence stays exactly where it was.
- **Bug counts.** Set "zero open bugs" as a goal and watch bugs get reclassified as "feature requests" faster than the sun sets.
- **Lines of code**, the funniest one of all. Nobody has ever shipped a better product by adding more of it, and yet "developer productivity" dashboards still measure whether you typed a lot.

Goodhart's Law isn't saying metrics are useless. It's saying a metric is a smoke detector, not a fire brigade. Use it to spot problems, never as a target — and remember that the person being measured knows they're being measured.

## 8. The Dunning–Kruger Effect 🏔️

![A cartoon line chart plotting confidence against competence, with labels for Peak of Mount Stupid, Valley of Despair, Slope of Enlightenment and Plateau of Sustainability](dunning-kruger.png "The internet's favourite Dunning–Kruger chart — CC0 via Wikimedia Commons. It's a cartoon of the idea, not a figure from Kruger and Dunning's 1999 paper. Quoting it with total confidence would be a very Dunning–Kruger way to start.")

> [!INFO] The actual finding
> In [Kruger and Dunning's 1999 study](https://pubmed.ncbi.nlm.nih.gov/10626367/), people who did worst at a task overestimated their performance, and people who did best underestimated where they ranked. The "Mount Stupid" mountain range in the chart above came later, from the internet. ([Wikipedia](https://en.wikipedia.org/wiki/Dunning%E2%80%93Kruger_effect))

In development it plays out in real time:

- **Week one after a tutorial:** "we should rewrite this in Rust."
- **Week two, after the first production incident:** "why does the invoice number depend on the timezone?"
- **Week three:** "could someone explain this codebase to me?" Congratulations, you've reached the Valley of Despair. The coffee is better there.
- **Year three:** you know what you don't know, and you say "I don't know — let me check". That's not modesty; that's calibration.

The senior engineer's superpower is often just that sentence: *I don't know, let me check.* The Dunning–Kruger Effect is a very convenient law for explaining the confidence of other people. Funny how it never seems to apply upward.

## 9. Occam's Razor 🔪

**Occam's Razor**: when you need to choose between explanations, take the one with the fewest assumptions — *entities are not to be multiplied beyond necessity*, [attributed to William of Ockham](https://en.wikipedia.org/wiki/Occam%27s_razor). He lived in the 14th century and never had to debug a Kubernetes ingress.

In debugging, this is the law you break first and believe last. The bug is not caused by the compiler. It is not a cosmic ray flipping a bit. It is not the race condition you didn't know you had.

Check what changed. The simplest explanation is usually the config edit that went out an hour ago, the migration default nobody read, or the environment variable called `DEBUG` that is still set to `true`. It is almost always something dull: DNS, a cache, an environment variable, clock skew, or the one line in the deploy script that says `sleep(2)`.

`git bisect` is Occam's Razor with a command line: it points at the commit titled "fix", and the commit titled "fix" is where the bug is.

## 10. Chesterton's Fence 🚧

![A weathered wooden farm gate between post-and-rail fences along a grassy lane, with rolling green fields and a grey sky behind](chestertons-fence.jpg "A fence in rural Monmouthshire. You don't know why it's here. Do not remove it. Photo: Jaggery, Geograph Britain and Ireland, CC BY-SA 2.0, via Wikimedia Commons.")

> [!QUOTE] There exists in such a case a certain institution or law; let us say, for the sake of simplicity, a fence or gate erected across a road. The more modern type of reformer goes gaily up to it and says, "I don't see the use of this; let us clear it away." To which the more intelligent type of reformer will do well to answer: "If you don't see the use of it, I certainly won't let you clear it away. Go away and think."
> — G. K. Chesterton, *The Thing* (1929), via [Wikipedia](https://en.wikipedia.org/wiki/Chesterton%27s_fence)

This is the patron law of code review, and the only reason your legacy codebase has not yet collapsed into a single `npm run fix it` script.

In a long-lived codebase, the fences look like this:

- the line `if (account.id === 42)` that nobody can explain;
- the `await sleep(2000)` between two API calls that "isn't needed";
- the middleware ordering that nobody dares touch;
- the `# do not reorder these migrations` comment that everyone assumes is superstition.

They are all fences. Some are superstition. Some are the only thing standing between you and a duplicate charge, a regulatory report, or a 03:00 page. The difference is invisible until you remove one.

**The Chesterton method for developers:** run `git blame`, find the PR, read its description, find the issue. If there's no test and no comment, write the test that pins the current behaviour *before* you touch anything. And if you still can't tell what the fence is for, add a comment saying what you tried. "We tried removing this in December 2026 and something exploded" is also a comment.

A deletion is a hypothesis. Most cleanup pull requests are just hypotheses with better formatting.

## 11. Brooks's Law 👥

> [!QUOTE] Adding manpower to a late software project makes it later.
> — Fred Brooks, *The Mythical Man-Month* (1975)

The mechanism is simple: new people need context. Context comes from the people who are already behind. And every new person adds communication paths faster than they add output — n people have n(n−1)/2 ways to misunderstand each other, which is why your team chat has nine channels about the same deploy.

Nine people cannot make a baby in one month. Yet every quarter, a spreadsheet discovers this for the first time.

Every time a project slips, someone proposes "let's bring in more developers". It's a prayer with a timesheet.

Brooks didn't say extra people never help. He said that adding people to a *late* project makes it later: the task has to be divisible, the new hands have to be able to start without supervision, and there has to be time for them to learn. Adding a contractor in the final fortnight is none of those three things.

## The two I'm keeping

Epstein's advice at the end of the reel is to pick the one or two laws that fit the problem in front of you and keep them close.

Mine are **Hofstadter's Law** — not because it helps me estimate, but because it helps me forgive the estimate — and **Chesterton's Fence** — because the alternative is deleting a line and finding out why it was there at 02:00.

If you're a tech lead, add **Goodhart's Law** to that list. You're going to need it at the next quarterly metrics review.

If you're a junior developer, add **Dunning–Kruger**, and then ignore that sentence for about two years.

And if you're writing a pull request today: please explain your fence. Your future colleagues are only one `git blame` away.

## Sources and image credits

- Source reel: [David Epstein, "11 Laws of the Universe"](https://www.facebook.com/ByDavidEpstein/videos/1803625434263170/) (Facebook, December 2026).
- Each of the eleven laws links to its Wikipedia article inline; [Kruger & Dunning (1999), "Unskilled and unaware of it"](https://pubmed.ncbi.nlm.nih.gov/10626367/).
- Cover illustration: generated for this post with an image model (Krea 3).
- Pareto chart: *Pareto Chart Example* by Dense2013, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Pareto_Chart_Example.png), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Dunning–Kruger chart: *Dunning–Kruger Effect 01* by 忍者猫, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dunning%E2%80%93Kruger_Effect_01.svg), CC0 1.0.
- Chesterton's fence photo: Jaggery, [Geograph Britain and Ireland](https://commons.wikimedia.org/wiki/File:Wooden_gate_and_wooden_fence_in_rural_Monmouthshire_-_geograph.org.uk_-_7847746.jpg) via Wikimedia Commons, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).
