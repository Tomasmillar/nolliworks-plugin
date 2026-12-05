# The ontology, in brief

The database is the authority. Call `describe_ontology` for the exact props, vocabularies and ends; this page says how the pieces fit, as of ontology 9.0.0 (the last version: the ontology is frozen there, and the database is changed by hand-written migrations since).

## Scope: where a node lives

| Scope | Means | Types |
|---|---|---|
| project | Belongs to one job. Create with `project_id`. | Action, Assumption, Decision, Deliverable, Element, GateSignoff, Outcome, Project, StageInstance, Strategy, Source and Meeting |
| practice | Shared between one practice's jobs, never seen by another practice. Create with `organisation_id`, then tie it to a job with an edge. | Site, Person, Organisation, Constraint, Buildup |

Every node is a practice's own: there is no platform-wide directory. A council, planning authority or statutory consultee is the practice's own Organisation, like any other party.

Abstract types (you can't create them, but edges use them as shorthand): **Obligation** (Constraint), **Party** (Person, Organisation).

**Source** is one type: every email, letter, call note, typed note, report, minutes, certificate, decision notice and the rest, each saying what it is in `source_type` and, when a register made it, which in `made_by` (drawings, fees, contracts, meetings, …). It is made with `add_source`, never `create_node`. To list one kind, `list_nodes` with type `Source` and `where: {"source_type": "minutes"}` (or `{"made_by": "drawings"}`); there are no Document, Correspondence or Utterance nodes any more. A Meeting still counts as a source for the checks and `why`, but the edges below name it where it may stand.

A person's or organisation's name, an email or a ref can be corrected with `update_node`: only the machine keys are fixed (`describe_ontology` flags them `immutable`), and the item's history keeps the earlier value.

A project's id is also its Project node's id and the `project_id` every node on it carries.

## Registers (not node types)

Some of a practice's paperwork is kept in registers of its own, not as nodes: `describe_ontology`, `create_node` and `list_nodes` don't know them, and `get_node` on an item lists the register rows that point at it under `registers`. Each register has read tools of its own: `list_risks`/`get_risk`, `list_planning_applications`/`get_planning_application`, `list_drawings`/`get_drawing`, `list_team`/`get_appointment` and `list_fees`/`get_fee`.

- **Leads** (enquiries): a lead is a project in state `prospect` with its funnel stage. Read and moved with `enquiry_pipeline`, `move_enquiry`, `hold_enquiry` and `import_enquiries`.
- **The value ledger**: what the practice did for the client on a job. Kept on the job's Value ledger page in the app; no tool reads or writes it.
- **Risks** (ontology 5.0.0): a job's watchpoints and its risk register are one list. A risk has a number (R-001), a state (flagged, monitoring, resolved, dismissed), a severity and a category; with the register, scores for likelihood and impact now and after the response, a response, an owner, review dates and actions. What it was noticed on is a deliverable, an element, a site, an action, a seat on the team, a duty, a stage or a planning application; a seat can own it. Read with `list_risks` and `get_risk`; raised with `raise_risk`; moved on, edited, reviewed or given an action with `update_risk`. Never model a risk as a node.

- **Planning applications** (ontology 6.0.0): a job's applications to the planning authority are its planning register. An application has its references, its dates, its decision and any appeal; its status (preparing, submitted, under consideration, decided, withdrawn) is read from its dates. Read with `list_planning_applications` and `get_planning_application`, with the practice's planning switched on; written only on the job's Planning page in the app, which files the decision notice (a Source of `source_type` decision_notice) and the Outcome with the decision. What it replaces, its notices and Outcomes, the conditions it imposed and those it deals with or discharged are the register's, not edges. Never model an application as a node.

- **Drawings** (ontology 7.0.0): a job's drawing log and its issue sheets. A sheet has a number and its revisions, each with its revision, title, suitability (status code), state, dates and revision box; what the sheet shows (its elements) and the deliverables it is part of are the log's, not edges. An issue sheet sends revisions to a distribution (with the formats and copies each had) for a purpose on a date, and records the deliverables it served. Read with `list_drawings` and `get_drawing`, with the practice's drawings switched on; written only on the job's Drawings page in the app, which is also where a sheet's elements are ticked ("Shows"). What went out stays on the record: an issued revision or issue sheet is a Source of `source_type` drawing_revision or issue_sheet (`made_by` drawings) with the row's own id, held as it went out (its props, who made it, who it went to), with `satisfied_by` into it from a deliverable it discharged. One the record only names (a decision `caused_by` a draft) is a Source too, brought up to date when it is issued. An issue sheet can go to a seat on the team as well as to a person or firm. Never model a drawing or an issue sheet as a node.

- **The team** (ontology 8.0.0): a job's seats on the team (a consultant role, from first noting it through tendering to an appointment in place), who is in the running for each and who is appointed, the team chart's lines between seats (appointed by, coordinated by, advises), what a seat owes, and the job's duties (contract administration, the principal designer's duties) with the seat that holds each, the duty it is part of and what put it on the job. Read with `list_team` and `get_appointment` (a seat and what names one with the practice's consultants switched on; duties always); written only on the job's Team, Consultants and brief pages in the app. Who is engaged on the job stays on the record (`engaged_on`, with its role), and so does a person's or firm's `owes` and `responsible_for`. Never model a seat or a duty as a node.

- **Fees** (ontology 8.0.0): a job's fees: consultants' tenders for a seat, the brief's appointment fee and stage fees, each with its amount, basis, state and dates, the stages it covers, who proposed it and who signed it off. Read with `list_fees` and `get_fee`, with the practice's fees switched on; written only on the job's Fees and Consultants pages in the app. A fee proposal or addendum that went out to the client is on the record as a confidential Source of `source_type` fee_letter (`made_by` fees; the first issue with the proposal's id; a re-issue supersedes it), with no figures: cite it, never change it. Never model a fee as a node.

A planning condition is still a Constraint of kind `planning_condition` on the record: bound to the site (`constrained_by`) and `sourced_from` its decision notice, and dealt with (`addresses`) by deliverables, decisions and strategies like any obligation. One an application imposed has its `number`, `trigger` and `discharged_on` on the planning register: `get_node` shows them with `imposed_on` and lists the application under `registers`, and the Planning page changes them. One no application imposed keeps them as its own props.

## The edges that carry the reasoning

| Edge | From → To | Reads as |
|---|---|---|
| caused_by | Decision, Strategy, Action, Source, Element → Decision, Source, Meeting, Obligation, Assumption, Outcome, Action | "because of". **Needs a source.** A duty's cause is the team register's. |
| sourced_from | Obligation, Deliverable, Assumption, Strategy, Decision → Source, Meeting | "on the evidence of". **Needs a source.** A planning condition comes from its decision notice. |
| assumes | Decision, Source, Strategy → Assumption | "rests on" |
| addresses | Decision, Strategy, Deliverable, Source → Obligation | "deals with". A discharge of conditions, a section 73 variation or a non-material amendment dealing with a planning condition is on the planning register, not an edge. |
| supersedes | new → old, same kind (Decision, Strategy, Assumption, Source, Action) | "replaces". At most one each way. |
| depends_on | Action, Deliverable → Action, Deliverable, Decision | "waits on" |
| blocks | Deliverable, Action, Decision → StageInstance, GateSignoff, Decision, Deliverable | "holds up" |
| applies_to | Source, Meeting, Deliverable, Strategy, Action → Site, Project, StageInstance, Element, Deliverable, Action | "about". What is about a seat or a duty is the team register's. |
| constrained_by | Site, Project, Element → Obligation | "bound by". **Needs a source.** Constraints are read from the Site. |
| satisfied_by | Deliverable → Source (an issue sheet that discharged it is a Source of `source_type` issue_sheet) | "received as". **Needs a source.** At most one. |
| resulted_in | Project, Decision, Strategy → Outcome | "led to". **Needs a source.** A decision on a planning application leads to the permission or refusal, from the job. |

## When and where

| Edge | From → To |
|---|---|
| made_during | Decision → StageInstance (one) |
| decided_in | Decision → Meeting (one) |
| produced_during | Source, Deliverable → StageInstance (one) |
| captured_during | Source → Meeting (one) |
| minuted_in | Meeting → Source (one) |
| has_stage / follows | Project → StageInstance / StageInstance → previous StageInstance |
| required_by | Deliverable → StageInstance |
| concerns | Project → Site |
| part_of | Site, Deliverable, Action → parent of the same family, or the Project (one) |

## People and responsibility

| Edge | From → To |
|---|---|
| engaged_on | Party → Project (the role is a prop on the edge; director or manager only) |
| client_of | Person, Organisation → Project |
| member_of | Person → Organisation (one) |
| responsible_for | Party → Deliverable, Action, Source, Site, Decision, Element (a seat that owns one is the team register's) |
| owes | Party → Deliverable (a seat that owes one is the team register's) |
| signed_off_by | Decision, Source, GateSignoff, Deliverable, Strategy → Person (one; director or manager only) |
| attended | Person → Meeting |
| authored_by / addressed_to | Not link kinds: the names under which who a Source is from and to is read. Source, Meeting → Party, or a seat on the team, or a typed name and email. Who a Source is from and to (from, to, cc, bcc; attendee on a Meeting) is kept with the Source (`source_parties`), not as a link: give it with `add_source`'s `from`, `to` and `cc`, read it from `get_node`: a Person or Organisation as an `authored_by` / `addressed_to` line, a seat under `registers` (wrote / received; `get_appointment` lists it too), a typed name and email under its `parties`. `list_edges` reads them under the two names. `create_edge`, `update_edge` and `close_edge` refuse them; a change is made in the app. `describe_ontology` does not list them among the link kinds; asked about either name, it says this |
| recorded_by | Source, Meeting, Decision, Action, Buildup → Person. Old links only: since step 2 who logged, did, proposed or confirmed something is the record's own prop (logged_by, done_by, proposed_by, confirmed_by…); nothing writes this link, and you can't. Who marked a duty done is the duty's own |

## Design and specification

| Edge | From → To |
|---|---|
| specifies | Decision → Element (one) |
| based_on | Element → Buildup (one) |
| priced_in | Element → Source (a cost plan) |
| reused_from | Decision, Strategy, Source, Assumption, Element → the same, or a Project (precedent) |

## Truth and time

- **status**: `confirmed` (a person vouched for it), `stated` (on someone's word), `inferred` (inbox only, never counts), `retired` (closed).
- **valid_from / valid_to**: world time, when the fact held. **recorded_at**: when it was typed in. `why` with `as_of` reads the record as at a date.
- **Cardinality "one"** (`at_most_one`): a second live edge is refused; close the old edge first when replacing.
- Edges may not cross jobs unless the type allows it (concerns, constrained_by, engaged_on, client_of, member_of, attended, addresses, reused_from, administered_by, recorded_by). Who a Source is from and to may be a party of any job of the practice, but a seat must be on the Source's own job.
