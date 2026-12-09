# Marketing Campaign Platform

One place to run a webinar campaign end to end: the request, the automated setup across six tools, approvals, to-dos, files and activity.

**[Try the interactive demo](https://rubywwww.github.io/marketing-campaign-platform/)** (fictional data)

![Demo walkthrough](demo.gif)

## The problem

Every webinar means about 30 pieces of work across 6 tools: Drive, HubSpot, Contrast, Apollo, Slack and a set of docs. Most of it is the same every time.

I had already automated the work with a chain of Claude skills. The hard part was following it:

| Part of the job | Where it lived | What went wrong |
|---|---|---|
| Request | A Slack form | Only the person watching Slack knew it had started |
| Progress | A Slack thread, one reply per skill | Ten-plus replies per campaign, status hard to see |
| Links and IDs | A tracker sheet | Another place to check, and later skills depended on it |
| Decisions (ICP, Apollo, copy) | One person's Claude session | Nobody else could see or answer them |
| To-dos | A tab in the tracker | No clear owner or status |

## What I built

A shared platform that holds the whole campaign, plus a scheduled runner that does the work.

```mermaid
flowchart LR
    R[New request<br/>name, brief, date, hosts] --> P[Campaign Platform<br/>progress, approvals,<br/>to-dos, files, activity]
    P <--> X[Runner<br/>scheduled task, checks<br/>every 10 min on weekdays]
    X --> R1[Round 1<br/>internal drafts only]
    R1 --> A{Approvals<br/>ICP, Apollo, copy}
    A -- Approve --> R2[Round 2<br/>lists, emails, segments]
    A -- Request changes --> R1
    R2 --> RP[Reporting<br/>daily promo report,<br/>post-event wrap-up]
```

**The platform only holds the work.** The runner picks up new requests and approvals, runs the skills, and writes progress, links and approvals back.

## The setup chain

| Round | Step | Tool | What it does |
|---|---|---|---|
| 1 | Intake | Platform | Checks the brief and decides which steps apply |
| 1 | Kickoff | Drive | Campaign folder, six subfolders, the brief |
| 1 | Speaker kit | Drive | Drafts the speaker pitch (a person sends it) |
| 1 | Event setup | Contrast | Creates the event, schedules the wrap-up |
| 1 | HubSpot setup | HubSpot | Form, landing page, two workflows, registrant lists |
| 1 | ICP segments | HubSpot | Audience turned into filters with real counts. **Needs approval** |
| 1 | Apollo plan | Apollo | Top-up lists planned, not pulled. **Needs approval** |
| 1 | Copy and UTMs | Drive | UTM sheet, CopyDoc with 9 email drafts. **Needs approval** |
| 1 | Team advocacy | Drive | LinkedIn posts for the team |
| 2 | Build segments | HubSpot | The team builds the approved segments |
| 2 | Pull Apollo lists | Apollo | Runs only after approval, because it spends credits |
| 2 | Load emails | Contrast | Loads the 9 approved emails |
| Scheduled | Daily promo report | Slack | Registrations, sources and ICP fit each morning |
| Scheduled | Post-event wrap-up | Drive | Recap, repurposed content and report, 9am next working day |

## Safety rules

- Round 1 creates internal drafts only.
- Anything that goes out or spends credits waits for a person to approve it.
- "Request changes" sends a doc back to be revised, then it returns for approval.
- Messages to speakers are drafted, never sent automatically.

## Expected outcomes

- **Faster setup.** Round 1 takes about 20 to 40 minutes instead of a day of clicking through six tools.
- **One view of every campaign.** Anyone can see what's done, what's next and what's waiting on them.
- **Decisions anyone can make.** Approvals sit on the platform, not in one person's session.
- **Clear ownership.** Every to-do has an assignee and a status.
- **Every file in one place.** Files the skills create are listed automatically, and the team can add their own.
- **Fewer mistakes.** The same steps run the same way every time, from fixed templates.
- **No surprises.** Nothing goes out or spends credits without a person approving it.
- **More time for the good part.** The team focuses on topics, content and guests.

## Tools

Claude (skills and a scheduled runner), HubSpot, Contrast, Apollo, Google Drive, Slack, and a single-page front end.

## About this repo

I built the original at UnlikelyAI. This is a rebuilt demo: the campaigns, people and links are fictional, and the runner is simulated in the browser so you can watch it work. No company code, data or customer information is included.

To run it, open `index.html` in a browser. No install needed.
