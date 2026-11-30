# Valgist Marketing Strategy — nimbuztech

> Source of truth for direction. Converts installed marketing skills into a single coherent strategy with named owners, typed inputs/outputs, and a deterministic flow.

## 1. Strategic intent

nimbuztech sells one accountable digital partner to SMBs, startups, founders, recruiters, real-estate agencies, e-commerce stores, and white-label agencies. The factory (Mira Solis, operator) turns every client brief into a campaign moving through four pillars: Acquisition (14 specialists), Conversion (6), Retention (5), Operations (6).

North-star metric: qualified enquiries (not follower count, not rankings). Rankings are a means; enquiries are the goal.

## 2. Skill-to-station map (bill of materials)

### Acquisition
A1 market-researcher -> market brief | A2 seo-engine -> keyword set + SEO brief | A3 content-writer -> draft | A4 social-organic -> calendar | A5 paid-search -> search build sheet | A6 paid-social -> Meta/LinkedIn/TikTok build | A7 pr-communications -> press release | A8 influencer-manager -> creator shortlist | A9 affiliate-partnerships -> program design | A10 podcast-audio -> episode plan | A11 event-webinar -> run-of-show | A12 abm-engine -> account dossier | A13 video-marketer -> script | A14 localization-engine -> transcreated kit

### Conversion
B1 copywriter -> copy variants | B2 landing-page-builder -> page + tracking | B3 cro-optimizer -> A/B spec + ICE backlog | B4 lead-gen-crm -> scoring + routing | B5 product-marketer -> positioning | B6 ecommerce-marketer -> feed + listing copy

### Retention
C1 email-lifecycle -> email flow | C2 marketing-automation -> n8n workflow | C3 reputation-manager -> review responses | C4 community-manager -> engagement calendar | C5 sms-messaging -> SMS with consent + quiet hours

### Operations
D1 brand-strategist -> Brand Kit draft | D2 marketing-director -> quarterly plan + work orders | D3 analytics-engine -> weekly digest | D4 compliance-guard -> compliance report | D5 creative-designer -> creative spec | D6 budget-planner -> spend model + guardrails

### Shared procedures
S1 find-in-knowledge | S2 capability-check | S3 brand-kit-check | S4 compliance-gate | S5 save-to-knowledge | S6 work-order | S7 handoff-brief | S8 remember-this | S9 batch-fanout | S10 promote-to-brain

## 3. Deterministic campaign flow

INPUT brief -> S1 find-in-knowledge -> D2 marketing-director (work order w/ owner + KPI) -> Owner station A-D (draft to 07-agent-outputs/) -> S3 brand-kit-check -> S4 compliance-gate -> S5 save-to-knowledge -> D1/D4 promote-to-brain -> Distribution (postiz 28+ channels / GWS / client handoff) -> D3 analytics-engine (weekly digest) -> weekly-retro (feeds next loop INPUT).

Output contract per campaign: work order, draft, compliance PASS/FAIL report, final promoted asset in category folder.

## 4. Rules

1. One owner per station.
2. No invented data — capability-check first, else `[AWAITING DATA — source, date range]`.
3. Brand before outbound.
4. Compliance before publish (PASS required).
5. Brain is read-only; promotion via Marketing Director only.
6. Every output files to a path — a deliverable that lives only in chat did not happen.
7. The loop closes — weekly-retro reallocates before next intake.

## 5. Skill inventory

44 shared+profile procedures via valgist-skills MCP + CLI. Shared (9): brand-kit-check, build-mini-app, capability-check, compliance-gate, find-in-knowledge, handoff-brief, remember-this, save-to-knowledge, work-order. Per-profile (35): 31 specialists plus batch-fanout, promote-to-brain, quarterly-plan, route-work, weekly-retro.
