# Chapter 10: Human Moments

*November 2025 - January 2026 - The commits that tell the real story*

## The "works" Commits

Scattered through the git history:

```
c258202d works
3673109f works
a5b16675 works
6ece7f62 works
5dfe0235 works
```

No explanation needed. After hours of "why doesn't this work?", when the tests finally go green, sometimes you just type "works" and hit enter.

Basically just relief, distilled into five characters.

## The Breakthrough

**Commit:** `de7089af`
**Message:** "CRITICAL BREAKTHROUGH: Found the exception"

All caps wasn't accidental. I found it:

> "The empty list does not have a head."

That error. That was the bug. Hours of hunting, and it was a stupid edge case with iterator chaining.

When a mystery bug finally reveals itself? That feeling is better than coffee. :-)

## The Dot Commits

```
c3c35d84 .
7eeefe87 .
6c1a10ec .
d9b05b13 .
```

The dot commit says:
- "I need to push"
- "I'm in the middle of something"
- "The message doesn't matter right now"

Basically just a developer grunt. Acknowledging the moment without explaining it.

## The WIP Trail

```
6f5c50d3 WIP: Fix #432 - Exception handling broken with for await...of
acb51c8e WIP: Fix strict mode function declaration scoping in switch
6d3fb9ef WIP: Investigated block-decl-onlystrict issue - found IR slot bug
```

WIP commits are breadcrumbs. I was in the trenches, documenting findings as I went:
- "Found something"
- "Not sure if it's the fix"
- "Committing so I don't lose this state"

## The Tournament

OK, a debugging methodology emerged:

```
3cb2f235 Document Round 7 winner (t1) - 1 TDZ test fixed
f3fff461 Document Round 6 winner (t2) - 25+ tests fixed
59e1155c Document Round 5 winner (t4) - 2 tests fixed
```

Multiple approaches competing. Each round tested different strategies. Winners declared by test fix count.

Debugging as sport. Nice, right?

## The Mystery: "ralph"

**Commit:** `781963fc`
**Message:** "ralph"

Buried in PR #564 - a serious cleanup PR - sits this one word.

What is ralph? A person? A joke? A typo? A placeholder I forgot to update?

I honestly don't remember. Every codebase needs at least one mystery. :-)

## The Pool Debugging Saga

**PR #470:** "Debugging pool"

> "Note: This reduced flaky tests from ~50 to ~7"

**The revelation:** `OnRent` was a no-op. The pooling semantics were broken. Such a small thing. Such big consequences.

The journey from "50 flaky tests" to "OnRent was no-op" probably cost me several late nights. Worth it.

## The Cleanup High

**PR #564:** "Clean up code"

Commits like:
- "Extract shared code"
- "Remove duplicate implementation"
- "Inline unnecessary wrapper"
- "All tests pass"

Clean. Verify. Clean. Verify.

There's a satisfaction in cleanup that rivals building new features. The code gets simpler with every commit.

## What's NOT In The History

### No Cusswords

I checked. Zero f-bombs. No profanity.

Either I'm remarkably professional under pressure, or I know git history is permanent and public.

Probably both. :-)

## GitHub as External Brain

OK, here's a problem with agentic development: AI agents don't remember.

Each session starts fresh. That breakthrough your agent had yesterday? Gone. The hypothesis it ruled out? Forgotten. The pattern it discovered? Lost.

I needed persistent memory. Something that survives session restarts. Something searchable.

The solution was obvious: GitHub Issues.

```bash
gh issue create --title "AgentContext: IR slot allocation bug" --body "..."
```

The `AgentContext:` prefix marks agent memory. Every important discovery, every failing test pattern, every architectural decision - dumped into an issue.

- Failing test? Create an issue
- New hypothesis? Update the issue
- Breakthrough? Document it
- Session ending? Brain dump to GitHub

The agents got `gh` CLI access. Now they can:
- Search past findings
- Update their context
- Leave notes for future sessions
- Track what's been tried

GitHub Issues became the project's external brain. Not just for me - for the AI agents too.

It's a hack. **But:** it works.

## The Emotional Timeline

**November 2025: Genesis Energy**
- Rapid features
- Short confident messages
- The excitement of building something new

**December 2025: The Wall**
- Longer messages
- More WIP commits
- JavaScript's complexity hitting back

**Late December 2025: Breakthrough**
- Milestones appearing
- "works" commits clustering
- The architecture clicking into place

**January 2026: Polish**
- Cleanup PRs
- Optimization
- The confidence of maturing code

## The Commit Hall of Fame

| Commit | Message | Translation |
|--------|---------|-------------|
| `44d26990` | "first" | 4,270 lines of ambition |
| `de7089af` | "CRITICAL BREAKTHROUGH" | The moment it clicked |
| `c258202d` | "works" | Pure relief |
| `781963fc` | "ralph" | ??? |
| `242a58fd` | "Quarantine AST evaluators" | Drawing the line |
| `2033c643` | "Remove YieldTracker replay" | The IR milestone |

## Final Thoughts

Building a JavaScript engine in 2.5 months. How hard can it be?

Pretty hard, as it turns out. :-)

**But:** the commit history tells the whole story:

- **3,036 commits** of incremental progress
- **"works" moments** of breakthrough
- **WIP commits** of grinding through complexity
- **Cleanup PRs** of craftsmanship
- **One "ralph"** that will remain unexplained

The code shows what was built. The commits show what it took to build it.

And honestly? I'd do it again.

---

*Previous: [Chapter 9: AST Quarantine](Journey-09-AST-Quarantine)*
*Next: [Chapter 11: Tooling](Journey-11-Tooling) - The tools I built to build the tools*

//Roger
