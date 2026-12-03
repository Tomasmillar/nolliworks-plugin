# nolliworks-graph

A Claude Code plugin for the Nolliworks practice graph:

- **MCP connection** (`.mcp.json`): the remote server the app serves at `/mcp`. You sign in through Nolliworks in your browser and approve Claude on `/oauth/consent`. After that, Claude acts as you: it sees what you can see, and what it writes is recorded as yours.
- **Skill** `practice-graph`: what can be done on the graph and how to go about it. It covers reading a source into the inbox rather than straight onto the record, closing facts instead of deleting them, and phrasing gaps as statements about the record. It includes an ontology primer, phrasing rules and recipes.
- **Commands**: `/nolliworks-graph:why`, `/nolliworks-graph:impact`, `/nolliworks-graph:log-source`, `/nolliworks-graph:gate`.

## Install

```bash
claude plugin marketplace add tomasmillar/nolliworks-plugin
```

```bash
claude plugin install nolliworks-graph@nolliworks
```

The server URL defaults to Nolliworks (`https://nolliworks.com/mcp`). To use a local dev server instead, set it before starting Claude Code:

```bash
export NOLLIWORKS_MCP_URL=http://localhost:5173/mcp
```

Then run `/mcp` in Claude Code, choose `nolliworks-graph`, and authenticate. Your browser opens Nolliworks: sign in, then press **Allow**.

**If you use an authenticator app:** after connecting, open `/oauth/verify` in the same browser and press **Confirm** next to the app. The database answers an app's session only once you've confirmed it past your second factor. Supabase Auth ends an app's session whenever you next sign in with your code somewhere else. When that happens, reconnect from `/mcp` and confirm again. See `docs/graph/mcp.md`.

## Claude.ai and Claude Desktop

Add a custom connector with the URL `https://nolliworks.com/mcp`. The skill can be added separately: zip `skills/practice-graph` and upload it under Settings → Capabilities → Skills.

## Tools

| Tool | Does |
|---|---|
| `whoami` | You, and your practices |
| `list_projects`, `search`, `list_nodes`, `list_edges`, `get_node` | Read the graph |
| `get_item_history` | One item's history: each change, newest first, with what each field was and became, who changed it and when, and the source and quote an inbox card read it from. Read only: nothing is restored from it |
| `describe_ontology` | The types, props, vocabularies and edges the database enforces |
| `why`, `impact` | The reasons behind a node; what rests on it |
| `stage_status` | Live stage, gate checks and findings (each with its item and reason) |
| `enquiry_pipeline` | The enquiries funnel: its stages by name, its leads, how long each has waited, and one lead's history |
| `hold_enquiry` | Put a lead on hold with why, or take it off |
| `import_enquiries` | Bring leads across with the dates they really had, live or historic, with the stages they went through, their contacts and how they heard (owners and admins) |
| `move_enquiry` | Move a lead to another stage; closing one takes a reason (lost, declined or cold) and a note |
| `list_risks`, `get_risk`, `update_risk` | A job's risks and watchpoints (or the practice's, or those on one item); one risk with what it was noticed on, its owner, actions and history; move, score, review or add a step to one when you've said so |
| `raise_risk` | Put a new risk on a job's register (a watchpoint, with the register off) when you've said so |
| `list_planning_applications`, `get_planning_application` | A job's planning applications with their key dates (or the practice's still in play); one application with its conditions, discharges, extensions of time, issues and documents. Read only: applications are changed on the job's Planning page |
| `list_drawings`, `get_drawing` | A job's drawing log, each sheet at its current revision, and its issue sheets; one sheet with every revision, the elements it shows and which revision is on the record, or one issue sheet with its drawings and distribution. Read only: drawings, issue sheets and what a sheet shows are changed on the job's Drawings page |
| `list_team`, `get_appointment` | A job's team: its seats with who is appointed and the duties each holds; one seat with its candidates, links, duties, deliverables, tenders, record items and risks. Read only: the team is changed on the job's Team and Consultants pages |
| `list_fees`, `get_fee` | A job's fees: tenders, stage fees and the brief's fee, with the stages each covers and who signed it. Needs the practice's fees switched on. Read only |
| `list_inbox`, `add_source`, `propose`, `confirm_proposal`, `reject_proposal` | The inbox: what a model reads waits there for a person |
| `create_node`, `update_node`, `create_edge`, `update_edge`, `close_edge`, `delete_node` | Write as you, when you've said so |

## Privacy

**Privileged material is your responsibility.** Through this connection Claude can read anything you can, including sources marked privileged or confidential, and send it to your AI provider. Keep such material out of what you ask Claude to read.

See [PRIVACY.md](PRIVACY.md).
