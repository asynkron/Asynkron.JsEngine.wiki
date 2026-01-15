# Chapter 11: Tooling

*The tools I built to build the tools*

## The Problem

Building a JavaScript engine is one thing. Building it *well* is another.

How do you:
- Ensure performance when you're changing everything constantly?
- Run 93,000 tests when some hang, crash, or OOM-kill your process?
- Keep code quality high when you're shipping fast?
- Track what's done, what's broken, what's next?

The answer: build more tools.

## 1. Performance: Asynkron.Profiler

**Repo:** [github.com/asynkron/Asynkron.Profiler](https://github.com/asynkron/Asynkron.Profiler)

How do you ensure performance on a massive undertaking like a JavaScript runtime?

You measure. Constantly.

I built a terminal-based profiler that both I and my AI agents can use. No GUI needed. Just text output showing:
- CPU hotspots
- Memory allocations
- Exception counts
- Lock contention

```
┌─────────────────────────────────────────────────────┐
│  CPU Hotspots                                       │
├─────────────────────────────────────────────────────┤
│  ExecutionPlanRunner.Run         45.2%   ████████  │
│  JsValue.Add                     12.1%   ██        │
│  PropertyDescriptor.Get           8.3%   █         │
└─────────────────────────────────────────────────────┘
```

When an AI agent asks "why is this slow?", it can actually *see* the answer. No screenshots, no GUIs, just data.

## 2. Testing: Asynkron.TestRunner

**Repo:** [github.com/asynkron/Asynkron.TestRunner](https://github.com/asynkron/Asynkron.TestRunner)

How do you test a codebase with 93,000+ tests when:
- Some features aren't implemented yet
- Some tests hang forever
- Some recurse into StackOverflow
- Some OOM-kill the entire test process

Standard test runners don't handle this. They just... die.

So I built an isolated test coordinator:

1. **Isolated workers** - Tests run in separate processes
2. **Subset execution** - Run batches, not everything at once
3. **Completion tracking** - Know which tests actually finished
4. **Suspect identification** - Flag tests that might have caused crashes
5. **Isolation reruns** - Run suspect tests one-by-one until you find the culprit

```
Test Batch 1: 500 tests → 498 passed, 2 suspects
Running suspects in isolation...
  - async-generator-finally.js → TIMEOUT (30s)
  - recursive-proxy-trap.js → STACKOVERFLOW
```

When a test kills your process, you need to know *which* test. This finds them.

## 3. Code Quality

### 3.1 Roslyn Diagnostics Cranked to 11

I tweaked almost all Roslyn diagnostic checks to error level:

- Unused variable? **Error**
- Unused method? **Error**
- Wrong nullability on a reference type? **Warning**
- Possible null dereference? **Error**

The IDE was filled with yellow and red markers. Everywhere.

This sounds annoying. It is. It's also the only way to keep a fast-moving codebase clean. Fix it now or don't commit.

### 3.2 Standard Tools

Every tool I could find:

- **dotnet format** - Consistent formatting
- **Roslynator fix** - Auto-fix common issues
- **JetBrains Rider MCP** - IDE-level analysis from the command line

Run them all. Every commit. No exceptions.

### 3.3 Code Duplication: Asynkron.QuickDup

**Repo:** [github.com/asynkron/Asynkron.QuickDup](https://github.com/asynkron/Asynkron.QuickDup)

Standard code duplication analyzers are slow. Like, really slow. Minutes for a large codebase.

When you need a quick feedback loop, minutes is unacceptable.

So I built QuickDup - an ultra-fast duplication detector:

```bash
$ quickdup --path src/Asynkron.JsEngine --ext .cs --min 2
Found 3 duplications in 487ms
```

**487ms** for 100,000+ lines of code.

Fast enough to run on every commit. Fast enough for AI agents to use in their workflow. Fast enough to actually use.

### 3.4 AI Agents: Ralph Wiggum Style

Let agents constantly clean the codebase:

1. Find something smelly
2. Fix it
3. Check: do we have more or less code after the fix?
4. If less, keep it
5. Repeat

No grand plans. No architectural debates. Just continuous small improvements. Like a Roomba for code.

## 4. Task Management: GitHub as Brain

How do you track what's done, where to go next, how everything fits together?

I gave my AI agents access to `gh` CLI. Everything goes to GitHub Issues:

- **Failing test?** Create an issue
- **New idea?** Create an issue
- **Merged PR?** Update related issues
- **Agent discovers something important?** Brain dump to an issue

```bash
gh issue create --title "AgentContext: IR slot allocation bug" --body "..."
```

The `AgentContext:` prefix marks agent memory. It's persistent. It survives session restarts. It's searchable.

GitHub Issues became the project's external brain. Not just for humans - for AI agents too.

## The Meta-Lesson

Building a JavaScript engine required building:
- A profiler
- A test runner
- A duplication detector
- A workflow around GitHub Issues

The tools to build the thing were themselves a project.

Is this over-engineering? Maybe. But when you're moving fast with AI agents, you need:
- **Visibility** into performance (Profiler)
- **Resilience** in testing (TestRunner)
- **Speed** in quality checks (QuickDup)
- **Memory** across sessions (GitHub Issues)

Standard tools weren't enough. So I built what I needed.

How hard can it be?

## Lessons

1. **Measure what matters** - If you can't see performance, you can't improve it
2. **Isolate the chaos** - Tests that crash need isolation, not hope
3. **Speed enables habits** - A 5-minute duplication check won't get run; a 500ms one will
4. **AI agents need tools too** - Terminal-friendly output, CLI access, persistent memory
5. **Build what you need** - Sometimes the right tool doesn't exist yet

---

*Previous: [Chapter 10: Human Moments](Journey-10-Human-Moments)*
*Return to: [Developer Journey](Developer-Journey) - Main page*
