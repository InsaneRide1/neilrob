---
title: iMail and DocWeb redesign
summary: Two legacy mail products, one self-serve BizHQ+ experience. I led the research and the team, turning a redesign nobody could scope into a dated plan leadership could commit to.
outcome: The MVP was defined in under a month instead of six or more, and a speculative mid-2028 ship became a dated roadmap with design starting June 2026.
depth: case-study
discipline: ux
client: KUBRA
years: 2025–2026
role: UX design team lead
team: UX design, UX writing, UI and research
tags: [Team leadership, Research program, Roadmapping, Estimation]
order: 0.25
caseStudyLabel: UX leadership case study
highlights:
  - { value: '< 1 month', label: 'To define the MVP, against six months or more' }
  - { value: '23', label: 'Discovery sessions with KUBRA staff and clients' }
  - { value: '70', label: 'Research-backed recommendations' }
  - { value: '10', label: 'Design sprints for nine MVP features' }
cover: ./images/imail/hero.webp
coverAlt: "A sample Riverside Utilities water and sewer bill rising from the bottom of a green background, with the legacy flow map faintly behind it"
coverPosition: 50% 35%
---

<p class="cs-kicker">Clients had access to a powerful mail tool, but it was so hard to use that KUBRA staff ran it for them. Leadership wanted it redesigned and self-serve, and nobody could say how big that job was. My job was to make it plannable.</p>

## Overview

> **My role:** UX design team lead
>
> **Team:** UX design, UX writing, UI and research
>
> **Partners:** Product leadership, Service Delivery, Client Success and Engineering

iMail is where KUBRA's clients design their printed bills and set up targeted messaging. DocWeb is the portal where they monitor and manage production jobs. Together they send 500 million mail pieces a year, for a company whose customer experience suite reaches more than 40% of households in the U.S. and Canada.

I set the problem definition, ran the research program, directed the flow mapping, built the roadmap and sprint plan, produced the estimate, held engineering checkpoints and owned the deliverables.

<div class="cs-learn cs-four-up cs-wide">
  <div><span>Define</span><strong>Framing the problem.</strong><p>Aligned leadership on what success meant before any design started.</p></div>
  <div><span>Research</span><strong>Running the program.</strong><p>Four studies, sequenced ahead of the design work each one informs.</p></div>
  <div><span>Plan</span><strong>Building the roadmap.</strong><p>A dated delivery timeline for leadership, and a sprint plan the team could run.</p></div>
  <div><span>Estimate</span><strong>Sizing it honestly.</strong><p>Firm dates for what we understood, and named unknowns for what we didn't.</p></div>
</div>

## The challenge

Clients couldn't run their own mail campaigns, so KUBRA staff did it for them. The goal was to take a tool clients already had, but always relied on Service Delivery to operate, and make it completely self-serve.

The products were part of the problem. To finish a single mail job, clients bounced between two separate products, and the work ultimately spanned three systems.

<div class="cs-merge cs-merge3 cs-wide" role="img" aria-label="Diagram: one mail job was split across iMail for design and targeting, DocWeb for production jobs, and Service Delivery staff who did most of the setup. The goal was one self-serve BizHQ+ experience.">
  <div class="cs-merge-in">
    <div><p class="eyebrow">iMail</p><strong>Design documents and set up targeted messages</strong></div>
    <div><p class="eyebrow">DocWeb</p><strong>Monitor and manage production jobs</strong></div>
    <div class="cs-merge-staff"><p class="eyebrow">Service Delivery</p><strong>Did most of the setup, even after extensive client training</strong></div>
  </div>
  <div class="cs-merge-out"><p class="eyebrow">The goal</p><strong>One self-serve experience in BizHQ+</strong></div>
</div>

<ul class="stats-row cs-stats cs-wide">
  <li><strong>3</strong><span>Systems behind a single mail job</span></li>
  <li><strong>≤ 50</strong><span>Baseline System Usability Scale (SUS) score</span></li>
  <li><strong>500M</strong><span>Mail pieces a year through iMail</span></li>
</ul>

Leadership wanted three answers. Where should the product sit in the platform? What would design cost? How soon could design be ready for development?

The real obstacle was that the scope was too big for anyone to give a reliable roadmap or estimate. Leadership's own early research put work starting in fall 2026 and shipping in mid-2028, but that plan wasn't based on a defined scope or on user research.

<blockquote class="cs-quote"><p>Expert operators were hiding a design problem, and more training wasn't fixing it.</p></blockquote>

## Leading the framing

My first leadership move was making the case to leadership for defining the problem together before design began, so the team would be solving the right one.

<div class="cs-learn cs-four-up cs-wide">
  <div><span>01</span><strong>Reframed the goal.</strong><p>From “improve the interface” to “let clients create their own communications with little or no internal help.” Every later decision had a test to pass.</p></div>
  <div><span>02</span><strong>Asked before designing.</strong><p>Which core areas to deliver, who the users were and what timeline was needed.</p></div>
  <div><span>03</span><strong>Used the data we had.</strong><p>Analytics already showed the most-used functions, so they set the MVP benchmark and research went to understanding people.</p></div>
  <div><span>04</span><strong>Split capability from reality.</strong><p>What the product could do, versus what clients could actually get done.</p></div>
</div>

That last split is what made the work targetable.

<div class="cs-compare3 cs-wide cs-two" role="group" aria-label="What the product could do compared with what clients could actually get done">
  <div class="cs-lane">
    <p class="cs-lane-label">What the product could do</p>
    <ol><li>Design bills and communications</li><li>Target messages to the right customers</li><li>Run onsert and insert campaigns</li><li>Monitor production jobs</li></ol>
  </div>
  <div class="cs-lane good">
    <p class="cs-lane-label">Where clients actually stalled</p>
    <ol><li class="bad">Waiting weeks on business rules</li><li class="bad">Mixing up PREP and PROD</li><li class="bad">Rebuilding campaigns by hand</li><li class="bad">Chasing approvals outside the tool</li></ol>
  </div>
</div>

## Leading research

I ran research as a program, not a one-off study. Four studies were sequenced ahead of the design work each one informs.

First, the team audited the current product, so we understood what the tool did before talking to anyone. A UX designer on my team mapped every menu and flow under my direction.

<div class="cs-sketch-pair cs-wide">
  <figure><a href="/case-studies/imail/journey-audit.webp" class="zoom cs-zoom"><img src="/case-studies/imail/journey-audit.webp" alt="Abstract view of the audit board: each legacy menu mapped screen by screen, with a user flow chart beneath" width="1600" height="998" loading="lazy" /></a></figure>
  <figure><a href="/case-studies/imail/flow-audit.webp" class="zoom cs-zoom"><img src="/case-studies/imail/flow-audit.webp" alt="Abstract view of one menu's user flow chart: top-level menu items branching into date searches, list and calendar views, report categories and setup managers" width="1400" height="879" loading="lazy" /></a></figure>
  <figcaption>The audit: every legacy menu mapped screen by screen, then charted as user flows. Shown blurred.</figcaption>
</div>

Then we interviewed clients and internal staff. The tool was so complex that no single group saw the whole process. Clients knew their goals, and staff knew how the work actually got done. Interviewing both was a deliberate call, and it's what made the picture complete.

<div class="cs-learn cs-four-up cs-wide">
  <div><span>Discovery</span><strong>Application setup</strong><p>23 sessions: 15 staff across 6 teams, 8 clients across 6 organizations. Defined the MVP problem space.</p></div>
  <div><span>Platform</span><strong>Navigating to BizHQ+</strong><p>14 staff, with interviews, a group session and a card sort. Found that seamless login, not a link, gates adoption.</p></div>
  <div><span>Insert / Onsert</span><strong>Mid-month override</strong><p>A client interview and screen walkthrough with an energy utility's campaign team. Test plan in draft.</p></div>
  <div><span>Usability</span><strong>Onsert and terminology</strong><p>A prototype test with about 10 onsert-using clients. Recruiting, and the first measure against the SUS baseline.</p></div>
</div>

From those interviews we built a process storyboard, a service blueprint and a journey map of job setup across all three systems. Together they showed what clients were trying to get done end to end, and where they stalled and handed work to Service Delivery.

<ul class="stats-row cs-stats cs-wide">
  <li><strong>168</strong><span>Verbatim quotes synthesized</span></li>
  <li><strong>17</strong><span>Headline pain points, rated by severity</span></li>
  <li><strong>9</strong><span>Themes</span></li>
  <li><strong>70</strong><span>Recommendations</span></li>
</ul>

We folded new requests into existing studies instead of adding more. UX Writing's terminology proposal, for example, was tested inside the Onsert study, on real screens. And we turned findings into levers for both product and design: every task a client can't finish becomes Service Delivery work, infrequent users want guidance, and power users want their flexibility kept.

<div class="cs-insight">
  <p class="cs-insight-label">The turning point</p>
  <p>The audit showed what the tool could do. The storyboard showed what clients needed to get done. Paired with analytics on the most-used functions, that gap narrowed a sprawling three-system product to nine MVP features, defined in under a month instead of six or more.</p>
</div>

## Planning and roadmap

I gave leadership two views of one plan: a dated delivery timeline they could commit to, and a sprint breakdown the team could run.

<figure class="cs-gantt cs-wide" aria-label="MVP delivery timeline, October 2025 to December 2026">
  <div class="cs-gantt-axis" aria-hidden="true"><span style="--p:0">Oct ’25</span><span style="--p:21.4">Jan ’26</span><span style="--p:42.9">Apr</span><span style="--p:64.3">Jul</span><span style="--p:85.7">Oct</span><span style="--p:100">Dec</span></div>
  <div class="cs-gantt-row"><strong>Stakeholder audit evaluations</strong><div class="cs-gantt-track"><span class="cs-gantt-bar muted" style="--s:0;--e:28.6"><em>Oct to Jan</em></span></div></div>
  <div class="cs-gantt-row"><strong>User interviews, service blueprint and flow mapping</strong><div class="cs-gantt-track"><span class="cs-gantt-bar muted" style="--s:42.9;--e:64.3"><em>Apr to Jun</em></span></div></div>
  <div class="cs-gantt-row"><strong>UX, UX writing and UI</strong><div class="cs-gantt-track"><span class="cs-gantt-bar accent" style="--s:59.3;--e:97.5"><em>Jun 10 to Nov 20</em></span></div></div>
  <div class="cs-gantt-row"><strong>Research</strong><div class="cs-gantt-track"><span class="cs-gantt-bar soft" style="--s:59.3;--e:97.5"><em>Usability tests</em></span></div></div>
  <div class="cs-gantt-row"><strong>Development and QA</strong><div class="cs-gantt-track"><span class="cs-gantt-bar dark open" style="--s:66;--e:100"><em>From Jul 8, 2026</em></span></div></div>
  <figcaption>The delivery timeline. Development started about a month into design sprints, instead of waiting for a full handoff.</figcaption>
</figure>

The redesign was staged into releasable pieces, in a build order set by the flow mapping. Research was scheduled ahead of the features it informs, so each milestone carried testing aimed at the steps where clients handed work back to Service Delivery.

<figure class="cs-sprints cs-wide" aria-label="Sprint plan: ten design sprints from June 10 to November 20, 2026">
  <ol>
    <li class="r"><span>6/10–6/24</span><strong>Navigation</strong><em>Navigation study</em></li>
    <li class="r"><span>6/24–7/8</span><strong>Onsert inventory</strong><em>Usability test</em></li>
    <li><span>7/8–7/22</span><strong>Onsert campaigns</strong></li>
    <li class="r"><span>7/22–8/5</span><strong>Insert inventory</strong><em>Usability test</em></li>
    <li><span>8/5–8/19</span><strong>Insert campaigns</strong></li>
    <li class="two"><span>8/19–9/16 · 2 sprints</span><strong>Message inventory</strong></li>
    <li class="r"><span>9/16–9/30</span><strong>Image inventory</strong><em>Usability test</em></li>
    <li><span>9/30–10/14</span><strong>Message campaigns</strong></li>
    <li><span>10/14–10/28</span><strong>UI wrap-up</strong></li>
  </ol>
  <figcaption><b class="dot r" aria-hidden="true"></b> Research milestone. Ten sprints in all, with design complete by November 20, 2026.</figcaption>
</figure>

<figure class="cs-wide cs-plan-img">
  <a href="/case-studies/imail/sprint-plan.webp" class="zoom cs-zoom"><img src="/case-studies/imail/sprint-plan.webp" alt="The working sprint plan board: nine committed features across 10 sprints with UX, UX writing, UI and research markers, ending November 20, 2026, followed by two blocks of about 10 sprints each for MVP items needing research and open scope questions" width="1643" height="252" loading="lazy" /></a>
  <figcaption>The working plan as shared with leadership: estimated sprints first, then the unknowns, kept separate and undated.</figcaption>
</figure>

Before committing any sprints, we settled where the product would sit in the platform. The research showed that iMail's target users, the client teams who set up and manage their own communications, fit best alongside the client management tools inside BizHQ+. So iMail moved under Manage, reached through seamless login.

<figure class="cs-small">
  <a href="/case-studies/imail/platform-menu.webp" class="zoom cs-zoom"><img src="/case-studies/imail/platform-menu.webp" alt="Wireframe of the BizHQ+ platform menu with Service, Manage, Report and Admin, with Manage selected" width="446" height="715" loading="lazy" /></a>
  <figcaption>Where iMail sits: under Manage in BizHQ+.</figcaption>
</figure>

## Estimation

The estimate answered leadership's hardest question: nine MVP features in 10 design sprints, with the unknowns named instead of padded.

The flow mapping broke the work into workstreams small enough to size. Then I set a repeatable sprint model: UX and UX writing in the same sprint, UI one sprint behind, and research scheduled ahead of the feature it informs.

<figure class="cs-cadence cs-wide" aria-label="Sprint model: UX and UX writing work on a feature in the same sprint, UI follows one sprint behind, and research runs ahead">
  <div class="cs-cadence-grid">
    <span class="h"></span><span class="h">Sprint 1</span><span class="h">Sprint 2</span><span class="h">Sprint 3</span>
    <strong>Research</strong><span class="c r">Feature B</span><span class="c r">Feature C</span><span class="c r">Feature D</span>
    <strong>UX + UX writing</strong><span class="c a">Feature A</span><span class="c a">Feature B</span><span class="c a">Feature C</span>
    <strong>UI</strong><span class="c e"></span><span class="c u">Feature A</span><span class="c u">Feature B</span>
  </div>
  <figcaption>The sprint model. Each feature moves down a row each sprint, so the team never waits on a handoff.</figcaption>
</figure>

I also separated committed work from uncommitted work. Engineering joined feasibility checkpoints along the way, so the estimate held up when development started.

<div class="cs-learn cs-wide">
  <div><span>Committed · Dated</span><strong>9 features, 10 sprints</strong><p>Navigation, then Onsert, Insert, Message and Image inventory and campaigns.</p></div>
  <div><span>~10 sprints · Not dated</span><strong>Needs research first</strong><p>Request approval, review and promote, secure email templates and campaigns, and special handling.</p></div>
  <div><span>~10 sprints · Not dated</span><strong>Open scope questions</strong><p>Target, Proofing and Test Managers in BizHQ+, and SMS support. Each had a date for getting an answer.</p></div>
</div>

<blockquote class="cs-quote"><p>Leadership got firm dates for what we understood, and a clear list of decisions needed before the rest could be scheduled.</p></blockquote>

That honesty protected the team from overcommitting.

## Deliverables I oversaw

Each deliverable moved a decision forward for the people who used it.

<div class="cs-table cs-wide">

| For | Deliverable | Decision it enabled |
| --- | --- | --- |
| Leadership | Delivery timeline and sprint roadmap | Budget and a development start date |
| Leadership and PM | Insert prioritization brief | Order of Insert work: promotion clarity, then reuse and clone, then targeted guidance |
| Product and design | Research findings report, journey map and service blueprint | A shared view of where the three systems break the job |
| Product and design | Catalog of 70 recommendations | A backlog grounded in 148 synthesized clusters |
| Design and engineering | MVP flow maps with a staged build plan, plus sample UI with specs | Workstreams, build order, release stages and a ready-for-development handoff |
| Platform team | Navigation handoff deck | Deep link plus single sign-on model for BizHQ+ |
| Research | Three test plans | Testing at the highest-risk steps |

</div>

### One design proof: Onsert

The Onsert redesign answers seven discovery findings directly. Two examples are an environment indicator that makes PREP versus PROD unmistakable, and a guided campaign flow for infrequent users. It's designed and heading into client usability testing.

<figure class="cs-annot cs-wide">
  <div class="cs-annot-img">
    <a href="/case-studies/imail/prep-prod.webp" class="zoom cs-zoom"><img src="/case-studies/imail/prep-prod.webp" alt="Wireframe header of the Statements page in BizHQ+ iMail, with Campaigns and Inventory tabs, search and filters, and a PREP and PROD switch at the top right" width="1440" height="250" loading="lazy" /></a>
    <span class="pin" style="--x:91.5%;--y:36.8%">1</span>
    <span class="pin" style="--x:9.8%;--y:63.2%">2</span>
  </div>
  <figcaption><b>1</b> A clear PREP and PROD switch, so clients always know which environment they're in. <b>2</b> Campaigns and inventory side by side, so a campaign never has to be rebuilt by hand.</figcaption>
</figure>

## Impact

The product outcome is still being measured, so the headline is the planning outcome.

<figure class="cs-gantt cs-plan cs-wide" aria-label="Before and after: leadership's speculative plan started work in fall 2026 and shipped in mid-2028. The research-backed roadmap started design on June 10, 2026 and development on July 8, 2026.">
  <div class="cs-gantt-axis" aria-hidden="true"><span style="--p:0">2025</span><span style="--p:25">2026</span><span style="--p:50">2027</span><span style="--p:75">2028</span><span style="--p:100">2029</span></div>
  <div class="cs-gantt-row"><strong>Speculative plan <small>No defined scope or research</small></strong><div class="cs-gantt-track"><span class="cs-gantt-bar ghost" style="--s:41.7;--e:87.5"><em>Fall 2026 start, mid-2028 ship</em></span></div></div>
  <div class="cs-gantt-row"><strong>Research-backed roadmap <small>Dated and committed</small></strong><div class="cs-gantt-track"><span class="cs-gantt-bar split out" style="--s:18.75;--e:47"><em>Design from Jun 2026</em></span></div></div>
  <figcaption>The plan before and after: discovery in gray, design sprints in orange. Design started June 10, 2026 and development July 8, 2026, months ahead of the original plan.</figcaption>
</figure>

<ul class="stats-row cs-stats cs-wide">
  <li><strong>&lt; 1 month</strong><span>To define the MVP, against the six months or more it could have taken</span></li>
  <li><strong>10 sprints</strong><span>For nine features, with development running alongside design instead of after it</span></li>
  <li><strong>1</strong><span>Platform decision settled: seamless login as the adoption gate</span></li>
  <li><strong>SUS ≤ 50</strong><span>The baseline the Onsert usability study will measure against</span></li>
</ul>

Testing where risk is highest lowers the chance of rebuilding the same hard-to-use experience. That cuts rework, reduces reliance on Service Delivery, and lets the product grow without adding headcount. The stakes are real: one utility saved $41,127 in six months by replacing envelope inserts with onserts, value clients miss when setup is too hard to do themselves.

<div class="cs-insight">
  <p class="cs-insight-label">Where it stands</p>
  <p>The redesign hasn't shipped yet. Onsert is designed and heading into usability testing, with Insert next in a research-backed order. I'll update this page with the SUS results.</p>
</div>

## What this shows about how I lead

<div class="cs-learn cs-wide cs-two-up">
  <div><span>01</span><strong>Define before you design.</strong><p>Asking leadership three questions up front saved months of exploratory work.</p></div>
  <div><span>02</span><strong>An honest estimate beats a confident one.</strong><p>Naming unknowns on the roadmap kept trust when scope shifted.</p></div>
  <div><span>03</span><strong>Put research where the risk is.</strong><p>Testing milestones sit at the steps where clients handed work back to staff.</p></div>
  <div><span>04</span><strong>Design for both users in the room.</strong><p>The Insert brief protected power users while adding guidance for infrequent ones, and scoped out a full wizard on purpose.</p></div>
</div>

<p class="cs-fine">Client names are anonymized. Audit boards are shown blurred, and wireframes use a demo brand.</p>
