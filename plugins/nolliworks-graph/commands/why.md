---
description: Trace why something on a job is the way it is, back to its sources
argument-hint: <job> <what you want explained>
---

Use the practice-graph skill. Explain why this is so on the job: $ARGUMENTS

Find the job (`list_projects`) and the node (`search`, else `list_nodes`), then run `why`. Answer as a chain, nearest reason first: each step's `node_label`, the link in its `wording`, the source's `quote`, and whether it is confirmed (`on_record`) or stated. A step with `on_job` false is a practice item not on this job: say so. A quote withheld (its source is marked confidential or privileged, or can't be read) stays withheld: say it is, don't guess it. Name any step the record gives no source for, using the phrasing templates. When what is asked is why a date or a value changed, read its `get_item_history` too: who changed it, from what and when, and for an inbox card the source and quote it was read from. A planning condition's reasons stop at its decision notice: which application imposed it is under `registers` on its `get_node`, and `get_planning_application` gives that application. A drawing on the log is not a node: `get_drawing` gives a sheet's revisions and which is on the record; `why` starts from that Source's id. A seat on the team, a duty and a fee are not nodes either and have no Why: `get_appointment`, `list_team` and `get_fee` give what each is linked to (a duty's cause, a fee's signatory), and `why` starts from those. Read only; write nothing.
