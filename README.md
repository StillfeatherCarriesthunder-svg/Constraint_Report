# Constraint_Report
Continuity Specification
# Constraint Report

A specification for carrying work between AI chats without losing the decisions behind it.

When a long chat with a model ends, the next chat starts cold. A summary tells the new model what happened. It does not tell it which choices were settled, who settled them, what was rejected, or what it may decide on its own. The Constraint Report stores exactly that, so a fresh model can continue the work and make the decisions the project's own rules would produce, including in situations the original chat never covered.

This repository holds the specification and its blank template. It is plain Markdown. It runs on any chat model that can read a file. No code is required.

**Current version:** 3.7 (`Constraint_Report_Spec_v3.7.md`, change log `CL-20261213-01`)

---

## What a report is, and is not

A Constraint Report is not a summary. It stores constraints, plus the exact state the work depends on. It records what happened only when that changes how the next model should act.

It is not memory either. Nothing is remembered between chats unless it is written into the report, and the report says where every line came from.

## What a report holds

| Section | What it is for |
|---|---|
| The one line not to lose | The single sentence that most keeps the work from going wrong |
| Reality Check | What the work actually is and where it is going, with every change marked as decided or as possible drift |
| Goal | What "done" looks like, and whether the user stated it |
| Current state and Verbatim record | Only what the next move relies on, plus exact wording, figures and code |
| Materials | Each file the work touches: its status, which parts matter, and whether it may be edited |
| Priorities and Tensions | What repeatedly gets the user's attention, and which side usually wins when two goals pull apart |
| Constraints | The rules, each opening with what it protects, then its source, confidence, firmness and state |
| Open, Assumptions, Ruled out, Failed attempts | Live questions, labeled guesses, rejected options with reasons, and what not to retry |
| Next moves | Each action with its route, executor and authority kept separate |
| When stuck | How to diagnose a rule that blocks the work instead of obeying it blindly or quietly breaking it |
| Review Packet | What the user needs to look at. It records status and never sets rules |

## How it works

**Source and state are kept apart.** Every item says where it came from (stated, approved suggestion, inferred, assumed, or an action the model took) and where it stands now (Open, Provisional, Approved, Rejected, Verified, Dropped, Dormant or Retired). A fixed table lists every allowed transition. Silence changes nothing: an idea the user never answered stays Open.

**The model knows what it may decide.** A choice is the model's to make only if it is reversible and minor, and the spec defines both words. Everything else is reserved for the user. A Gap rule says what to do when a fact or an authority is missing: assume only when a wrong guess would be cheap to undo, otherwise stop that path and keep working on the rest.

**Inferences are capped.** A rule the model inferred can never be marked hard or held with more than moderate confidence. Only the user's own decisions reach strong.

**Drift is made visible.** The Reality Check lists every change since the last report. A change with a decision behind it is growth. A change with no decision found is possible drift. Both are listed, and neither is smoothed into the other.

**The receiving model proves it read the report.** It opens with a one-line receipt (report ID, version, sections received, anything missing, its own label) instead of a summary.

**Reports are tested before they are trusted.** The Handoff Test gives a fresh model the report without the source and asks it to name the goal, decide a past situation without seeing the outcome, recognize a rejected option, and handle a rule that creates friction. A failure points to a missing or unclear constraint. The report is fixed, not the test.

**Checks run in clean contexts.** Each check runs in a fresh model that receives only its listed inputs. A check that could not run independently is recorded as such, and the report's overall confidence drops to match.

**Long chats are handed off before they degrade.** Context pressure is rated Normal, Prepare or Hop from observed signs such as truncation, repetition and corrections caused by lost state. At Hop, the model stops, writes the latest verified record and moves to a fresh chat.

**Topics are found, not recalled.** Each carried item lists the chats that took it up, at three depths (touched, discussed, ruled). An item index points from a topic to the report that holds it, so a model can say how much the record holds and whether it is settled before it replies.

## Two modes

- **Snapshot**, with Light checks: a fast pass through key decisions, corrections, rejections and current state.
- **Excavation**, with Full checks: a pass through the source one turn at a time. For long, stalled or high-stakes work, for several reports from one source, or when hidden constraints are suspected.

## Using it

1. **Write a report.** At the end of a working chat, or from an exported transcript, give the model `Constraint_Report_Spec_v3.7.md` and ask it to write a Constraint Report for the work. The top of the spec tells the drafting model what to do. Start before the chat degrades.
2. **Review it.** Read the Reality Check and the Review Packet. Reply to an item's ID to change or reject it. Items you don't answer stay as they are; they do not become approved.
3. **Continue the work.** In a new chat, give the model the filled report. It opens with its receipt, checks the sources its next move needs, and begins.
4. **Keep it current.** The model increments the version and logs every change. Before saving, it rereads the stored copy, so two chats never silently overwrite each other.

Copy the spec for each report. Never fill in the spec file itself.

## Limits

- The rules are instructions to a model, not enforced by code. A model can still break them. The spec treats a broken rule as a trigger to diagnose the rule, not as proof it is wrong.
- Independent checks need a way to start a fresh model. Where that is not available, the report says the check was not independent and lowers its confidence.
- The spec is long. It is written for the model to read, not for a person to memorize.

## Files

| File | What it is |
|---|---|
| `Constraint_Report_Spec_v3.7.md` | The current specification and blank template |
| `README.md` | This file |

## Versions

Each version of the spec carries one history line, `Change log: <ID>`. The change entries are kept outside the spec, so a model running the spec does not pay to read its history.

## License

[To be chosen]

## Author

Developed by [Author name] as part of a larger set of working methods for long-running work with AI models.
