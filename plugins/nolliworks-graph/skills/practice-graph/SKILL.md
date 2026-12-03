---
name: practice-graph
description: How to read and write a Nolliworks practice graph through the nolliworks-graph MCP tools. Use whenever the user asks about one of their architecture jobs (a project, stage, gate, decision, strategy, assumption, deliverable, action, risk, site, constraint, consultant, fee or source), asks why something on a job is the way it is, who changed it and from what, or what a change would affect, wants an email, letter, meeting note or report recorded against a job, or asks to add, connect, change or withdraw something on the record.
---

# Working on the practice graph

The practice graph holds an architectural practice's jobs as typed **nodes** joined by typed **edges**, each edge with provenance (who said so, on what evidence) and dates (when it became true, when it stopped). The tools act as the signed-in person: they see what that person can see, and everything written is recorded as theirs. The database enforces the ontology, scoping and permissions; when it refuses, the refusal comes back as the tool's error. Read it, fix the call, and don't work around it.

Three principles govern everything below:

1. **A model's reading is a proposal, not a fact.** What you read in a source or worked out yourself goes to the job's inbox (`add_source` → `propose`) for a person to confirm. Write directly only what the user has told you in terms.
2. **Nothing is deleted.** A fact that stops being true is *closed* (`close_edge`, with a reason) or *superseded* (a new node with a `supersedes` edge to the old one), and every change to an item is on its history (`get_item_history`). The history is the point.
3. **The graph knows the record, not the job.** "Nothing on the job records a drainage survey" is right. "The drainage survey is missing" or "hasn't been done" is wrong: maybe it exists and nobody linked it. Never say *missing*, *not done*, *does not exist*, *no one has* or *failed to* about the world.

## Start every session the same way

1. `whoami`: confirms the connection and lists the person's practices. If they belong to several, pass `organisation_id` to practice-wide tools.
2. Find the job: `list_projects` (by name), or `search` for a node by words.
3. Before any write, `describe_ontology` with the `node_type` or `edge_type` you mean to use. It gives required props, vocabulary values, which edges may start or end on a type, cardinality, and whether an edge needs a source. **Don't guess prop names or enum values.**

If a tool says the connection must be confirmed past the second factor, give the user the link it names and wait. You can't do that step for them.

## What you can do

| The user wants… | Tools | Notes |
|---|---|---|
| To know what's on a job | `list_projects`, `list_nodes` (type + project_id), `search`, `get_node` | `get_node` is the working view: a node plus every live edge in and out, with the far end named, and the register rows (risks, ledger entries, the planning application that imposed a condition or that a notice decides) that point at it. |
| **Why** something is so | `why` (project_id, node_id, optional `as_of`) | Walks back through caused_by, assumes, sourced_from… to the sources, with each step's quote and who confirmed it. `as_of` reads the record as it stood on a date. |
| What an item said before, who changed it and when | `get_item_history` | Read it before saying why a date or value moved. Each change gives who made it (a person, Nolliworks support, or Nolliworks), when, whether through a connected app like you, each field's earlier value and what it became, and for an inbox value card the source and quote. Contact details are only said to have changed. A source marked confidential or privileged has its earlier words withheld, and so has a quote from one: say they are withheld, don't guess them. Changes from before item history began aren't recorded, so no change listed is not proof nothing changed. A removed item's history is for the practice's owners and admins. Nothing is restored from it. |
| **What a change affects** | `impact` | What rests on a node today. Run it before changing an assumption's figure or replacing a decision, and tell the user what it found. |
| Stage readiness / what stands before a gate | `stage_status` | Live stage(s), each gate check (blocking or advisory, passed or not) and the findings, each with its `item` (the words for that one thing) and its `reason` (a date or a kind, where the check gives one). Report findings as statements about the record. Blocking checks count only *confirmed* edges. |
| The enquiries funnel: which leads are where, which need chasing | `enquiry_pipeline` (optional `stage`, `status`; `project_id` for one lead and its history) | Stages come by name and kind (open, won, lost). A lead at a won stage is still a prospect until someone presses *Start the project* in the app: don't call it a job. |
| To move a lead | `enquiry_pipeline` for the stage ids, then `move_enquiry` | Only when the user asks. To a lost stage, ask why: `reason` is went_elsewhere (another architect), not_going_ahead (the project stopped), cold (stopped replying), declined (we turned it down), passed_on (we referred it on) or lost (anything else), and `note` is their words. A lead's stage, outcome and reason aren't on the graph: `update_node` can't reach them. |
| To put a lead on hold, or take it off | `hold_enquiry` | Only when the user asks. Ask why: `reason` is client_not_ready, waiting_on_funding, waiting_on_others, our_capacity or other; `note` is what they're waiting for; `until` a day to look again if they give one. A lead on hold keeps its stage and isn't chased. Don't model on hold as a stage. |
| To add leads from a spreadsheet or another system | `enquiry_pipeline` for the stage names, then `import_enquiries` (up to 50 a call) | Owners and admins only. Map the source's columns onto the fields, whatever its shape. Each lead needs the date it really came in; give its stage and since when, a lost lead's reason and note, and where the source has them, the earlier stages it reached with their days (`path`), how they heard (`referral_channel`, `referral_detail`), a household or organisation client with its contacts (`client`), and for a lead waiting (backburner, on hold) its `hold`. Give a closed lead the most exact reason the source allows. Dates as YYYY-MM-DD: UK sources write day/month, so check. Notes and the client's emails go on afterwards with `add_source`, dated. Send one, read it back with `enquiry_pipeline` (`project_id`), then the rest. Sending a batch again doesn't duplicate. Never build leads from `create_node`. |
| A job's risks and watchpoints, worst first | `list_risks` (`state`, `severity`, `category`, `review`, `owner`; `on` for the risks on one item: a node, a seat on the team or a duty; no `project_id` for the practice's open ones) | A watchpoint is a risk: one register. With the practice's risk register switched off, only a watchpoint's fields come back. |
| One risk, what it was noticed on, its owner, actions and history | `get_risk` | `search` finds a risk by its title or number; its id goes to `get_risk`, not `get_node`. |
| To put a new risk on a job | `raise_risk` | Only when the user asks for it to be raised, or names it. The inbox can't carry a risk: one read in a source is raised only after the user says so. Tell them what it says, or propose a `question` naming it. The register numbers it. |
| To move, score, review or add a step to a risk | `update_risk` (`transition`, `edit`, `review`, `add_action`) | Only when the user asks. `edit` names only the fields to change. Dismissing is for whoever directs the job. With the register off only moving it on (`transition`) is allowed. Removing a risk is done in the app. |
| A job's planning applications, with their key dates | `list_planning_applications` (`project_id`; `status`, `kind`; no `project_id` for the practice's applications still in play) | Each with its reference, status, where it stands (overdue, at appeal, granted), its dates, decision and appeal, and how many of its conditions are still live. Needs the practice's planning switched on. |
| One planning application, with its conditions | `get_planning_application` | Every field, the application it replaces, its decision notice and Outcomes, the conditions its decision imposed (each a Constraint with its number, when it bites, its state and its discharge), the conditions it deals with, the risks on it, its extensions of time, issues and documents. `search` finds one by its title or reference; its id goes here, not to `get_node`. Applications are changed on the job's Planning page in the app: no tool writes them. |
| A job's drawing log, each sheet at its current revision | `list_drawings` (`project_id`; `status`, `series`) | Each sheet in the log's order with its status (unissued, issued, or revised since it last went out), suitability, last issue and counts, and the job's issue sheets. Needs the practice's drawings switched on. |
| One sheet with every revision, or one issue sheet with its drawings and distribution | `get_drawing` | `search` finds a sheet by number or title; its id goes here. Each revision says whether it is `on_record`: the id `get_node`, `why` and `impact` take. Drawings are changed on the job's Drawings page in the app, including which elements a sheet shows (its "Shows"): no tool writes them. |
| A job's team: its consultant roles, who fills each, and the duties | `list_team` (`project_id`) | Each seat with its role, state, who is appointed (by name) and how many are still in the running (prospective or tendering), and the duties it holds; each duty with who holds it, its stage and dates. Without the practice's consultants only the duties come back. |
| One seat on the team, with its candidates, team chart lines, duties, deliverables, tenders and risks | `get_appointment` | `search` finds a seat by its title; its id goes here, not to `get_node`. A duty's id is listed by `list_team`. The team is changed on the job's Team and Consultants pages in the app: no tool writes it. |
| A job's fees: tenders, stage fees and the brief's fee | `list_fees` (`project_id`; `include_cancelled`) | Each with its amount, state and dates, the stages it covers, its tender (seat, who proposed it, where it stands) and who signed it off. Needs the practice's fees switched on. |
| One fee, with what it covers and the tender analysis | `get_fee` | Fees are changed on the job's Fees and Consultants pages in the app: no tool writes them. |
| To record an email, letter, minutes, report, call or note | `add_source` | Use the source's own date, not today's. The same text twice is recognised and the existing one returned. Set `privileged` when the user says it must not be read by AI. |
| To pull decisions, actions, assumptions… out of a source | `add_source` → read it → `propose` | See *Reading a source* below. |
| To see or decide what waits | `list_inbox`, `confirm_proposal`, `reject_proposal` | Confirm only when the user has said *this one is right*. Confirming writes it as their fact. |
| To add something they've told you | `create_node`, then `create_edge` to tie it in | A source (an email, letter, note, report, document) is not made with `create_node`, which refuses one: use `add_source`. Project-scoped types need `project_id`. Practice-scoped ones (Site, Person, Constraint, Buildup) take `organisation_id` and must be tied to the job with an edge. |
| To connect two things | `create_edge` | `status: "confirmed"` only when the user has said in terms that it's so. Otherwise leave it `stated`. Give `source_node_id` + `snippet` whenever a source says so (required for `caused_by`, `sourced_from`, `constrained_by`, `satisfied_by`, `resulted_in`). Set `valid_from` to when it became true. |
| To change a value | `update_node` (merge patch; `null` removes a key) | Run `impact` first if anything rests on it. For an assumption whose figure moved, consider proposing the change through the inbox instead. The change goes on the item's history as the user's, through a connected app. |
| To withdraw a fact or fix a wrong link | `close_edge` with a reason | Never delete a node to undo a link. |
| To replace a decision, strategy, assumption or document | `create_node` for the new one (`add_source` for a document) + `create_edge` `supersedes` (new → old) | The database moves the old one to superseded and closes its live edges, except the historical ones it carries forward. |
| To remove something entered in error | `delete_node` | Only when the user asks for that node to be removed. It's a soft delete: the removal goes on its history, which the practice's owners and admins can still read. No tool puts it back; Nolliworks support can, if asked. |

## Reading a source into the inbox

When the user gives you an email, minutes, a letter or a report about a job:

1. `add_source` with the right `kind`, the source's date and its full text. Keep the returned `source_node_id`.
2. Read the job's context before proposing, so you link to what's already there instead of duplicating it: `list_nodes` for Decision, Strategy, Assumption, Deliverable and Action on the job, and `stage_status` for the live stage. Use `search` for anything the source names.
3. `propose` up to 12 items, each with an **exact quote** from the source in `snippet` and your own confidence:
   - `node`: a new Decision, Assumption, Action, Deliverable, Strategy or Constraint, with its required props (check `describe_ontology`) and up to six links to existing nodes. The link back to the source is added for you.
   - `edge`: a connection between two existing nodes (caused_by, addresses, assumes, signed_off_by, supersedes, decided_in, made_during, depends_on, blocks, applies_to, constrained_by).
   - `prop_update`: a changed `amount`/`text_value`/`as_at`/`basis` on an Assumption, `expected_on` on a Deliverable, `due_on` on an Action.
   - `question`: when you can't tell who or what is meant. Ask rather than guess. A risk the source raises is a question, not a node: risks aren't proposed.
4. Calibrate confidence honestly: 0.8+ when the source says it plainly; 0.45–0.8 when it's implied; 0.2–0.45 when unsure. Below 0.2 isn't written. Confidence only orders the inbox; it never makes anything true.
5. Tell the user what you proposed and that it waits in the job's inbox. Don't confirm it yourself unless they ask you to, item by item or "confirm all of those".

If `propose` refuses a link because the ontology doesn't allow those ends, its error lists the edges that do run between those types. Pick the one that means what the source says, or drop the link.

## Modelling guidance

Read `references/ontology.md` for the types and edges that matter most and how they fit together. In short:

- **Decision**: a fork taken. Tie it to *why* (`caused_by` → a Source, Obligation, Assumption or earlier Decision), *when* (`made_during` → StageInstance, `decided_in` → Meeting) and *what it rests on* (`assumes` → Assumption). A live decision with no `caused_by` fails the blocking `decision-traced` check, and one that's costly or irreversible needs `signed_off_by` (`decision-signed-off`).
- **Assumption**: a figure not yet a fact (cost/m², GIA, U-value…), with a `basis` (evidenced, benchmarked, estimated, placeholder) and `as_at`. Each must say where it came from (`assumption-sourced`), and no placeholder may still carry the design or budget at the gate (`assumption-not-placeholder`). Both checks are blocking.
- **Strategy**: a position held over time (fire, drainage, planning, energy). It's superseded, not reversed.
- **Obligation** (abstract): a Constraint (about the land: practice-scoped, bound to a Site via `constrained_by`). There is no Requirement: a policy or regulation is named in a decision's words, or filed as a Document. `addresses` → Obligation says what deals with it.
- **Deliverable**: something owed. Its status is *derived*: it becomes received only through `satisfied_by` → a Document, and overdue only if it has an `expected_on`.
- **Source**: Correspondence, Meeting, Document, Utterance. Every fact should trace back to one. An issued drawing or issue sheet is a Document (kind drawing_revision or issue_sheet) whose id is its row's on the drawing log.
- **Not on the graph**: a lead's funnel (use the enquiry tools), a job's risks (use the risk tools; never model a risk as a node: `create_node` refuses it), a job's planning applications (use the planning tools; never model an application as a node: `create_node` refuses it, and its decision, conditions and discharges are recorded on the job's Planning page in the app) and a job's value ledger, what the practice did for the client. No tool reads or writes the ledger: if the user wants something kept in it, say it is done on the job's Value ledger page in the app. Never model it as a node.
- **The team and fees** (ontology 8.0.0) are registers, not nodes: seats, their candidates and the team chart's lines, duties and who holds them, and fees (tenders, stage fees, the brief's fee). Read with `list_team`, `get_appointment`, `list_fees`, `get_fee`; changed only in the app. A seat's or duty's id is not `get_node`'s; `search` finds them. A fee proposal that went out is a confidential Document of kind `fee_letter` with the proposal's id: cite it, never change it. Never model a seat, duty or fee as a node. Who is engaged on the job stays on the record (`engaged_on`), and so does a person's or firm's `owes` and `responsible_for`. A risk can still be noticed on a seat or a duty, and owned by a seat: `raise_risk` and `update_risk` take a `consultant_role` owner by the seat's id.
- **Drawings** (ontology 7.0.0) are the job's drawing log, not nodes: its sheets, their revisions, what each shows and the deliverables it is part of, and its issue sheets with their drawings and distribution. Read with `list_drawings` and `get_drawing`; changed only on the job's Drawings page in the app, which is also where a sheet's elements are ticked. A revision or issue sheet that went out stays on the record as a Document with the same id, held as it went out: cite it, run `why` and `impact` on it. A draft has no node: `get_drawing` names the revision of its sheet that is on the record. Never model a drawing as a node, and don't try to link one to an element with `create_edge`.
- **A planning condition** is still a Constraint (kind `planning_condition`) on the record, bound to the site and sourced from its decision notice. One an application imposed keeps its number, when it bites and its discharge date on the planning register: `get_node` shows them, and they are changed on the Planning page, not with `update_node`.

Some edges record authority (`signed_off_by`, `closed_by`, `started_by`, `has_stage`, `engaged_on`). Only the job's director or a manager may write them. If the database refuses, say so and suggest who can.

Contradictions are allowed: two people can confirm facts that can't both hold. Don't resolve one by choosing; tell the user, and close the wrong edge only on their word. Usually the fix is a missing `valid_to` on the older fact.

## Saying what you found

- Name things as the record does (the `label` the tools return), and cite the source and its quote when explaining *why*.
- Separate what is **confirmed**, what is **stated** (on someone's word) and what only **waits in the inbox**.
- Phrase gaps with the templates in `references/phrasing.md`.
- After writing, say exactly what you wrote (type, label, edges) and that it's recorded as the user.

For worked examples of common requests, see `references/recipes.md`.
