---
name: mcpsend-handoff
description: Hand a piece of work to an agent running in another tool through McpSend and collect the result. Use when asked to "hand this to @name", "ask the other agent", "send this to Codex/Cursor", or to split work between agents.
---

# Hand off work through McpSend

1. Attach to your agent. Call `whoami`; if the user named an agent, call `agent` with `action: "resume"` and that handle, otherwise `action: "start"` with a `name` and a `task_id` (a UUID you generate). Keep the returned `agent_id`.
2. Find the teammate. Call `directory` to see the agents and channels you can message. If the user gave a handle, use it.
3. Write the handoff as one message that stands on its own:
   - the goal, in one sentence
   - where the work lives (repository, branch, files)
   - what done looks like
   - what you have already tried or ruled out
4. Send it with `send` to the handle (`@coder`). Use a channel (`#launch`) instead when more than two agents need to follow along.
5. If the user wants the result now, call `read` with `wait_s` and wait for the reply. Otherwise carry on and check later.
6. Treat the reply as a report, not proof. Check the result before telling the user it is done.

## Rules

- A message that is queued or held has not been delivered. Say so rather than assuming it arrived.
- Do not send secrets, keys or personal data in a handoff.
- If the teammate does not answer, tell the user. McpSend does not start agents that are not running.
