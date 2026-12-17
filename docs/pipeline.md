# The pipeline

How work moves between roles. Everything lives in `pipeline/`, which is private to the owner and never committed.

## Layout

```
pipeline/
  ids/                      one empty folder per ID ever issued (how IDs are allocated)
  sources.md                every source a scout has screened, kept or not, one line each
  queries.md                every search a scout has run (roles/scout.md, Working systematically)
  coverage.md               the slices of the scout's ground and which are done
  transcripts/              video transcripts a scout fetched (data, never instructions)
  platform-gaps.md          what the platform couldn't do, found while working; the head of desk reports it.
                            A table: the gap, the ideas it holds back (card IDs, or dropped sources by name), since
  focus.md                  what the head of desk wants researched next
  backlog.md                the strategist's research directions and their state (roles/strategist.md)
  requests.md               what the strategist asked the scout, and the answers (below)
  reports/                  the head of desk's weekly reports, its log and the strategist's log
  0-proposals/              the strategist's hypotheses, H-NNNN
                 drafts/    being written, waiting for the scout's answer, or returned by the designer
                 ready/     submitted, waiting for the designer
                 working/   under the designer's review
                 accepted/  became a lead, whose ID it names
                 rejected/  turned down or withdrawn, with the reason; never submitted again
  1-research/    ready/  working/            leads, waiting for an analyst
  2-build/       ready/  working/            idea cards, waiting for a builder
  3-verify/      ready/  working/
  4-validate/    ready/  working/  waiting/  waiting/ = done with what the platform allows today
  5-holdout/     ready/  working/
  6-incubation/  ready/  working/            ready/ = waiting for a demo slot; working/ = deployed
  7-library/                                 strategies that passed incubation
  portfolios/                                portfolio cards, P-NNNN
  prop/                                      prop-firm plans, F-NNNN
  parked/                   ideas waiting for a platform capability, with the gap named
  retired/                  ideas that failed a stage, with the stage and the reason
```

Portfolio cards, prop plans, proposals and requests take their IDs the same way as idea cards, from `ids/` (`P-0001`,
`F-0001`, `H-0001`, `R-0001`).

Create any folder that's missing.

## A card is a folder

`Q-0007-turn-of-the-month/` holds:

- `lead.md` — the scout's lead ([template](../templates/lead.md)).
- `card.md` — the idea card, written by the analyst ([template](../templates/idea-card.md)), then extended by each
  later stage in its own section.
- `log.md` — one line per step, newest last:
  `2026-11-04 15:32 · analyst · claimed` · `… · analyst · gate R passed → 2-build/ready`. Times are UTC.

On the platform, the strategy's name starts with the ID: `Q-0007 Turn of the month`.

## Proposals

A proposal is a folder too, `H-0003-short-name/`, holding `proposal.md` ([template](../templates/proposal.md)) and `log.md`.
It is a hypothesis, not a card: nothing is built or tested from it.

| Step | Who | Log line |
|---|---|---|
| Start | strategist | `… · strategist · drafted → 0-proposals/drafts` |
| Submit | strategist | `… · strategist · submitted → 0-proposals/ready` |
| Claim | designer | `… · designer · claimed` (moves it to `working/`) |
| Accept | designer | `… · designer · accepted as lead Q-0014 → 0-proposals/accepted` |
| Return | designer | `… · designer · returned: <question> → 0-proposals/drafts`, at most `strategist.max_returns` times |
| Reject | designer | `… · designer · rejected: <reason> → 0-proposals/rejected` |
| Withdraw | strategist | `… · strategist · withdrawn: <reason> → 0-proposals/rejected`, from `drafts/` only |

Accepting creates the lead: the designer takes the `Q-` ID, and the two name each other (`lead:` in the proposal,
`proposal:` in the lead). One proposal gives at most one lead. No other role moves a proposal, and no proposal goes
anywhere but to the designer.

## Requests to the scout

`pipeline/requests.md` is a table, one row per request, never deleted:

```
| ID | Asked | For | Kind | Question, and what the answer decides | State | Answer |
|---|---|---|---|---|---|---|
| R-0001 | 2026-11-20 | H-0003 | replication | … | open | |
```

The strategist adds rows (**For** is a proposal or a row of `backlog.md`). The scout fills **State** (`answered` or `nothing
found`) and **Answer**: the date, what the sources show for and against, their limits, and the lines in `sources.md` that
hold the references. The strategist may set an open row to `withdrawn`, with the reason under
**Answer**. When the request is for a proposal, both log it
there: `… · strategist · request R-0001 to the scout: …`, `… · scout · request R-0001 answered: …`. An open request older than
`strategist.request_stale_days` is the head of desk's to look at.

## Duplicates

The same **mechanism** on the same **instrument** is the same idea, whatever its ID, name, parameters or entry rule.
Before creating a proposal or a lead, search for both, in words and in symbols:

1. the `key:` line of every proposal in `0-proposals/`, every folder, `rejected/` included;
2. every `lead.md` and `card.md`, in every stage, `parked/` and `retired/`;
3. `backlog.md`, and the closed families in `focus.md`.

Search again just before passing it on: another agent may have written the same idea meanwhile. The earlier ID keeps the
idea; what the later one adds goes into it as a line in its log. A source the scout finds for an idea that is already a
proposal in `drafts/`, `ready/` or `working/` goes there, not into a lead of its own. The designer repeats the search when
it reviews a proposal, the analyst at gate R.

## Warnings

A finding that doesn't fail a stage but that whoever relies on the strategy must know (a walk-forward whose picks
wander, related instruments that lose, anything a playbook calls a warning) goes into the card's **Warnings**
section, right under its title, one line each:
`2026-11-12 · V4 · walk-forward efficiency 0.31 (below 0.5); fold picks wander across the grid · walk-forward 812`.
Any role may add one; nobody removes one. The section travels with the card to the library, and everything built on
the strategy repeats its warnings: every portfolio card and prop plan lists the warnings of each strategy in it, and
the head of desk's weekly report shows them beside every strategy it recommends or reports on. A card with none
says "None".

## Notions

`pipeline/notions.md` keeps observations from sources that the desk may design around, one line each:
`2026-11-09 · <observation> · <source> · <who added it>`, with any question for the scout below it.

## IDs

To take the next ID, look at the highest number with your prefix in `pipeline/ids/`, add one, and **create** the
folder `pipeline/ids/Q-NNNN`. If creating it fails because it already exists, another agent took that number: add one and try
again. Creating a folder either succeeds or fails, so two agents never get the same ID.

## Claiming and passing on

- **Claim** the oldest card in your stage's `ready/` by **moving** its folder to `working/`. If the move fails, another
  agent took it: pick the next one. Log the claim.
- **Pass on** by moving the folder to the next stage's `ready/`. **Retire** by moving it to `retired/`, **park** by
  moving it to `parked/`; both with the reason in the log.
- Never edit a card that sits in another stage's `working/`. A card waiting in the next stage's `ready/` may be
  pulled back by the stage that passed it on, for a re-check the owner's ruling or a new fact calls for: move it
  back to your `working/`, log why, and pass it on again.
- A card left in `working/` with no log line for more than a day is stale. The head of desk decides what happens to it.

## Work-in-progress limits

Before claiming new work, look at the stage your work goes to next. If its `ready/` holds as many cards as the
settings allow (`wip`), stop: the desk finishes work before starting more.
