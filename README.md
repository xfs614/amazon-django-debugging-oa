# Amazon Django Debugging OA: What the AI Repo Round Actually Tests, How to Spend Your 60 Minutes, and Whether You Can Pass Without Knowing Django (Layer-by-Layer Debugging Checklist Inside)

The Django debugging round is the "AI-assisted repository task" in Amazon's new-format SDE Online Assessment. You get an existing Django project, a batch of failing tests, roughly 60 minutes, and a built-in AI assistant that helps less than the branding implies. Six bugs is the count most candidates report, and nearly all the work is fixing API errors in a full-stack codebase. Nobody asks you to write Django from scratch.

Below you'll find the full OA format, a debugging order candidates have used to clear all six tests, how to pick your framework, what the AI tool can and can't do, and what real score outcomes looked like for people who took it. If you came for prep tools, the plan overview right after this intro covers that.

> **Short on prep time?** The DSA half of this OA is classic pattern work: DP, two pointers, graphs, bit manipulation, and greedy + bit tricks have all shown up in recent candidate reports. AlgoMonster drills exactly that with a pattern-matching Flowchart, around 48 code templates, and timed Speedrun exercises. Pro Yearly was showing at **$99/year** (50% off) at the most recent check, and a free plan exists if you want to test the style first. 👉 [See AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans at a glance

Three access levels, and the differences are easy to summarize. The free plan is a trial of the pattern course. Pro Yearly is full access with a yearly renewal, and Pro Lifetime is the same content as a one-time payment.

| Plan | Price | What you get | Billing |  |
| --- | --- | --- | --- | --- |
| Free | $0 | Limited lessons and trial access | n/a | [Try the free plan](https://algo.monster/subscribe?fpr=li69) |
| Pro Yearly | $99/year at the latest check (shown at 50% off) | Foundation course, Flowchart, ~48 templates, 300 curated problems, Speedrun drills, Low-Level Design course, AI coding interview practice, AI toolkit, Discord | Yearly renewal; no monthly plan | [Activate Pro Yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | $459 one-time | Everything in Pro Yearly, plus free future updates | One-time payment | [Get Pro Lifetime](https://algo.monster/subscribe?fpr=li69) |

Three billing details worth knowing before you click. There's no monthly plan, so full access means paying for at least a year up front. AlgoMonster's own blog has listed Pro Yearly at $119 while its pricing page showed $99, and prices move with sales, so treat any number here as that day's price. Reviewers who checked the terms pages in October 2026 found no published refund policy, users have reported unexpected yearly renewals, and refund requests to support@algo.monster have succeeded for some buyers and gone unanswered for others. If you buy Pro Yearly, set a calendar reminder before the renewal date.

## What the new Amazon SDE OA looks like

Two structures circulate in recent candidate reports, and both feature the repo task prominently:

| Reported structure | Sections |
| --- | --- |
| Version A (most posts) | 100-minute coding challenge: 1 DSA question + 1 AI-assisted repository task, then a 45-minute Work Simulation, then a 6-minute Work Style Survey |
| Version B (September 2026 report) | 40-minute coding question, then a 60-minute Django debug round, then a work style assessment against the Leadership Principles, then a 5-minute personality test |

These are candidate reports rather than official documentation, and your invitation email states your actual structure. Read it before test day so the timers don't surprise you.

## What the Django debug round actually is

You open an existing Django project in an environment that looks a lot like VS Code. Tests are failing, and your job is to make them pass. One candidate put it plainly: "You are not asked to write Django from scratch." Most descriptions agree the work is debugging API errors in a full-stack codebase, though one candidate described it as mostly reading existing code and adding a small feature. Either way, the skill being tested is navigating unfamiliar code, not building something new.

Details that hold across reports:

- **Six bugs or six failing test cases.** Multiple candidates mention this count independently.
- **A live UI on the right side of the screen.** You can click through the app and reproduce each bug, which is usually faster than reading code alone.
- **No browser inspect tools.** Candidates looked and couldn't find them. You work with logs, code flow, test output, and page behavior.
- **A concrete domain.** One widely shared breakdown used a movie catalog app, with filters over genre, director, and writer fields plus rating and year edge cases.

## A debugging order that works: Test → URL → View → QuerySet/Model → Response

The most useful advice for this round: don't watch a test fail and start editing random functions. Work down the request path instead, and group failures by endpoint before touching anything, because several failing tests often trace back to one root cause.

A candidate who broke down their approach recommends checking, in order:

1. Whether `urls.py` routes to the correct handler
2. Whether the view reads the query parameters the right way
3. Whether any filter condition is missing
4. Whether the ORM query matches the model fields
5. Once the result count is right, whether sorting and tie-breakers are correct
6. If you hit a 500, follow the traceback to the layer that blew up
7. Whether things still work when there's no query and only a filter
8. How edge cases like rating or year are handled
9. How filtering on genre, director, or writer fields behaves
10. What order the final results come back in

This order works because it matches how a Django request actually flows. A URL misroute breaks every test on that endpoint, and no amount of view editing will fix it. Fix the layer the failure lives in, run the tests, move on.

## The bugs that keep showing up

One candidate who worked through the round listed these fixes: wrong method signature, wrong exception type, wrong field names, logic implemented in the wrong layer, the wrong repository method called, and code relying on the current time instead of the test data. Another added the low-tech end of the spectrum: a missing backslash in a URL, or a missing null check.

Notice what that list has in common. None of it requires deep Django mastery. It requires reading carefully, because the test cases tell you most of what you need: the expected behavior, the exception type, the response message, sometimes even the shape of the method being tested. One candidate's summary: "The test cases give you half the solution." Read failures like clues rather than annoyances.

## Choosing your framework when you can't change it later

At the start of the test you pick your stack, and the choice locks. Candidates report Django, Spring Boot, and Node.js as the options. The advice from people who've taken it: choose the stack you debug fastest in, and make that call before the clock starts. Django keeps you in Python, which matters if you do your DSA in C++ or Java and don't want to context-switch mid-test. Spring Boot is there if Java is your home turf.

If you've never touched Django, the repo round is the part that trips candidates who only prepped algorithms. But never having used Django and failing this round are different problems. Candidates who cleared it describe the same behavior: read the prompt and README properly, run the tests, trace the URL → view → model path, fix, re-run. One candidate who barely used the AI said the goal is passing test cases, not understanding the whole codebase. Time-box your reading; the tests are the specification.

## The built-in AI is a weak assistant, not a solver

One candidate's verdict: "It's kinda dumb if you expect it to solve the problem for you." It won't write the correct fix. What it does help with: syntax, parsing error messages, understanding what a failing test means, and narrowing where the issue lives. Treat it as "a weak debugging assistant, not a coding god."

Two data points on how much it matters. One candidate passed while using the AI for only two small changes and said they don't think using it is a requirement. Another called it "kneecapped beyond usefulness" but noted the round went smoothly anyway, because they arrived already familiar with how APIs are structured in a full-stack Django project. The AI is a convenience. The prep is knowing the request path.

## Work Simulation and the Work Style Survey

The Work Simulation comes in two flavors across reports. One version gives you three scenarios and asks whether each option is less or more effective. Another hands you fake emails and asks you to rate five or six candidate replies on a scale of 1 to 5. The preparation consensus is the same for both: read Amazon's Leadership Principles and answer against them consistently. One candidate put it as "lead on those principles like it came from the Bible," while another added a caution: don't try to game it, just pick what a principle-driven employee would pick and stay consistent.

The 5-minute personality test at the end has no right answers. Candidates who did well on it say the only goal is consistency with your own earlier responses.

## Proctoring rules and a pre-test checklist

Camera reports conflict. One candidate said the camera wasn't on for them. Others describe a proctored session: full-screen mode, a single screen only (one monitor or the laptop screen), verification before the test starts, and quitting all apps first, with WhatsApp on Mac called out by name. A third answer to the same camera question was simply "On!!" The safe assumption is that it could be on, so prepare as if it will be.

One cautionary tale worth internalizing: a candidate was reading the coding question when their laptop's auto-lock kicked in, triggering a "do not move away from the test window" warning. Nothing was lost, but the stress was avoidable.

Before your test:

- Disable sleep and auto-lock on the machine you'll use
- Quit background apps, especially messaging
- Set up a single-screen environment in case proctoring is enforced
- Take the official practice test. One candidate's entire review of this advice: "Take the practice test. Seriously." The environment, tabs, and test runner all take time to learn, and learning them live burns minutes you'll want
- Decide your framework before the clock starts

Budget time conservatively. Scanning files, getting comfortable, and reproducing bugs all took longer than candidates expected, and one who picked Django finished all six fixes with 20 seconds left on the clock.

## What real scores did, and didn't, lead to

Everything in this section is candidate-reported, not official Amazon policy, but the pattern is useful. A candidate who scored 0/15 on the DSA question (a round robin allocation problem) got recruiter contact about two hours later. Another ended at 2/15 after timing out, having cleared all six repo bugs with 20 seconds to spare. Scores of 12/15 DSA + 6/6 and 15/15 DSA + 2/6 both appear in the same threads, and a candidate with a perfect DSA score but only 1/6 repo bugs fixed wasn't sure they'd advance. On the positive side, a candidate who drew a dutch flag question plus the Django repo task reported a follow-up email scheduling four rounds of interviews.

Two caveats cut both ways. Several strong scorers reported weeks of silence, and the 0/15 candidate later said they were routed into a general pipeline and then ghosted, with a recruiter reportedly saying teams weren't actively hiring for the listed level and the OA was partly about building a candidate pool. Scores still matter. The bar just isn't publicly defined, a weak DSA score hasn't always been fatal, and self-rejecting before the recruiter replies helps nobody.

## How to prepare, and where a pattern course fits

Two different skill sets are being tested, so prepare them separately.

**DSA under a timer.** Reported topics include DP, two-pointer sliding window, graphs + binary search, bitmasking, greedy + bit manipulation, dutch flag partitioning, and round robin allocation. Difficulty ranged from "medium leaning easy" to hard, and the consensus is to drill common medium patterns rather than chase exact questions. This is where a structured course earns its keep. AlgoMonster's approach is pattern-first: a Flowchart that maps an unfamiliar problem to its pattern, about 48 reusable templates, 300 curated problems chosen to teach those patterns, and Speedrun drills that check whether a pattern actually stuck. It also includes AI coding interview practice and a Low-Level Design course for the non-algorithm rounds creeping into processes like this one. One honest limit: nothing I verified shows Django repo-debugging drills in its catalog, so don't buy it expecting that. For the repo round, the official practice test plus any real codebase you can trace a failing test through will do more. 👉 [Check what AlgoMonster's courses currently include](https://algo.monster/special-offer?fpr=li69)

**Which plan fits which reader.** If your test date is close and your pattern recall is rusty, Pro Yearly at the current price covers a single job hunt comfortably. Pro Lifetime only pays off if you expect to prep across several hiring cycles, since it breaks even against Yearly somewhere in year four or five depending on the sale price. And if you're unsure whether the template-and-flowchart style suits you, the free plan answers that in an evening at no cost. 👉 [Compare the plans on AlgoMonster's pricing page](https://algo.monster/subscribe?fpr=li69)

## FAQ

**Is the camera on during the Amazon OA?**
Reports conflict. Some candidates said no camera; others describe a proctored session with full-screen mode, single-screen enforcement, and pre-test verification. Assume it might be on.

**How many bugs are in the Django debugging round?**
Six bugs or six failing test cases is the most commonly reported count.

**Can I switch frameworks after the test starts?**
No. You choose Django, Spring Boot, or Node at the start, and the choice locks for the whole round.

**Do I have to use the AI assistant to pass the repo round?**
No. One candidate passed while using it for two minor changes and said they don't consider it a requirement. Its realistic role is helping you read errors and narrow down locations.

**I think I failed the DSA question. Is the OA over?**
Not automatically. A candidate reporting 0/15 got recruiter contact within about two hours, though other strong scorers reported weeks of silence. Outcomes vary; wait for the recruiter rather than assuming the worst.

**Does AlgoMonster include Django repo-round practice?**
Not that verified sources show. Its strength is DSA pattern training, templates, and timed drills, plus AI coding interview practice. For repo-round skills, use Amazon's official practice test and practice tracing failing tests in real codebases.

## Before you book the test

Three decisions shape most of this OA: the framework you lock in at the start (pick the one you debug fastest, even if it's the boring choice), the hour you spend on the repo round (follow the request path and read the tests like a spec), and the pattern fluency you bring to the DSA question. If you want structured reps on that last one before your date, 👉 [AlgoMonster's current plans and pricing are here](https://algo.monster/subscribe?fpr=li69). Take the practice test, fix your lock-screen settings, and don't count yourself out because of one ugly question.
