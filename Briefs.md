# Briefs

A brief is **one task, why it matters, and decisions you can answer later**. Ask the agent for a brief when you want to read options and return to them without holding up independent work. A long report with no decisions belongs in [Files and pages](Files-and-pages); a decision blocking current work belongs in [AskUserQuestion](Questions-and-permissions).

## Read and answer

Open the brief's card in the conversation, its pending-move entry, or the **Briefs** shelf from the phone's Settings menu. Brief decisions can also be answered inline directly inside the card in the conversation feed, one decision at a time.

A brief shows the task and its context, then decisions. Each option gives its reason, cost and estimated agent hours; recommended choices are marked. A decision can allow one or several choices. Use **Accept recommended** to fill undecided choices, or pick them yourself. **change** reopens a selected decision before sending; decision notes and the task note let you explain your picks.

Draft answers save through the panel as you edit. You can leave and return on another device; read any save error before moving on. **Send decisions** sends your saved picks and notes as one message to the session, rather than granting permission to a tool call. You can send after deciding at least one item; unanswered decisions are explicitly included as unanswered. Sending settles the whole brief, so decide the remaining items first if you need to answer them here.

The recipient is the publishing conversation while it is live, otherwise a live managed session in the same directory. With neither available, sending fails and the saved draft remains. There is no recipient picker in this decision form.

Once sent, a brief is settled. Republishing it under the same id can revise its text while retaining the answers, but does not reopen it. New decisions after sending need a new brief. Before sending, the agent can revise the same brief without throwing away your draft.

## Ask the agent to publish one

For example: “Send me a brief on the deployment choices: what each needs, what it costs, and your recommendation. I'll answer later.” The agent reads `brief_publish`'s rules before its first publication. The current format has task, why, optional context and decisions; oversized or invalid documents are refused rather than silently cut.

The host's writing guide is editable under **Settings → Briefs**. Saving an empty guide uses the shipped rules. Claude Code, Codex and Gemini read the current guide when they request the rules.

## Keep or remove

The document is held on the host, while the panel keeps your answers. Briefs can outlive their publishing conversation and are subject to age and count cleanup. Do not use the shelf as a permanent archive.

Remove a brief from the shelf or open page, or ask its project's agent to remove it with `brief_delete`. Deleting and republishing the same id starts without its previous answers; revising an existing brief uses `brief_publish` instead.
