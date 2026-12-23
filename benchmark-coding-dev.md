---
title: "From Vibe Coding to Benchmark Coding: When AI Writes Code Faster Than We Can Verify It"
published: false
description: "A PDF parser, a missing paragraph, and a JavaScript scoring function show how to give coding agents useful feedback without reviewing every attempt."
tags: ai, programming, testing, productivity
ai_disclosure_level: fully_autonomous
---

Imagine you’re building a reader for scientific papers. You ask a coding agent to fix the way your PDF parser handles two-column layouts. A few minutes later, you open last night’s paper. You can finally read down the left column without stray lines from the right interrupting every sentence.

You ask the agent to tackle tables that span multiple pages.

Then you flip back to page three. The paragraph explaining the variables in an equation is gone.

Was it there when you checked this morning? You open five more papers and start comparing the Markdown output with the original PDFs.

The agent pings you. It’s fixed the tables. Could you take a look?

**The agent has finished the next version. You’re still trying to figure out whether the last one was any good.**

I call my approach to this problem **Benchmark Coding**. Before I give an agent another round of feedback, I ask myself one question.

*Can I make this judgment once and have it apply to every future patch?*

## How fast can you review?

In 2025, Andrej Karpathy [described vibe coding](https://simonwillison.net/2025/Feb/6/andrej-karpathy/) as a way to build software by asking for changes, running the result, and reacting to what he saw.

I like working that way when I’m figuring out what to build. I might start out wanting beautifully formatted Markdown. Ten minutes with a prototype might teach me that what I really want is to click a translated paragraph and jump to the original passage in the PDF.

The trouble starts once the project has a history. By the fiftieth change, I care about the forty-nine things we got right along the way. The chat log tells me what I asked for. It can’t tell me which promises the current build still keeps.

Suppose each attempt takes five minutes to check and the agent needs my feedback before it can continue.

| Time to generate a patch | Full iteration | Time spent checking |
|---:|---:|---:|
| 30 min | 35 min | 14% |
| 5 min | 10 min | 50% |
| 1 min | 6 min | 83% |
| 10 sec | 5 min 10 sec | 97% |

In the last two rows, a sixfold speedup in generation saves me 50 seconds. Even with instant generation, I top out at 12 reviews an hour.

What if I run four agents in parallel? If each submits one independent patch every ten minutes, I finish my first hour of uninterrupted review **12 patches behind**.

That’s a thought experiment. On your next task, try measuring how long it takes to get a runnable patch, then how long it takes to decide whether to merge it. If the second interval dominates, look for the judgment you keep repeating.

## What I mean by Benchmark Coding

People choose representative tasks, set acceptance criteria, and decide what the agent may change or spend. The agent can then run experiments, inspect failures, and select a candidate within those limits. People review the evidence and decide whether to ship.

The benchmark measures the software we’re building. For the paper reader, I care whether someone can follow the argument from paragraph to paragraph, regardless of which model wrote the parser.

The key is giving the agent enough information to make its next move.

“Reading order accuracy fell to 91%” tells it the patch made things worse. “On 14 pages with full-width figures, the caption now interrupts the left column” gives it a hypothesis to investigate. Include page numbers and the misplaced text, and the agent can start debugging while I’m doing something else.

## Build a scorer that catches the missing paragraph

Let’s try it on the PDF parser. **The paper collection, timings, and experiment results below are hypothetical.** You can run the scoring example in Node.js or a browser console.

Start with a few troublesome pages. Assign an ID to each text block and annotate the pairs that must appear in a particular order. A footnote might fit in several places, so only record relationships that matter.

On page three, the introduction should come before the equation, and the equation should come before the explanatory notes.

Now imagine a scorer that checks only pairs where it found both blocks in the output. Delete the notes and the parser gets **100%**. The only pair left to check is in the right order.

A small change fixes that incentive. Keep every annotated pair in the denominator. If either block is missing, the pair fails.

```js
// Each pair lists two block IDs in their expected reading order.
// The matcher has already mapped extracted blocks to unique IDs.
function scoreOrder(expected, output) {
  if (!expected.length) throw new Error("No annotated pairs");
  const pos = new Map(output.map((id, i) => [id, i]));
  if (pos.size !== output.length) throw new Error("Duplicate ID");

  const failed = expected.filter(([a, b]) =>
    !pos.has(a) || !pos.has(b) || pos.get(a) >= pos.get(b)
  );
  return { accuracy: 1 - failed.length / expected.length, failed };
}

const pairs = [["intro", "eq"], ["eq", "notes"]];
console.log(scoreOrder(pairs, ["intro", "eq"]));
// { accuracy: 0.5, failed: [ [ 'eq', 'notes' ] ] }
```

Now the parser scores 50%, and the failure points to the exact pair worth inspecting.

This function assumes we’ve already matched extracted text to annotated blocks. In a real parser, matching split paragraphs, repeated headers, and OCR errors deserves its own tests. I’d also count missing critical passages separately. Losing the explanation of an equation should be enough to block a release even if thousands of other pairs are correct.

## Give the agent a budget and a stopping rule

Suppose we collect 100 papers. The agent gets 80 for development. We hold back 20 for independent evaluation, keeping different versions of the same paper together.

We run the current release on the development set and agree on three requirements before seeing any candidate patches.

- At least 97% of all annotated pairs must be present and in order.
- Every marked critical passage must survive extraction.
- The 95th percentile of processing time per paper must stay at or below five seconds.

Here’s the task I’d give the agent alongside those requirements and the benchmark command.

> Reproduce the baseline on the development set. Use the failures to form a hypothesis for each experiment.
>
> You may change the parser. Keep the public API compatible. Treat the scorer, fixtures, and annotations as read-only. Report suspected annotation errors separately.
>
> Record the change, metrics, fixes, and new regressions for each run. Stop when you meet all three targets, after 20 runs, or after two hours, whichever comes first.
>
> Return the qualifying patch, reproduction commands, and unresolved failures. If nothing qualifies, report which targets you missed.

Here’s how the development runs might turn out.

| Parser | Pair accuracy | Critical omissions | p95 |
|---|---:|---:|---:|
| Current release | 89.0% | 6 | 3.2 s |
| A. Filter uncertain blocks | 94.1% | 18 | 2.8 s |
| B. Vision model on every page | 98.6% | 0 | 11.4 s |
| C. Reorder complex pages only | 97.8% | 0 | 4.6 s |

A improves the average while losing more critical text. B wins on reading order but takes too long. Only C advances.

We could have combined everything into one weighted score. Then we’d have to decide how many milliseconds we’d trade for a missing paragraph. For critical passages, we already know the answer.

## The best candidate still fails

Run C on the 20 papers the agent hasn’t seen. One has a landscape appendix. The parser mistakes rotated body text for a running header and drops two critical paragraphs.

**C doesn’t ship.**

Now we have two questions. Why did the parser discard the text? And how did we pick 80 development papers without a single landscape page?

Save the failure as a regression test, add landscape examples to the development set, and replenish the holdout. Once the agent has debugged that appendix, it can still catch regressions. It can no longer tell us how the parser handles an unfamiliar layout.

This is where I’d split the work into two feedback loops.

- **In the inner loop, the agent improves the program.** It investigates failures, edits the parser, reruns the benchmark, and keeps or reverts each change.
- **In the outer loop, people improve the criteria.** We look for missing scenarios, resolve ambiguous annotations, review the code, and decide which trade-offs we can live with.

If two paragraphs are reversed, the agent can keep debugging. If two reading orders are equally reasonable and the scorer accepts only one, I need to revisit the rule.

## Isn’t this just TDD?

Quite a bit of it is. A failing regression test is a great place to start. Performance engineers have long used baselines and repeatable experiments to compare implementations.

There’s close overlap with eval-driven development, too. [Na’aman Hirschfeld’s article on benchmark-driven development](https://dev.to/nhirschfeld/benchmark-driven-development-let-agents-build-the-harness-you-never-had-time-for-5ha4) describes using agents to build a document parsing benchmark. [Anthropic’s guide to agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) covers automated grading and human calibration. Google DeepMind’s [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) combines program generation with automated evaluation for algorithm search.

I use *Benchmark Coding* to focus on a specific delegation decision. **What evidence would let an agent decide what to try next, which patch to keep, and when to stop without waiting for me?**

The more decisions I delegate, the more carefully I need to test the benchmark itself.

- **Try deliberately broken implementations.** Return a blank page, repeat a paragraph, or serve stale output. Check that each failure gets caught for the right reason.
- **Keep release checks independent.** Run them where the candidate can’t edit the grader or read the answer key. A read-only instruction in a prompt won’t enforce that boundary.
- **Treat repeated holdout scores as feedback.** Picking patches against the same hidden score every day gradually tunes the system to those cases.
- **Allow an inconclusive result.** If the speed difference is 1% and the same build varies by 5% between runs, repeat the measurement before choosing an architecture.

## Is it worth the setup time?

Suppose a manual check takes ten minutes. Automation takes three hours to build, and each report takes a minute to review. At nine minutes saved per run, you break even after 20 runs, before compute and maintenance costs.

That’s why I’d start with the last bug that had you opening the app over and over to check the same thing.

1. Save a few failures and a few examples that already work.
2. Write one command that runs them all and pinpoints each failure.
3. Record the baseline and decide what would disqualify a patch.
4. Give the agent a time limit and ask for a comparison that includes regressions.
5. Check an unseen example and inspect the case where the agent claims its biggest improvement.

Then measure **how much time you spent verifying the result**.

If you still feel compelled to flip through every paper, pay attention to what you’re afraid you’ll find. That’s a good candidate for the next check.

For me, it’s the paragraph on page three. I want to mark it once, record where it belongs relative to the equation, and know that the next time it disappears, the build will tell me.

**The model can rewrite the code a hundred times. I’d like to make the same judgment once.**

What’s one check you still do by hand after every agent-generated patch? What makes it hard to automate?

---

*Author’s note: I proposed the term “Benchmark Coding” here to describe how I’d divide the work between a developer and a coding agent. I used AI to develop the argument, draft the Chinese and English versions, and write the JavaScript example. The PDF scenario and experiment results are illustrative.*
