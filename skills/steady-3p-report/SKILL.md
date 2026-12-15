---
name: steady-3p-report
description: Use when the user asks for a 3P report (Progress, Plans, Problems) or a similar periodic status report for an epic, initiative, program, goal, or team, such as "write my 3Ps", "3P report for PROJ-123", "program review update", or "status report for this sprint". Builds the report from the issue tracker (Jira or similar, when a connector is available) and from Steady check-ins, activity, and goals through the Steady MCP server. Every line is traceable to a source, and gaps are reported instead of filled in.
---

# 3P report from Steady and your issue tracker

A 3P report answers three questions about one piece of work for one period:

- **Progress**: what got finished in the period.
- **Plans**: what the team intends to do in the next period.
- **Problems**: what is blocking the work or putting it at risk, and what help is needed.

The reader is usually someone above the team, such as a program review. They don't follow the team's day-to-day, so each line has to make sense on its own.

Write one 3P per item (epic, initiative, or goal). If the user asks for several items, write one 3P for each. Don't merge them.

## What you need before you start

Work these out from the request. Ask only for what's missing, and ask once.

| Input | Default if the user doesn't say |
|-------|---------------------------------|
| **Item**: an issue key (for example, an epic), a Steady goal, or a team | No default. Ask. |
| **Period** | The last 14 days, ending today. Plans cover the next 14 days. |
| **Team** | The user's teams from `get_me`. If there are several, ask which one. |
| **Format** | The default format below. If the user pastes a previous report, match it. |

If the user names a team instead of an item, find the epics or goals the team worked on in the period and write one 3P for each. If there are more than five, list them and ask which ones to cover.

If this is the first run and the user hasn't shown you a previous report, ask for one. Matching the existing format matters more than anything else in this skill, because the report usually feeds a review process that already expects a certain shape.

## Sources

Use every source that's connected. Tell the user which ones you used.

**Issue tracker (primary).** If a Jira connector, or another tracker's connector, is available, read the item and its child issues:

- Issues that changed status in the period, and what they changed to.
- Issues in the current sprint and the next sprint.
- Issues that are flagged, blocked, or past their due date.
- Comments added in the period.
- The parent item, so you can name what this work rolls up to.

If no tracker connector is available, Steady's copy of the tracker activity (see the next section) is your only tracker data. It shows what changed, but not the backlog or the sprint plan. Say so in the source notes. If it also comes back empty, you have no tracker data at all. Say that plainly in the gaps, and build the report from check-ins, pull requests, and goals.

**Steady (through the Steady MCP server).** Load the Steady tools if they aren't loaded yet. Call `get_me` first and settle on one team before you pull anything else. Then run the rest in parallel, scoped to that team and the period:

- `get_check_ins(team_ids, date_start, date_end)`. This is the team's own account of the work: the reasons behind it and the blockers. The newest check-ins also hold the intentions for the next period.
- `get_activities(team_ids, date_start, date_end, kinds: ["GitHub PR", "GitHub review"])`. Pull requests that were opened, and reviews that were given. Steady records a pull request as opened or approved. It doesn't record the merge, so call a pull request merged only when the tracker or a check-in says so. Use the matching kinds if the team uses GitLab or another host.
- `get_activities(team_ids, date_start, date_end, kinds: ["Jira"])`, or the matching kind for another tracker. Pull this even when a tracker connector is available. It shows which person created, updated, or was assigned each issue, which the tracker's current state doesn't. Use it to tie check-in lines and blockers to specific issues, and to find work on the item that nobody wrote up.
- `get_goals(team_ids)`, then `get_goal_updates(goal_ids, date_start)` if a goal maps to the item. Goal updates carry progress and confidence values. Give the date of the update when you cite them, because they go stale between updates.
- `get_absences(team_ids, date_start, date_end)` with the dates of the next period. Planned time off is a fact the Plans section should account for.

Use `get_teams` and `get_people` to turn names into IDs, and IDs back into full names.

Two things to know about the results:

- A person on several teams has the same check-in returned under each team. Count it once, and judge each line by what it says, not by which team it came back under.
- Links in Steady results are relative, such as `/check-ins/<id>`. Prefix them with `https://app.steady.space` before you put them in the report.

**Other connectors.** Use a document or chat connector only when the user points you at a specific document or channel. Don't search them broadly.

## Match the evidence to the item

Check-ins and activity cover everything the team did, not only this item. Keep what belongs to it:

- Pull requests and check-in lines that name the item's key or a child issue's key, in the title, description, or a link. Steady's pull request records don't include the branch name, and descriptions can be cut short, so a pull request with no key in its title may still belong. Match it by repository and subject when that's clear, and leave it out when it isn't.
- Check-in lines that clearly describe the same work as a child issue, even without a key.
- Reviews on pull requests that belong to the item.

Don't force the rest in. If a meaningful amount of the team's work in the period doesn't map to the item, mention it in the source notes, for example "about half of the team's merged pull requests this period were for other work." That tells the user whether the 3P undersells what the team did.

## Writing rules

**Progress**

- Include only what finished in the period: issues that reached done, pull requests that merged, and decisions that were made.
- Lead each line with the outcome, then give the evidence. "CI cache is now shared across runners, which cut cold builds from 22 to 9 minutes (PROJ-412)" is better than "Closed PROJ-412."
- Work that is still in progress goes in Plans, unless a real milestone inside it finished.
- Check-in intentions are plans. Never report an intention as progress.

**Plans**

- Use next sprint's issues, in-progress issues, and the intentions from the newest check-ins.
- Name the owner when the source names one.
- If absences cut into the period, say so.

**Problems**

- Use check-in blockers, flagged or blocked issues, due dates that passed, and issues that sat in progress for the whole period with no status change, comment, or pull request.
- For each problem, give the impact and what would resolve it: who needs to act, or what decision is needed. A problem with no ask isn't useful to a reviewer.
- If the same blocker appears in several check-ins, say how long it has been open.
- If there are none, write "None reported." Don't invent a risk to fill the section.

**All sections**

- Every line carries its evidence: an issue key, a pull request link, or the check-in it came from. If you can't point to a source, leave the line out.
- Write three to five lines per section. Combine small items, such as "Closed six dependency upgrades (PROJ-420 to PROJ-425)."
- Use full names. The reader may not know the team. If an AI agent posts check-ins alongside people, say that it's an agent.
- Write plainly. Leave out adjectives the sources don't support, such as "significant" or "great progress."
- Don't estimate numbers. If a count or a percentage isn't in the data, leave it out.

## Default format

Use this when the user hasn't given you a format to match.

```
3P: <item key and title>
Period: <start date> to <end date>

Progress
- <outcome> (<issue key or link>)

Plans
- <what's next> (<owner>, <issue key>)

Problems
- <problem>. Impact: <impact>. Needs: <who or what>. (<source>)
```

Keep it to plain text and simple bullets so it pastes cleanly into an issue comment.

## After the draft

Put these below the report, clearly separated, so the report itself can be copied as is.

1. **Sources**: which sources you read, the date range, and how many issues, check-ins, and pull requests you looked at.
2. **Gaps**: anything that would make the report wrong or thin. Examples: no tracker connector, people who posted no check-ins in the period, child issues with no activity, or work that didn't map to the item.
3. **Questions**: at most three things only the user can answer, such as whether a quiet issue is stalled or just waiting.

Then ask whether the user wants changes.

## Posting the report

Draft first, always. Post the report to the tracker, for example as a comment on the epic, only after the user has read the draft and tells you to post it. Post exactly the text the user approved, without the source notes. If the tracker connector can't write, say so and leave the text ready to paste.

Don't write to Steady as part of this skill unless the user asks.
