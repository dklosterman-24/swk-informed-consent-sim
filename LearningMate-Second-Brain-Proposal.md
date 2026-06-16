# LearningMate Second Brain — Project Proposal

**Prepared for:** LearningMate Internal Strategy
**Date:** June 16, 2026
**Status:** Draft for Review

---

## Executive Summary

LearningMate faces a growing production bottleneck: large, varied client content inputs take too long to turn into learning deliverables. The team does repetitive, knowledge-intensive work without a shared institutional knowledge base to build from. This proposal outlines a team **Second Brain** system — a structured, AI-augmented knowledge architecture that accelerates production, enforces consistency, and preserves institutional knowledge across projects and team members.

The recommended solution is a **Three-Tier Hybrid Model** combining per-client project isolation with a shared organizational knowledge layer and individual personal brains that build curation habits from the ground up.

---

## The Problem We're Solving

- **Production bottleneck:** Client data inputs (PDFs, recordings, PowerPoints, LMS exports) arrive in bulk and take significant time to process into usable learning frameworks
- **Repetitive rework:** Core processes — needs analysis, content structuring, storyboarding, scripting — are repeated from scratch on every project rather than built on reusable scaffolding
- **Knowledge loss:** Institutional knowledge lives in individuals' heads or scattered files; when team members leave, that knowledge leaves with them
- **Inconsistent output:** Without a shared reference layer, deliverable quality and tone vary by designer
- **Slow onboarding:** New team members have no structured way to absorb LearningMate methods, client context, or process standards
- **Pre-sales inefficiency:** Relevant past work and capabilities aren't quickly accessible when building proposals

---

## Options Evaluated

### Option 1: Centralized Org-Wide Brain

A single knowledge base serving all teams, projects, and clients on shared infrastructure.

**Pros:** Maximum cross-pollination; single maintenance burden; consistent retrieval quality

**Cons:** Client data isolation nearly impossible without complex permissioning; political ownership questions; single point of failure; hard to maintain quality at scale

---

### Option 2: Per-Client Brain with Shared Org Layer ✅ *Selected*

Each client engagement gets an isolated brain. A separate org brain holds internal LearningMate knowledge. Two-layer retrieval: client brain first, then org brain.

**Pros:** Clean client data isolation; org layer enables cross-team sharing; natural ownership model; archives cleanly at engagement end

**Cons:** More operational overhead; org brain needs curation discipline; cross-layer retrieval adds complexity

---

### Option 3: Federated Team Brains

Each team maintains its own brain wherever they choose.

**Pros:** High team autonomy; low central dependency; easy to experiment

**Cons:** Massive inconsistency; knowledge dies when people leave; no cross-team structure; client data discipline impossible to enforce

---

### Option 4: Individual Brains + Team Curation Layer ✅ *Selected*

Each person maintains their own brain. A periodic distillation process promotes insights to the team layer.

**Pros:** Higher knowledge quality (human-filtered); respects individual working styles; personal brain builds curation habits

**Cons:** Curation burden gets skipped under pressure; slowest to build; hardest to automate

---

## Recommended Solution: Three-Tier Hybrid (Options 2 + 4)

The recommended architecture blends the client isolation of Option 2 with the bottom-up knowledge building of Option 4.

### Tier 1 — Personal Brain (Individual)

Each team member maintains their own working knowledge base: effective techniques, prompts that worked, personal process notes, client observations. Low friction — grows naturally as they work.

- **Owner:** The individual
- **Lives in:** Personal Claude Project, Notion private space, or Obsidian vault
- **Purpose:** Personal productivity; habit formation; contribution pipeline to Tiers 2 and 3

### Tier 2 — Project Brain (Per-Client Engagement)

An isolated, scoped environment per client. Contains all client-specific materials: content inputs, SME transcripts, terminology, brand voice, learning objectives, course outlines.

- **Owner:** PM or account lead for that engagement
- **Lives in:** Dedicated Claude Project per client
- **Purpose:** Production acceleration for that engagement; archived or handed off at close
- **Access:** Project team only — no cross-client visibility

### Tier 3 — Org Brain (LearningMate)

The institutional layer: instructional design frameworks, prompt libraries, deliverable templates, storyboard structures, pre-sales language, lessons learned, process standards.

- **Owner:** Designated Knowledge Lead (rotates quarterly or assigned permanently)
- **Lives in:** Shared Notion workspace + curated Claude Project
- **Purpose:** Reusable scaffolding that compounds in value over time; competitive differentiation
- **Access:** All team members

---

## How It Works in Practice

### Ingestion Pipeline (New Client Engagement)

When an engagement begins, all client materials go through a four-step intake:

**Step 1 — Receive & Convert**

| Format | Process |
|---|---|
| PDFs, Word docs | Attach to Claude Project or extract text |
| PowerPoint decks | Convert to text or attach directly |
| SME recordings | Transcribe via Zoom/Granola → structured notes |
| LMS exports (SCORM, xAPI) | Extract content layer; discard runtime packaging |

**Step 2 — Structured Extraction**

All materials run through the standard extraction prompt (see below). Raw files stay in Google Drive as reference; the structured output becomes the queryable Project Brain.

**Step 3 — Gap Flagging**

Claude identifies what's missing before production begins: undefined audience, unclear objectives, missing prerequisites, content coverage gaps. Surfaces at kickoff — not three weeks in.

**Step 4 — Project Brain is Live**

Team members query the brain directly during production.

---

### Standard Extraction Prompt

```
You are processing onboarding materials for a new client engagement.
From all provided documents, extract and structure the following:

AUDIENCE: Target learner profile, existing knowledge level, role/context
OBJECTIVES: Stated and implied learning objectives; measurable outcomes
CONTENT INVENTORY: Topics covered, depth, sequence
GAPS: Missing information, unclear areas, content needing SME input
TERMINOLOGY: Client-specific language, acronyms, brand terms
TONE & VOICE: Communication style, formality level, brand guidelines
CONSTRAINTS: Compliance requirements, accessibility needs, platform 
             restrictions, timeline
RED FLAGS: Contradictions, ambiguities, or information needing clarification 
           before production begins

Format each section with clear headers. Flag confidence level 
(high/medium/low) for any inferred items.
```

---

### Daily Runtime — How the Team Uses It

**Learning Designers**
- Open Claude with the Project Brain context loaded
- Query: "What are the stated learning objectives for Module 3?" or "What terminology does the client use for X?"
- Generate first-draft storyboards, scripts, or assessments using Org Brain templates + Project Brain client context
- Human-in-the-loop checkpoint: review and refine AI output before it moves to the next stage

**Project Managers**
- Use Project Brain to generate status summaries, scope checks, content gap reports
- Use Org Brain for standard timelines, scope templates, estimating frameworks

**Pre-Sales**
- Query Org Brain for relevant past approaches, capability statements, sample structures
- Faster, more accurate proposals built on real precedent

**New Team Members**
- Org Brain is their onboarding document: process standards, methods, how LearningMate works
- Get up to speed in hours, not weeks

### Human-in-the-Loop Checkpoints

Every AI output passes through a defined review gate before moving forward:

1. **Extraction review** — PM validates structured extraction at project kickoff
2. **Storyboard review** — LD reviews before script stage
3. **Script review** — Before production/development
4. **Final review** — Before client delivery

> AI accelerates; humans approve. The brain does not replace judgment — it compresses the time needed to apply it.

---

## Use Cases This Solves For

| Use Case | How the Brain Helps |
|---|---|
| Processing large client content dumps | Structured extraction on ingestion; queryable in minutes, not days |
| Building storyboards and scripts | Start from Org Brain templates + client context, not a blank page |
| Maintaining voice/tone consistency | Brand and tone profile lives in Project Brain; always accessible |
| Onboarding new designers | Org Brain as structured onboarding; process mastery in hours |
| Pre-sales proposals | Query Org Brain for precedent; faster, more credible proposals |
| SME interview follow-up | Transcripts ingested; key insights extracted and searchable |
| Mid-project scope changes | Project Brain holds full content map; impact analysis is fast |
| End-of-project retrospectives | Lessons learned promoted from Project Brain to Org Brain |
| Consistent output across designers | Shared templates + shared context = less variation |
| PM status reporting | Query project state; auto-draft status updates |

---

## Problems This Can Solve

- Production bottleneck on content-heavy projects
- Knowledge leaving with departing team members
- Inconsistent deliverable quality across designers or projects
- Slow project startup and client onboarding
- Difficulty scaling without proportional headcount increase
- Pre-sales taking too long to build compelling proposals
- Repeated rework of standard frameworks
- Context loss between meetings and work sessions
- Difficulty estimating scope on complex or ambiguous projects

---

## Technology Stack

| Tool | Role |
|---|---|
| Claude Projects | Project Brain per client; Org Brain query interface |
| Google Drive | Raw file storage; source of truth for source documents |
| Notion | Org Brain structured knowledge base; team-editable living documents |
| Zoom / Granola | SME recording transcription → automatic ingestion pipeline |
| Obsidian / personal tool | Personal Brain (Tier 1) |

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Client data in AI tools | Review contractual AI use clauses per engagement; Claude Enterprise for stronger data protections; internal process only |
| Quality decay in Org Brain | Designated Knowledge Lead; quarterly curation sprints; contribution standards |
| Low adoption | Personal brain first — team benefits directly before contributing to shared layer |
| Knowledge bus-factor on client brain | PM owns it; documented handoff process at engagement close |
| Over-reliance on AI output | Human-in-the-loop checkpoints at every stage |

---

## Implementation Plan

### Phase 1 — Foundation (Weeks 1–4)

**Goal:** Prove the model on one live engagement

- Select 1–2 active client projects as pilots
- Stand up dedicated Claude Projects for each
- Run ingestion pipeline on existing client materials
- Run standard extraction prompt; validate output with PM
- Document what worked, what broke

**Owner:** Dan + one learning designer
**Investment:** ~4 hours setup; ~1 hour/week maintenance

---

### Phase 2 — Org Brain Build (Weeks 5–10)

**Goal:** Build the reusable layer while the pilot runs

- Identify LearningMate's most reusable assets: LD frameworks, storyboard templates, process standards, estimating tools
- Migrate and structure into Notion Org Brain
- Build prompt library from prompts that worked in Phase 1
- Designate initial Knowledge Lead

**Owner:** Knowledge Lead + input from full team
**Investment:** ~2 hours/week team; ~4 hours/week Knowledge Lead during buildout

---

### Phase 3 — Team Rollout (Weeks 11–16)

**Goal:** Full team adoption with personal brains

- Train team on the three-tier model (2-hour session)
- Each team member stands up personal brain (tool of their choice)
- Establish contribution norms: what gets promoted to Org Brain and when
- Run first quarterly curation sprint
- Pre-sales team gets access to Org Brain query interface
- Retrospective on Phase 1 pilots; document velocity delta

**Owner:** All team
**Investment:** 2-hour team training session; ~30 min/week individual maintenance

---

## Success Metrics

- **Time from client materials received → production-ready context:** target 50% reduction
- **Storyboard first-draft time:** target 30% reduction
- **New designer onboarding time:** target 40% reduction
- **Pre-sales proposal build time:** target 25% reduction
- **Qualitative:** Team confidence in consistency and output quality

---

## Immediate Next Steps

1. Identify pilot project and PM lead *(this week)*
2. Set up first Claude Project; run ingestion test on real client materials
3. Validate and refine the standard extraction prompt
4. Schedule team intro session
5. Designate Knowledge Lead

---

> ⚠️ **Note:** This proposal reflects internal process strategy. Client data handling should be reviewed against specific contractual AI use terms per engagement prior to ingestion into any AI tool.

---

*Drafted June 16, 2026 | LearningMate Internal Strategy*
