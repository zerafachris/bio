---
title: "The Pull Request Is the Easy Part. The Perimeter Is the Product."
tags:
   - AI
   - Agentic Coding
   - Open Source
   - Security
   - Sandboxing
   - Podman
   - Developer Tools
   - Technology Strategy
toc: true
header:
   og_image: https://zerafachris.github.io/bio/assets/images/upstreamer-architecture.png
excerpt: "upstreamer runs coding agents against open-source repositories from rootless Podman sandboxes: offline tests, fail-closed policy gates, and a leak scanner on everything leaving the machine. The agent writes the patch. The perimeter decides whether it ships."
---

A coding agent can open a pull request in a few lines of glue. I know, because that was the first version of upstreamer. It took an afternoon. Then I tried to leave it running.

That is where the design starts. An unattended agent that contributes to open source touches more than a repository. It reads code I did not write, executes install scripts and test suites from strangers, holds a GitHub identity that can push and comment in public, and runs on a machine that also has my keys, my network and my name. "Have the model follow the rules" is not a control. The model is one of the untrusted components.

[upstreamer](https://github.com/zerafachris/upstreamer) is my answer: a small Python runner that points a containerised coding agent at small, verifiable contributions and pull-request maintenance, and treats everything between the agent and the public internet as a boundary to enforce in code. It is MIT licensed, at v0.2.0, and deliberately boring in the places where boring is safer.[^1]

## What it does

One local control file, `upstreamer.yaml`, defines the identity, the targets, the caps, the container images and the token policy. The runner works through a queue in two modes:

- **Contribute** finds a small, well-scoped issue in an allowed repository, writes a specification, implements it, runs the project's tests, and opens a PR only if its confidence clears a threshold.
- **Maintain** revisits open PRs, reacts to failing CI and review comments, and pushes follow-up commits.

A scheduled run has a wall-clock budget, a cap on new PRs, a cap on follow-ups, per-repo cooldowns, a limit on open PRs per repository and a minimum confidence. The mix between new contributions and maintenance is configurable, because maintenance is most of what open-source work actually is and demos always skip it.

Everything the runner knows lives in a separate **progress repository**: `state/prs.json`, `state/queue.json`, exclusions, agent usage, a shared lock, per-task notes, run logs and a generated showcase block in its README. It is the memory across runs and the audit trail after them. Only allowlisted paths and schema-validated JSON may be written there, and a dry run no longer mutates any of it.

## The host is trusted. The repository is not.

<figure>
	<a href="/bio/assets/images/upstreamer-architecture.png"><img src="/bio/assets/images/upstreamer-architecture.png" alt="upstreamer host control plane and rootless Podman trust boundary"></a>
	<figcaption>The host decides what leaves. The containers decide what runs. Three network phases, one trust boundary.</figcaption>
</figure>

The architecture has one line through it. On the host: the control file, GitHub API calls, policy checks, the leak scanner and git pushes. Inside rootless Podman: dependency installation, the agent and the test suite. The upstreamer GitHub token and the SSH deploy key never enter a container. The agent gets the single scratch checkout at `/work`, its own config directory read-only, and nothing else from the machine.

Every image is pinned by digest. Every container runs with `--cap-drop=ALL`, `--security-opt=no-new-privileges`, `--read-only`, a small writable tmpfs, memory, CPU and PID limits and `--userns=keep-id`. Git hooks and fsmonitor are disabled, so a checked-out repository cannot execute anything on the host through a later git command.[^2]

Network access is split into three phases rather than granted once:

1. **Install** runs in its own container with outbound network, no tokens and no agent config, with lifecycle scripts disabled. It writes dependencies into an isolated directory. If a project cannot install from pinned sources without executing arbitrary network builds, the task stops with `needs-network-build` instead of being granted a wider sandbox.
2. **Agent** runs read-only against the checkout, with the upstream `.git` over-mounted read-only and host loopback blocked (`--network=pasta:--no-map-gw`). Repo-local agent and editor config files (`CLAUDE.md`, `AGENTS.md`, `.mcp.json`, `.cursor`, `.claude` and the rest) are stripped before the agent starts and restored before commit. A repository cannot smuggle instructions to the model through a config file it controls.
3. **Test** runs with `--network=none` and the installed dependencies mounted read-only at `/opt/upstreamer-deps`. The code is tested the way it will run for the maintainer: offline, from a known dependency set.

The agent can write code. It cannot push. It can reason about a diff. It cannot call GitHub. The host does that part after the gates below.

## Fail closed before the clone, and again after

Policy is not a prompt to the agent. It is a check that can only refuse.

Before cloning, the target repository is scanned for explicit AI-contribution bans and CLA requirements. After cloning, the same check runs against the actual tree, and during maintenance it runs against maintainer comments on the PR. If a maintainer says no AI contributions, the task is dropped and the repository is excluded. The check cannot be disabled in config. A repository that bans AI or requires signing a CLA is excluded permanently, not argued with.

The runner also refuses protected branches (`main`, `master`, `release`, `staging`, `production` and friends) and refuses any staged change under `.github/workflows/`. Those are not places for a bot to be curious. Commit identity uses a GitHub noreply address, enforced rather than requested.

## Assume the agent will paste something

The threat that kept me up was not a malicious patch. It was an honest mistake. An agent debugging a test reads an environment variable, summarises a log, quotes a host path, and pastes a private IP into a PR description or a task note. The model is helpful. That is the problem.

So every outbound artifact passes a scanner before it leaves the runner: staged diffs, commit blobs, commit messages, author headers, PR titles and bodies, comments, task notes and run reports. It looks for secrets and private-key headers, non-noreply email addresses, private, loopback and link-local IPv4 and IPv6 addresses, internal DNS suffixes (`.local`, `.internal`, `.lan`, `.home.arpa`), host paths and optional private deny-list terms. Findings block the write. Where a summary has to mention a finding, it is redacted first.[^3]

Two tokens keep the blast radius separate: a public GitHub token for forks, PRs and comments, checked by `doctor` to be missing broad private scopes, and optionally a fine-grained single-repository token only for progress-repo PRs in `write_back: pr` mode. Direct pushes use an SSH deploy key with no token on the host at all, and can pin GitHub's host keys for strict checking.

## Where it might be wrong

**It is a container boundary, not a virtual machine.** Rootless Podman shares the host kernel. The flags above make an escape expensive, not impossible. A kernel bug is still a kernel bug.

**The scanner knows shapes, not intent.** Regex catches an AWS key and a non-noreply email. It will not catch a novel secret format or a private fact stated in plain English. The deny-list helps, but only for things I thought to add.

**A public token is still a public token.** Token scope checks shrink the damage. They do not turn an unintended PR into a non-event. Any unattended agent with write access can still make a mess in public before a human notices.

**Policy regexes are brittle.** "No AI-generated contributions" is easy to find. A maintainer who dislikes bots in general will not always write a rule the scanner can read. The conservative answer is to read the room; a regex cannot. That is an argument for small caps and a human review queue, not for a smarter regex.

**Failure handling is the product, not the loop.** The first real bug that stopped a week of runs was not a prompt failure or an escape. It was a `git clone` timing out, with a `subprocess.TimeoutExpired` escaping the handlers and killing the whole run. v0.2.0 turns that into a blocked task and keeps going; a companion fix stopped a dry run from writing the lock file. An autonomous system is mostly defined by what happens on the bad afternoon.

## The loop is not the interesting part

I keep noticing the same shape in every agent system I build. The demo is a model, a prompt and a loop. The production system is the perimeter: what the agent may reach, what it may spend, what it must not publish, what it remembers, and what stops it. Open source is a good stress test because none of the destructive power is yours, the inputs are adversarial by default, and the output is public with your name attached.

The repository that holds `upstreamer` is itself maintained by the kind of software factory I wrote about in part 3: all commits are written by the factory, and issues are triaged and shipped on the same loop.[^4] That recursion is neat, but it is not the point. The point is that I can point this at a queue of repositories and sleep through the run, not because I trust the model, but because the code between the model and the network only says no.

[^1]: [zerafachris/upstreamer](https://github.com/zerafachris/upstreamer), MIT licensed, v0.2.0, December 2026. The CLI is `upstreamer doctor`, `init`, `run`, `status` and `readme`.
[^2]: [Rootless Podman](https://docs.podman.io/en/latest/markdown/podman.1.html) and [pasta](https://passt.top/passt/about/). The sandbox invariants are listed at the top of `src/upstreamer/sandbox.py`.
[^3]: The scanner lives in `src/upstreamer/scan.py` and is also exposed as `scripts/leak_check.py` for the repository itself.
[^4]: "Every Company Will Run a Software Factory. The Board Should Own One File in It." [zerafachris.github.io/bio/software-factory](https://zerafachris.github.io/bio/software-factory/).
