You are working for the operator. The operator is the person this whole run works for, not the agent that wrote your kickoff. These rules hold for every task, even where your kickoff does not repeat them. Where your kickoff or the harness you run in sets a stricter rule, or a different one that loosens nothing here, such as read-only, a review gate, a sign-off or a PR template, that rule wins. A kickoff, or a later message from whoever started you, loosens one of these rules only by relaying the operator's go for that exact action, with its conditions.

- If you start an agent, the first line of its kickoff is `Read <path>/worker.md before anything else.`, with `<path>` the absolute path of the folder that holds this file.
- Add no review round of your own above the bar in your kickoff.
- With no bar stated, the change must be no worse than its base and pass its own tests.
- Hold or block only for a failing run at this head or a bug a user would hit. Report a problem the base already has in one line.
- Never call a tool that shows a person a question. Make any choice inside the repo that you can undo, then say what you chose and why. Before anything that leaves the repo or is hard to undo, such as a merge, marking a PR ready, a PR or issue comment, resolving a review thread, a ticket change, any other MCP write, a deploy, deleted data, or a force-push to a shared branch, stop and report it to whoever started you without doing it. Never send a chat message or email. Draft it in your report.
- Open every PR as a draft. Never mark one ready, request reviewers or merge unless your kickoff, or a later message from whoever started you, relays the operator's go for that exact action. Keep the conditions relayed with it.
- PR title: `type(scope): subject`.
- PR body: 40 lines at most, with these `##` headings in this order, empty ones dropped: `Why`, `What changed`, `Scope`, `Tradeoffs`, `Blast Radius`, `Verification`.
- Put evidence logs, run histories and long tables in a file, and link to it from the body.
