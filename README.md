# Jira from scratch: a design document

How I would build Jira Service Management for an entire company if I were handed
a blank page, with the IT operations project designed in full depth. This is the
one document in my from-scratch series that is mostly memoir: I led a
Zendesk-to-JSM migration as a 3 to 4 month program, team by team, discovery
through configuration through live training, and I administered what we built.

Siblings: [iam-from-scratch](https://github.com/emiliorobles24/iam-from-scratch) ·
[mdm-from-scratch](https://github.com/emiliorobles24/mdm-from-scratch) ·
[n8n-support-ops](https://github.com/emiliorobles24/n8n-support-ops) ·
[okta-as-code](https://github.com/emiliorobles24/okta-as-code)

The scenario: a 1,000 to 3,000 person company. Engineering already lives in Jira
Software. IT, HR, Finance, Legal, and Facilities all take requests through email,
Slack DMs, and hallway ambushes. Nobody can say what work is in flight, SLAs are
vibes, and audit season is archaeology.

## The architecture at a glance

```mermaid
flowchart TD
    USERS[Employees] -->|one front door| PORTAL[Help center portal]
    SLACK[Slack intake] --> PORTAL
    EMAIL[Email intake] --> PORTAL
    PORTAL --> IT[IT Operations desk]
    PORTAL --> HR[HR desk]
    PORTAL --> FIN[Finance desk]
    PORTAL --> FAC[Facilities and Legal desks]

    subgraph ITOPS[Inside the IT Operations desk]
        RT[Request types from ticket DATA] --> Q[Queues: triage rules + severity]
        Q --> SLA[SLAs with proactive at-risk alerting]
        Q --> AUTO[Automation: assignment, nudges, approvals]
        AUTO --> APPR[Workday-fed access approvals with data-owner sign-off]
    end

    IT --> KB[Knowledge base: every resolved escalation becomes an article]
    IT --> ENG[Linked escalations to engineering Jira]
    WD[Workday / HR feed] --> APPR
    OKTA[Okta SSO and groups] --> IT
    ASSET[Asset source of truth] --> IT
    IT --> METRICS[Monthly metrics to leadership]
```

## 1 · Service management is a product, and the teams are your customers

The rollout that works is not "install JSM, invite everyone." Each service team
gets treated like a customer with a discovery phase: what do you get asked for,
how does it arrive today, what does done mean, what do you wish you could stop
doing by hand. Configuration comes after those answers, never before. The portal
is one front door for employees; behind it, each team runs its own desk with its
own request types, queues, and SLAs. Employees should never need to know which
team owns a request to ask for it.

## 2 · The IT operations desk, in depth

### Request types come from ticket data, not the org chart
Before designing a single form, pull six months of history and rank ticket
categories by volume. The noisy classes get first-class request types with
structured forms; the noisiest of all (access requests, lifecycle events,
hardware) get automation behind them, not just forms in front of them. This is
the deflection analysis that drove my automation roadmap: the queue tells you
what to build.

### Queues are triage rules made visible
Severity classification and handoff protocols are decided once, as policy, and
encoded as queues: incoming triage, at-risk SLA, waiting on customer, waiting on
engineering, VIP/executive. An agent looking at queues should never have to ask
"what should I work on next."

### SLAs that alert before breach, not after
Targets by priority with per-region business-hours calendars. The part that
changed our numbers was not the targets, it was proactive alerting: a Slack alert
fires when a ticket burns 75% of its SLA, escalates at 90%, and names an owner.
That program took compliance from 75% to 95%+ in two weeks, and the metrics went
to the CTO monthly. SLAs nobody watches are decoration.

### Automation rules that earn their keep
Auto-triage by request type, balanced assignment, stale-ticket nudges with the
next action attached, auto-linking to engineering issues with business impact
carried over, and closing the loop back to the requester. Anything that fires
twice a day by hand becomes a rule; the event layer for cross-system work
(identity, MDM, notifications) lives in workflows
([n8n-support-ops](https://github.com/emiliorobles24/n8n-support-ops)) rather
than stretching Jira automation past what it is good at.

### Approvals with an audit trail
The access-request pattern I built in production: a Workday-fed approval workflow
where every grant requires the data owner's sign-off and leaves a permanent
record of who asked, who approved, and when. Auditors stop scheduling meetings
with you when the answer is a JQL filter.

### Knowledge is part of the workflow, not a side project
The operating rule: every resolved escalation becomes a knowledge-base article or
updates one. The portal suggests articles at intake, which is where deflection
actually happens. Runbooks live next to the queues that need them.

### Assets stay linked to the truth
Hardware requests and incidents link to the asset record. The asset system is
kept honest by reconciliation
([mdm-compliance-dashboard](https://github.com/emiliorobles24/mdm-compliance-dashboard)),
so the ticket about a laptop and the truth about that laptop never diverge.

## 3 · The company-wide rollout, as a program

The sequence that worked for me, run as a 3 to 4 month program:

1. **IT first.** IT is the reference implementation and earns the credibility to
   ask other teams to change how they work.
2. **One team at a time.** Discovery, configure with them, migrate their open
   work, then live training in both formats (a real session in a theater plus
   Zoom for remote), then a hypercare window where their questions get answered
   in minutes.
3. **Adoption is measured, not assumed.** Per team: portal usage vs. back-channel
   requests, time to first response, requester satisfaction. A team that slides
   back to DMs is telling you the configuration missed their reality; go back to
   discovery, do not lecture them about process.
4. **Migration decisions stated up front:** open tickets migrate, closed history
   stays readable in the legacy tool until the retention date, and the legacy
   intake gets an auto-reply with the new front door. Dual-run windows are kept
   short; long parallel operation trains people to ignore the new system.

## 4 · Governance, or how Jira instances rot

Jira dies by a thousand custom fields. The protections: shared workflow,
permission, and notification schemes with a small approved catalog; project
templates for new desks; a naming convention; a tiny change process for
scheme-level edits (a request type, ironically); and a quarterly cleanup pass
that retires unused fields and automations. Admin rights stay with a small
platform group; team leads get project-level control inside the guardrails.

## 5 · Integrations

Okta for SSO and group-driven permissions (desk membership managed by the same
groups that manage everything else: see
[iam-from-scratch](https://github.com/emiliorobles24/iam-from-scratch)). Slack
two-way, because meeting people where they ask is cheaper than retraining them.
The HR feed drives lifecycle request creation automatically. Webhooks out to the
event layer for anything that touches other systems.

## 6 · Metrics that leadership actually reads

Operational: volume by category, first response, resolution, SLA compliance,
deflection rate, CSAT. Programmatic: adoption per team, back-channel leakage,
knowledge-base hit rate. Reported monthly, one page, with one narrative
paragraph on what changed and what we are doing about it. I reported these to
the CTO and department heads monthly; the discipline of writing the paragraph
is what keeps the dashboard honest.

## 7 · The first 90 days

1. **Weeks 1-2:** ticket-history analysis, team discovery interviews, portal
   information architecture, governance guardrails agreed.
2. **Weeks 3-6:** IT desk live with data-driven request types, queues, SLAs with
   proactive alerting, and the first three automations aimed at the noisiest
   categories. Legacy intake redirected.
3. **Weeks 7-12:** two more teams onboarded with the full playbook, approval
   workflows live for access requests, knowledge rule enforced, first monthly
   metrics page shipped to leadership.

Success at 90 days: employees use one front door without thinking about it,
agents work from queues instead of anxiety, at-risk tickets get caught before
breach, and the noisiest request category from week 1 has an automation behind it.

## Honest scope

The migration program, JSM administration, SLA program with proactive alerting,
the Workday-fed approval workflow, the knowledge rule, and the monthly executive
reporting are things I built and ran in production at a 1,000+ person public
company. Full ITIL change/problem-management module rollouts and the Assets
module at depth are designs I would pressure-test first; I am ITIL 4 certified
and treat it as a menu to adapt, not a ceremony to perform.
