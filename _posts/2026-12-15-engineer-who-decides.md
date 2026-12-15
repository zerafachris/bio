---
title: "Nobody Will Pay You to Write Code. They'll Pay You to Be Right."
tags:
   - AI
   - Agentic Coding
   - Engineering Leadership
   - Careers
   - Technology Strategy
   - Future of Work
toc: true
header:
   og_image: https://zerafachris.github.io/bio/assets/images/zero-cost-code-5-infographic-1of3.png
excerpt: "When an agent writes the marginal line of code, the scarce skill is deciding what is correct and answering for it. Four skills that gain value, what they look like for juniors and for leaders, and how to rebuild the ladder that used to train engineers."
---

*Zero-Cost Code, part 5 of 7. The cost of writing software has gone to near zero. Everything around it just got more expensive. Parts 1 to 4 covered ownership, judgment, the software factory and decision latency, and measurement. This part covers the people.*

In March 2025 I wrote that software engineers faced an identity crisis: builders or overseers.[^1] Twenty-one months later the question has an answer for most of the industry. In April 2026, Sundar Pichai said 75% of Google's new code is AI-generated, up from 25% in 2024, with engineers supervising autonomous agent teams rather than prompting them.[^2]

The marginal line of code is already machine-written. The marginal decision isn't.

## What leaders will stop looking at

You may have heard that future tech leaders won't care about code quality. I'd put it differently. They'll stop inspecting it themselves, and they'll pay for the thing that guarantees it.

What drops in value: language fluency, raw output, the number of pull requests with your name on them, style debates a linter can settle.

What rises: verification and accountability. The engineer who can say "this is correct, here's how I know, and I'll answer for it" becomes the scarce one. In part 2 I described the gate I hold on my own platform: reconcile output to source, state the grain of every join, explain the model with the agent switched off. That gate is a skill, and it's the skill the market will price.

<figure>
	<a href="/bio/assets/images/zero-cost-code-5-infographic-1of3.png"><img src="/bio/assets/images/zero-cost-code-5-infographic-1of3.png"></a>
	<figcaption>What stops being rewarded, and what starts being paid for.</figcaption>
</figure>

Code quality still matters in one way people miss. Agents read your codebase too. The Pragmatic Engineer's survey of more than 900 engineers found that teams with strong guardrails, documentation and clean code gained the most from AI; one staff engineer called AI "an amplifier, not a fixer."[^3] A messy codebase makes agents worse. The audience for clean code has changed. The need hasn't.

## The broken ladder

The uncomfortable part is about juniors.

Stanford researchers using ADP payroll data now put employment for 22 to 25 year olds in the most AI-exposed occupations about 19% below where it would be had it kept pace with similarly aged workers in less exposed jobs. By the same measure the gap was 15% a year ago. Experienced workers show no comparable gap, and the adjustment appears to come through reduced hiring of young workers, not more layoffs.[^4] The authors are careful. These are descriptive patterns, not causal estimates, the gap shrinks when education is controlled for, and they find no widespread, economy-wide job displacement. But the shape is hard to ignore.

The Pragmatic Engineer survey shows the mechanism from inside teams. Senior engineers now automate the tasks they used to delegate to juniors and contractors. Directors report juniors among the top token spenders, often with the least to show for it.[^3] One principal engineer put it this way: "I no longer have to delegate work by writing a very long document and briefing a junior engineer."

The work juniors learned on is disappearing, and nobody planned that. If the industry stops training juniors, it eventually runs out of seniors, and seniors are the people standing at the gate.

The revised Stanford study adds a clue about what survives. The declines are concentrated in occupations that rely on codified knowledge, the kind you can learn from textbooks and written procedures. Employment among experienced workers has risen in occupations that rely on tacit knowledge, the kind built through practice, mentorship and repeated exposure to real situations.[^4] I read that as an argument for where juniors should start: tacit knowledge of a system gets built by checking its numbers, not by typing boilerplate.

So change what juniors start on. Put them on verification first: reviewing agent output against source, writing the contract tests, reconciling numbers, running the incident review. That work teaches the system faster than writing boilerplate ever did, and it's the work the company most needs done.

<figure>
	<a href="/bio/assets/images/zero-cost-code-5-infographic-2of3.png"><img src="/bio/assets/images/zero-cost-code-5-infographic-2of3.png"></a>
	<figcaption>The gap for young workers in AI-exposed jobs, and a first-months path built on verification.</figcaption>
</figure>

## Four skills that appreciate

**Problem definition.** Agents build what you ask. Most expensive failures start with the wrong ask: an ambiguous requirement, an unstated constraint, a metric defined two ways. Writing a specification an agent can't misread is now a senior skill. You can measure it. On the part 3 thread, Peter A. gave me the cleanest definition I've seen: a requirement counts as returned when, after review starts, it goes back to its author because a reviewer can't write a test against it, it conflicts with a risk control, or it hides a decision someone else should make. Pure wording fixes don't count. Returns per requirement reviewed is a rate you can compare across sprints, and it says more about the quality of the problem definition than build time does. It goes into the next version of the [Sprint Ledger Spec](/bio/sprint-ledger-spec/) from part 4.

**Invariant thinking.** Every system has things that must stay true. Money never rounds. A rollback stays negative. A row means one thing at one grain. An idempotent job gives the same answer twice. Engineers who think in invariants catch the errors that compile, pass tests and complete on schedule.

**Verification design.** Somebody has to build the gates: the lints, contract tests, evals and reconciliation checks that catch an agent's confident mistake before a person has to. That's engineering work with a long half-life, because every new agent you adopt runs through it.

**Commercial translation.** Explaining what a change does to revenue, risk or cost, to someone who will never read the diff. This used to be a manager's skill. When one engineer plus agents carries a team's scope, it becomes everyone's.

<figure>
	<a href="/bio/assets/images/zero-cost-code-5-infographic-3of3.png"><img src="/bio/assets/images/zero-cost-code-5-infographic-3of3.png"></a>
	<figcaption>The same four skills, for a junior starting out and for the leader who answers for the team.</figcaption>
</figure>

## Human-in-the-loop is a job design

"Human in the loop" usually means a person somewhere approves something. That's a slogan. A job design answers three questions: where in the flow the human sits, what evidence they demand before saying yes, and what they refuse to merge.

Kent Beck draws the line between "augmented coding" and "vibe coding." In augmented coding you keep the discipline (tests, design, clean code) and let the AI do the typing. In vibe coding you stop caring what the code looks like as long as it seems to work.[^5] That split is a career fork. One side ends in judgment. The other ends in being the agent's typist.

## A 12-month plan

If I were an engineer setting up for the next decade, I'd do this in the next twelve months.

1. Own one verification surface end to end: a contract-test suite, a reconciliation job, an eval harness. Be the person who knows when it's lying.
2. Write the context, not just the code. Build and maintain the skills, conventions and domain notes your agents read. Part 2 covered why: when Spider 2.0 moved from classic text-to-SQL to real enterprise warehouses, the best model of its day fell from 86.6% to 10.1%.[^6] Your context is the difference between those two worlds.
3. Write decision records. One page per meaningful decision: options, trade-offs, what you chose and why. It trains the judgment and leaves a record of why the system is the way it is.
4. Learn to read a P&L. Know which line your system moves.
5. Sit in one incident review a month, even when it isn't yours.
6. Teach one junior to verify. It's the fastest way to find out whether you understand the system.

## Where I might be wrong

**Some domains keep hand-written code longer.** Kernels, cryptography, firmware and high-frequency systems have tighter tolerances and thinner training data. The shift will be slower there.

**The pendulum might swing.** One engineering lead at a company of more than 10,000 people told the Pragmatic Engineer survey that, after costly production incidents, their employer had rolled back some of its AI tools.[^3] A few high-profile failures could slow adoption for years.

**The junior picture is contested.** Stanford's own authors say this is one study, not definitive evidence, and the estimates are more sensitive to specification choices than the first version was. Juniors may also adapt faster than I think: the first generation to start their careers with AI may find routes into seniority none of us have tried yet. I'd be glad to be wrong about this one.

## The question

For engineers: which of the four skills would your last manager say you're best at, and which would they say you avoid?

For leaders: what does a junior on your team do in their first month, and does it teach them to decide?

[^1]: [Christopher Zerafa, *The Identity Crisis of Modern Software Engineers: Builders or Overseers?*, March 2025](https://zerafachris.github.io/bio/dev-identity-dilemma/).
[^2]: [Semafor, *Google CEO says 75% of company's new code is AI-generated*, April 2026](https://www.semafor.com/article/04/24/2026/google-ceo-says-75-of-companys-new-code-is-ai-generated).
[^3]: [Gergely Orosz, *AI's impact on software engineers in 2026: key trends, part 2*, The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/ai-impact-on-software-engineers-part-2).
[^4]: [Brynjolfsson, Chandar and Chen, *Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence*, Stanford Digital Economy Lab, revised August 2026](https://digitaleconomy.stanford.edu/news/canariesaug26/) (figures through June 2026).
[^5]: [Kent Beck, *Augmented Coding: Beyond the Vibes*](https://www.kentbeck.com/summaries/augmented-coding-beyond-the-vibes/).
[^6]: [*Spider 2.0*](https://spider2-sql.github.io/) enterprise text-to-SQL benchmark ([paper](https://arxiv.org/abs/2411.07763)): GPT-4o scored 86.6% on the classic benchmark and 10.1% on enterprise warehouses. Discussed in [part 2](https://zerafachris.github.io/bio/one-engineer-plus-agents/).
