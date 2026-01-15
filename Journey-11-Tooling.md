# Chapter 11: Build What You Need

*The agentic era changes everything*

## The Pattern

Throughout this journey, a pattern emerged:

1. Hit a wall
2. Realize existing tools don't solve it
3. Build a tool
4. Keep moving

This happened four times:

| Wall | Tool | Chapter |
|------|------|---------|
| 93k tests killing my process | [Asynkron.TestRunner](https://github.com/asynkron/Asynkron.TestRunner) | [Test262](Journey-04-Test262) |
| "Is it actually faster?" | [Asynkron.Profiler](https://github.com/asynkron/Asynkron.Profiler) | [IR Revolution](Journey-08-IR-Revolution) |
| Slow duplication detection | [Asynkron.QuickDup](https://github.com/asynkron/Asynkron.QuickDup) | [AST Quarantine](Journey-09-AST-Quarantine) |
| Agents forgetting everything | GitHub Issues as memory | [Human Moments](Journey-10-Human-Moments) |

Each tool was built because I needed it *right now*. Not hypothetically. Not "someday." Now.

## The Agentic Difference

OK, here's what's different about building with AI agents:

### Tools Need New Interfaces

Traditional tools assume a human at a GUI. Agents need:
- Text output (not graphs)
- CLI interfaces (not windows)
- Parseable results (not pretty reports)
- Fast feedback (not "run overnight")

The profiler outputs text. QuickDup runs in 500ms. The test runner reports in machine-readable format. All designed for agents to consume.

### Speed Matters More

An agent in a tight loop doesn't have patience. If duplication detection takes 5 minutes, the agent won't use it. If profiling requires a GUI, the agent can't see it.

Speed isn't a nice-to-have. It's the difference between "useful tool" and "theoretical capability."

### Memory is External

Agents don't remember between sessions. Every session starts fresh.

The solution: external memory. GitHub Issues. Searchable, persistent, accessible via CLI.

It's not elegant. **But:** elegant doesn't matter. Working matters.

## The Philosophy

**If you need it, build it.**

This isn't new advice. **But:** the agentic era makes it more urgent:

- Agents hit walls faster (they try more things)
- Agents can't "work around" missing tools (they lack human intuition)
- Agents need specific interfaces (text, CLI, fast)

When an agent hits a wall, you have two choices:
1. Accept the limitation
2. Build a tool

I chose option 2. Four times.

## What I Built

### Asynkron.TestRunner
**Problem:** 93,000 tests, some hang, some crash, some OOM-kill the process.
**Solution:** Isolated workers, suspect detection, automatic reruns.
**Time to build:** A few days.
**Value:** Enabled the entire Test262 compliance effort.

### Asynkron.Profiler
**Problem:** Need to measure performance, agents can't use GUIs.
**Solution:** Terminal-based profiler with text output.
**Time to build:** A weekend.
**Value:** Every performance claim is now backed by data.

### Asynkron.QuickDup
**Problem:** Code duplication analyzers are too slow for feedback loops.
**Solution:** Ultra-fast detection in <500ms.
**Time to build:** A couple days.
**Value:** Runs on every commit, catches duplication early.

### GitHub as Agent Memory
**Problem:** Agents forget everything between sessions.
**Solution:** `gh` CLI access, `AgentContext:` issue convention.
**Time to build:** Hours (basically just a convention).
**Value:** Persistent memory across sessions.

## The Meta-Lesson

Building a JavaScript engine required building:
- A test infrastructure
- A profiler
- A duplication detector
- A memory system

The tools to build the thing were themselves a project.

Is this over-engineering? No. It's the cost of moving fast with agents.

Traditional development: hit a wall, work around it, move on.
Agentic development: hit a wall, build a tool, move faster.

The second approach compounds. Each tool makes the next phase easier. The test runner enabled Test262. The profiler enabled IR optimization. QuickDup enabled cleanup. GitHub memory enabled continuity.

Nice, right?

## The Question

Next time you hit a wall, ask yourself:

*Is this wall worth building a tool to break through?*

If the answer is yes, build it. Don't wait. Don't hope. Build.

How hard can it be? :-)

---

*Previous: [Chapter 10: Human Moments](Journey-10-Human-Moments)*
*Return to: [Developer Journey](Developer-Journey) - Main page*

//Roger
