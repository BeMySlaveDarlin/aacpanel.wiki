# Questions and permissions

Open a session that asks for your input, or its pending-move control beside the composer. Questions, permissions, requests, briefs and secrets have different forms because their answers do different things.

## Answer a question

Claude uses **AskUserQuestion**, Gemini ACP uses **ask_question**, and Codex uses its client question tool for a question to the person. There is no separate panel `ask` tool. A prose question at the end of a turn is not a reliable way to reach the person.

Read every question, pick the offered option or options, or write your own answer where the form allows it. Dismissing a question and answering it are different actions. **Discuss** lets a supported session take your explanation instead of a pick.

| Session | How answering works |
|---|---|
| Claude Stream | Reply to the request id. Free text and a note beside a pick are supported. |
| Claude tmux | The relay presses the terminal's numbered choices. A note beside a pick is refused because the terminal form has no field for it. |
| Codex | The client's native question tool is relayed. A blocking question waits for the answer; a nonblocking question can remain a card while work continues. |
| Gemini ACP | Relays `ask_question` by request id. |
| Gemini tmux | Relays the terminal's question dialog. |

An answer to a dialog that has changed or was already answered is refused. If another client answered first, inspect the current state before retrying.

A child opened through the panel can send its question to its parent first when **Questions to parent** is on. The parent can answer that child's question with `session_answer`; this grants no right to approve host permissions. If it remains unanswered past **Wait for parent**, the person is called.

## Decide a permission

The permission dock shows the proposed action, its input and the reason for asking. Expand it before answering; each option states whether it applies once, for the session, or more broadly. An answered Stream permission stays in the feed as a result card.

For Claude tmux, the dock reflects the terminal dialog. For Stream, the response addresses the request directly. Codex can additionally ask for access beyond the sandbox or an MCP interaction; the options and their scope come from Codex.

## Choose a mode

All three agents share the unified permission scale in the map and picker:

| Mode | Meaning |
|---|---|
| **Plan** | Plans before changing anything. |
| **Ask** | Asks before changes. |
| **Accept edits** | File edits proceed; other actions ask. |
| **Auto** | The agent decides which actions need approval. |

Modes that bypass asking can be retained from the host but are not offered in the map or picker. The badge reflects what the session last reported, with its age. Live mode changes work on Claude Stream, Codex daemon and Gemini ACP; tmux mode changes are made on the terminal unless restarted. On Gemini ACP, individual permission prompts are answered `allow_once` or `reject_once` — there is no **Allow always** button in the ACP dock; use **Accept edits** or **Auto** for broader autonomy. See [Codex sessions](Codex-sessions) and [Gemini sessions](Gemini-sessions).

## End-of-turn check

With **Check turn endings with Sonnet** enabled in [Notifications](Notifications#turn-ending-check), Claude's **turn** Stop hook checks a candidate final question or manual instruction. A detected prose question blocks the turn ending and tells Claude to use **AskUserQuestion**; manual work belongs in **request**, credentials in **secret_ask**. It does not create a question from the prose. The check runs `--model sonnet`, spends model usage and can be disabled there. Codex and Gemini do not run this Claude Stop hook.

Use [Requests and chains](Requests-and-chains) for actions by hand, [Briefs](Briefs) for decisions to answer later, and [Secrets](Secrets) for credentials.
