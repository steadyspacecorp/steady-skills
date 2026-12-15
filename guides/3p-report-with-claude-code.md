# Write a 3P report with Claude Code and Steady

This guide takes you from an epic in your issue tracker to a 3P report (Progress, Plans, Problems) that's published as a goal story update in Steady and posted on the epic. Setup takes about ten minutes. After that, each report takes a few minutes.

You stay in control: Claude drafts, and nothing publishes until you review it.

## Before you begin

You need:

- [Claude Code](https://claude.com/claude-code) installed.
- A Steady account, signed in in your browser.
- Your issue tracker connected in at least one of these two ways:
  - **To Steady** (Jira, GitHub, and others, under Integrations). Steady then holds the issue activity for everyone on your team, next to their check-ins. This is enough to write a 3P.
  - **To Claude Code**, directly. Claude can then also read the epic itself: its full list of child issues, their current status, and the sprint plan.

With both, you get the best report. See [What each connection adds](#what-each-connection-adds).

## 1. Connect Claude Code to Steady

Run this in your terminal, outside a Claude Code session:

```
claude mcp add --transport http steady https://app.steady.space/mcp --scope user
```

Then authenticate:

1. Start Claude Code and run `/mcp`.
2. Select the `steady` server, then select **Authenticate**. Your browser opens.
3. Sign in to Steady and approve the access request.

To check the connection, ask Claude:

```
Who am I in Steady?
```

Claude answers with your name and teams.

## 2. Install the 3P report skill

Run this in your terminal:

```
mkdir -p ~/.claude/skills/steady-3p-report
curl -fsSL https://raw.githubusercontent.com/steadyspacecorp/steady-skills/main/skills/steady-3p-report/SKILL.md \
  -o ~/.claude/skills/steady-3p-report/SKILL.md
```

Start a new Claude Code session so the skill is picked up.

## 3. Draft the 3P

Pick an epic and ask:

```
Use the 3P report skill on the epic PROJ-123.
```

Replace `PROJ-123` with your epic's key. Claude might ask for the reporting period or which team to use. The default period is the last 14 days.

Claude reads your team's check-ins, issue activity, pull requests, goal stories, and time off from Steady. If your tracker is also connected to Claude Code, it reads the epic and its child issues from there too. It returns:

- The 3P, with a source for every line.
- A list of gaps, such as a contributor who isn't on your Steady team.
- Questions for you, if something is ambiguous.

Read the draft and tell Claude what to change. Treat it as a first draft. You know things that the tickets don't say.

## 4. Save it to Steady as a goal story update

A goal story in Steady gives the epic a home for its 3Ps. Each report becomes a goal story update, so readers can follow the goal story, and the next report can compare this period's plans against the next period's progress.

For the first report on an epic, paste this prompt and replace the epic key and team name:

```
Create a Steady goal story for the epic PROJ-123, then save the 3P you just drafted as a draft goal story update on it.

Goal story:
- Title: the epic's summary, with the epic key at the end in parentheses.
- Description: two or three sentences on what the epic delivers and why, from the epic's description. Include the link to the epic.
- Team: [your team name]. Owner: me.
- Start and end dates: take them from the epic if it has them. Don't guess.
- Publish the goal story.

Goal story update:
- Use the 3P text as is, with the Progress, Plans, and Problems headings. Leave out the source notes and the gaps list.
- Set confidence from the Problems section: on track if nothing there threatens the date, otherwise at risk.
- Estimate progress from the state of the child issues.
- Save it as a draft. Don't publish it.

Give me the link to the goal story when you're done.
```

For later reports on the same epic, the goal story already exists. Ask:

```
Save this 3P as a draft goal story update on the Steady goal story for PROJ-123.
```

## 5. Review and publish in Steady

1. Open the goal story from the link Claude gives you, or select **Goal Stories** in Steady.
2. Open the draft goal story update.
3. Check the text, the confidence, and the progress percentage. The percentage is an estimate from ticket counts, so correct it with what you know.
4. Select **Publish update**.

The goal story update goes to the goal story's owner, contributors, teams, and followers. To add a reader who isn't on the team, such as a program lead, add them as a follower of the goal story.

## 6. Post it on the epic

If your tracker is connected to Claude Code, ask:

```
Post the published 3P as a comment on PROJ-123.
```

Claude posts the text without the source notes and converts the formatting for the tracker.

If it isn't, copy the published goal story update from Steady and paste it into the epic.

## What each connection adds

| Source | What the report gets from it |
| --- | --- |
| Check-ins in Steady | What people did, what they plan next, and their blockers, in their own words. |
| Tracker activity in Steady | Which issues each person created, updated, or was assigned, with the issue summary and description. This ties check-ins and blockers to specific issues. |
| Pull requests and reviews in Steady | Code opened and reviewed for the work. |
| Time off in Steady | Absences that explain a slow period or put a plan at risk. |
| Tracker connected to Claude Code | The epic's full scope: every child issue, its current status, and what's planned for the next sprint, including issues nobody has touched yet. |

Steady shows what happened and who did it. The direct tracker connection shows what's left. If you only have the Steady side, the Plans section comes from check-in intentions and recent issue activity, and the gaps list says the backlog wasn't checked.

## Ask across goal stories

After a few goal stories have updates, use **Ask** in Steady to query them together. For example:

```
What are the blockers from the latest 3P goal story updates?
```

## Tips

- **Well-written tickets give better reports.** The report can only be as specific as the tickets and check-ins it reads. An epic with clear child issues produces a much better draft than one with stale or empty tickets.
- **Check-ins fill in what tickets leave out.** Reviews, support work, and context for why something slipped usually show up in check-ins, not in the tracker.
- **Watch the gaps list.** If someone works on the epic but isn't on your Steady team, the report says so. Their work appears only as far as the tracker shows it.
- **Edit or add?** If you spot a mistake right after publishing, edit the goal story update. If time has passed, publish a new one.

## Troubleshooting

- **`/mcp` doesn't list `steady`.** Run the `claude mcp add` command outside Claude Code, then restart Claude Code.
- **Authentication fails or shows a block page.** Your network might block `app.steady.space`. Ask your IT team to allow it.
- **Claude doesn't use the skill.** Start a new session after you install it, and name the skill in your request.
- **The report has no tracker data.** Your tracker isn't connected to Steady or to Claude Code, or your team's tracker accounts don't match their Steady emails. The gaps list says what was missing.
