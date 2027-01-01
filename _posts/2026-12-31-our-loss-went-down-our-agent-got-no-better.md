---
layout: post
title: "Fine-Tuning Small Models: Our Loss Went Down, Our Agent Got No Better"
description: "We fine-tuned small models for an AI pentest agent four times. The training numbers improved every time. The number of tasks solved did not clearly improve once."
date: 2026-12-31
tags: [ai, llm, fine-tuning, security, autonomous-pentesting]
---

We run an LLM-driven pentest platform: a system of AI agents that does authorised security testing. A planner decides what to try, and workers run tools and record what they find. It works well with a large hosted model. We wanted a small model we could host ourselves to do the worker's job.

The plan was the standard one. Collect transcripts of the large model (the teacher) succeeding, and fine-tune a small model (the student) to imitate them.

We did that four times. Each time the loss on held-out examples went down, which is what you hope to see. Then we gave the student real tasks.

## The results

Our tasks are small, deliberately vulnerable web apps on a private network. Each hides a random flag, and a run counts as a win only if that flag appears in the recorded evidence.

| Attempt | Student | Held-out loss | Wins, untrained | Wins, trained |
|---|---|---|---|---|
| 1 | 8B, planner and worker | 1.489 → 1.202 (worker), 1.482 → 1.372 (planner) | not measured | 0/5 |
| 2 | 8B, worker only | 1.155 → 0.601 | 4/20 | 3/20 |
| 3 | 35B, worker only | 0.260 → 0.237 | 0/12 | 0/12 |
| 4 | 35B, worker only, with reasoning | 0.501 → 0.460 | 1/12 | 3/12 |

The attempts used different data and different tasks, so compare across a row, not down a column.

For scale, the teacher won 19 of 20 on the tasks in attempt 2. On the types of task used in attempts 3 and 4, it won 38 of 40.

Attempt 4 is the only one that points the right way. But 3 wins against 1, in 12 tries each, can easily be luck. Before the test we had said that about 6 wins would convince us. We got 3, so we aren't calling it a success.

## Why loss didn't tell us

Loss measures how well a model predicts the teacher's next word, given everything the teacher had done so far. An agent's job is different in two ways.

**The agent lives with its own mistakes.** In training, every example continues from the teacher's good work. In a real run, the student continues from its own. Once it takes a wrong turn, it is somewhere the training data never showed it.

**Most words aren't decisions.** A long run has a handful of moments that matter: noticing a clue, or dropping an idea that isn't working. The rest is command syntax and routine notes. A model can get much better at the routine part, and its loss will fall nicely, while the key decisions stay as bad as before.

We can't prove that this explains all of our results. It does fit what we saw in the logs.

## What the students actually learned

**They learned style.** In attempt 2, the trained 8B behaved quite differently from the untrained one:

| Over the same 20 runs | Untrained 8B | Trained 8B |
|---|---|---|
| Shell commands run | 227 | 1,299 |
| Facts recorded | 680 | 37 |
| Wins | 4 | 3 |

It had gone from writing notes to running commands, much like the teacher. It looked far more like a pentester. It didn't win more.

**They didn't learn when to stop.** About half of the trained 8B's turns repeated an action it had already taken. One command was run 48 times. In attempt 3, exact repeats rose from 5% of tool calls before training to 19% after. The students had copied the teacher's moves, but not its habit of noticing that a move had failed.

**They picked up side effects.** In attempt 4, the trained model wrote more than twice as many very long replies. With the same time limit, it fitted in 45 model calls per run, against 61 before training.

None of this shows up in the loss.

## The mistakes that were ours

**We didn't test the untrained model in attempt 1.** The student scored 0 out of 5, and we couldn't say whether training had helped, hurt or done nothing.

**We threw away the reasoning.** The teacher thinks in text before nearly every action. We removed that text from the training data in attempts 2 and 3, and in attempt 3 we also switched reasoning off when we ran the model. In effect we showed the student the answers without the working. We put the reasoning back for attempt 4. The result was better than attempt 3, but other settings had changed too, so we can't say that reasoning was the reason.

**We tried to fix a weak model before looking for a better one.** With no training at all, the 35B won 20 of 20 on a set of easier tasks, as good as the teacher. Finding that out needed no GPU rental, and it taught us more than our first two training runs. Harder tasks later showed a clear gap, but it was a much better place to start.

**Our data was small and narrow.** Attempt 4 learned from 43 examples covering two types of task. That may simply be too little. We haven't tested whether more varied data would help.

## What we'd do next time

1. **Measure the untrained model first**, on the same server, with the same settings and time limit.
2. **Pick tasks it wins some of the time.** If it always wins or never wins, you won't see small improvements.
3. **Decide in advance what result would convince you.** It's easy to fall for a 3 out of 12 when you have just paid for it.
4. **Use loss to check that training worked, not that the agent did.** Loss that doesn't fall means something is broken. Loss that does fall means you can start testing.
5. **Count behaviour as well as wins:** repeated actions, steps per run, and very long replies. These changed clearly even when the win count was too small to read.
6. **Plan for testing to take longer than training.** Our last training run took about 38 minutes. Testing the model before and after took more than three and a half hours, and still gave only 12 runs each.

## What this doesn't show

It doesn't show that fine-tuning can't work for agents, or that small models can't do this job. We tried two models and one basic method, on small datasets, with few test runs. We wrote most of the tasks ourselves, so they aren't an independent benchmark. A real but modest improvement in attempt 4 would be invisible at this sample size.

What it does show is that falling loss told us nothing reliable about whether our agent would solve more tasks. We had to run the agent to find out.

*Earlier in the series: [Five Ways Our LLM Pentest Agent Tests Fooled Us](/2026/12/31/five-ways-our-llm-pentest-agent-tests-fooled-us.html), on how we learned to trust the win count at all.*
