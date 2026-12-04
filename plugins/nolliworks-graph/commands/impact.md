---
description: Show what on a job rests on something before it is changed
argument-hint: <job> <the thing that might change>
---

Use the practice-graph skill. Before anything changes, show what rests on this: $ARGUMENTS

Find the job and the node, run `impact`, and group what it finds by type (decisions, documents, deliverables, actions), deepest consequences last. Say each one's link in its `wording`, and which rest on a confirmed link (`on_record`) and which only on someone's word. Read only. A planning application is not a node and has no impact of its own: `get_planning_application` lists the conditions it imposed, and `impact` on a condition shows what rests on it. A drawing on the log is not a node: `get_drawing` gives a sheet's revisions and which is on the record; `impact` starts from that Source's id. A seat, a duty or a fee is not a node and has no impact of its own, but `impact` of a record item still lists the duties that arose from it and the fees its signatory signed. If the user then asks for the change, make it as the skill describes.
