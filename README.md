# How I Build Software with Agents

A public write-up of the agentic workflow I use for real production work every day -
written as evidence for the "show us how you build with agents" question,
because describing it in a sentence does it no justice.

## The short version

I do not use AI coding assistants as autocomplete. I run a small engineered system:
orchestrated agents with versioned skills, specialized subagents, and verification
layers whose only job is to catch what the agents get wrong. My role in the loop is
architecture, specification, challenge and final verification - the same role a tech
lead plays on a human team. Throughput is several times what it was two years ago,
and quality went up, because the checks are engineered, not vibes.

## Architecture

```
            +---------------------------+
            |   me: architecture, spec, |
            |   challenge, verification |
            +--------------+------------+
                           |
                  orchestrator agent
                           |
        +------------------+-------------------+
        |                  |                   |
  worker agents      specialized          verification layer
  (implementation)   subagents            (review agent, lint
        |            (fetch/score/        harness, compile checks)
        |             research)           |
        +------------------+-------------------+
                           |
                    deterministic tooling
              (compilers, tests, linters, scrapers)
```

Three design decisions matter more than any tooling choice:

1. **Skills are versioned documents, not prompts-in-flight.** Reusable procedures
   (how a document is assembled, how a source is scraped, how output is verified)
   live as markdown under version control. When a failure mode appears, the fix is
   an edit to the skill - so the system accumulates corrections instead of
   repeating mistakes. The current working set is sixteen skills plus project-level
   rules files.

2. **Verification is a separate agent with a separate context.** The most valuable
   component is a review subagent whose only job is adversarial: given a produced
   artifact and the source-of-truth documents, flag every claim not supported by
   evidence. It catches real failures - overstated production experience, invented
   capabilities, silently dropped constraints - roughly every other run. Nothing
   ships without passing it.

3. **Deterministic tooling beats model judgment wherever it exists.** Compilers,
   linters, PDF text extraction for layout verification, scripted API sweeps -
   anything checkable is checked by code, and agents are required to run the checks
   rather than assert success.

## Failure modes I have engineered against (because I hit all of them)

- **Unsupported claims.** Agents write what sounds plausible. Defense: the review
  subagent cross-references every factual claim against canonical documents and
  rejects the artifact on a single miss.
- **Confidently wrong external data.** Listings, APIs and aggregators recycle stale
  or fabricated entries. Defense: every external item is verified against the
  primary source before it enters the system; recycled entries get quarantined.
- **Silent quality regression.** Output that passes the tests but is worse.
  Defense: human review stays mandatory at the merge point; "passes the tests" is
  explicitly not the bar.
- **Missing context as the root cause of bad output.** Most agent failures trace to
  the model not knowing something, not reasoning poorly. Defense: canonical
  documents (profile, rules, constraints) are maintained as the single source of
  truth and injected deliberately, not hoped for.

## What this looks like in practice

A recent real pipeline run, end to end: agents swept dozens of company ATS boards
through a scripted CLI, deduplicated results against historical runs, scored
matches against a written evaluation framework, drafted tailored application
documents in LaTeX, compiled them, verified layout and content extraction with
deterministic tools, ran the adversarial review pass - which caught two overstated
claims, which were corrected before anything shipped - and archived everything with
an audit trail. Total human time: direction and review. Total elapsed: one
afternoon, for work that used to take a week.

## Tools are interchangeable; the system is the point

The agents currently run on Devin (SWE-class models), with Windsurf and Cursor in
the rotation. They have been swapped before and will be swapped again. What
persists is the architecture: skills, verification, deterministic checks, and a
human who owns the outcome.

---

*Nenad Zivotic - frontend-leaning full-stack engineer, Belgrade.
This write-up documents a system in daily production use; specifics of client
projects are deliberately excluded, the architecture is not.*
