# Portfolio Website PRD: The Living City Experience

**Version:** 1.3 — Sunset Reference Scene Direction Added  
**Status:** Draft — Ready for Engineering Kickoff  
**Owner:** Head of Product Design  
**Last Updated:** June 2026  
**Document Type:** Feature PRD / Experience Design Specification

---

## 1. Executive Summary

This document defines the product requirements for a personal portfolio website designed to position its owner as a Product Design Executive and creative leader. The experience departs from conventional portfolio patterns. Instead of static pages and scrollable case studies, it presents an immersive, explorable world called **The Living City**: a surreal, animated environment constructed from original abstract paintings where every interaction triggers transformation.

The product serves a triple function: it is simultaneously a professional showcase, a living demonstration of the owner's product thinking and experiential craft, and a working proof of hands-on AI engineering ability. An embedded custom AI agent, Albot, talks with visitors about the owner's work, and a backend scoring system automatically flags and emails high-value leads as conversations happen — built and shipped solo, using Claude Code.

> **Design philosophy:** This is not a website about work. It is a work in itself — a living prototype that proves the capabilities it claims, including the ability to build with AI.

---

## 2. Problem Statement

### 2.1 Context

Senior product design leaders face a credibility paradox: the higher the role, the further removed from hands-on craft — yet hiring executives at the CPO, CTO, and Founder level want evidence of both strategic authority and creative mastery. A traditional portfolio of scrollable case studies and PDF decks cannot hold both simultaneously without one undermining the other.

### 2.2 Audience Needs by Segment

| Audience | What they need to believe |
|---|---|
| CEO / Founder | This person thinks in systems and can lead product vision at scale |
| CPO / VP Product | This person can own product quality end-to-end, not just design delivery |
| Creative collaborators | This person has genuine artistic identity, not just tool proficiency |
| Press / industry observers | This work is worth writing about — it has a point of view |

### 2.3 Gap in Current Solutions

- Static portfolios communicate work done, not how thinking happens
- Case study sites reward shallow scanning rather than depth of engagement
- No existing personal portfolio at the executive level treats the portfolio itself as the product demo

---

## 3. Goals & Success Metrics

### 3.1 Strategic Goals

| Goal | How We Measure It |
|---|---|
| Establish executive product authority | Inbound contact from C-suite or senior hiring stakeholders within 60 days of launch |
| Differentiate from conventional portfolios | Visitors describe the experience unprompted — qualitative recall in follow-up conversations |
| Demonstrate end-to-end product craft | Average session depth exceeds 4 interactions before exit |
| Create emotional resonance | Direct messages referencing a specific artistic element or easter egg |
| Encourage sustained engagement | Average session duration over 3 minutes; bounce rate under 30% |

### 3.2 Non-Goals

- This is not a general agency or freelance portfolio — it targets senior executive and leadership audiences exclusively
- This is not a blog or thought leadership platform (Phase 1)
- This is not a client-facing work tool — it is a personal brand artifact

---

## 4. Target Audience

### 4.1 Primary Audience

| Segment | Behavioral Profile |
|---|---|
| CEOs / Founders | Time-poor; pattern-match on signal not detail; share remarkable things; emotionally driven at the senior hiring level |
| Hiring executives (CPO, CTO, VP Product) | Evaluate for complementary skills; want proof of strategic range; skeptical of surface-level craft |

### 4.2 Secondary Audience

| Segment | Behavioral Profile |
|---|---|
| Creative collaborators | Curious and exploratory; will share if surprised; value artistic seriousness |
| Design leaders and peers | Competitive awareness; interested in craft innovation; influential via social proof |
| Press / industry observers | Looking for a story angle; need a distinctive hook to write about |

> **Design implication:** Primary audience members spend 30–90 seconds before deciding whether to go deeper. The entry experience must earn extended attention in under 60 seconds.

---

## 5. Experience Principles

These principles govern every design and engineering decision. When trade-offs arise, prioritize in the order listed.

| Principle | Design Implication |
|---|---|
| **1. Exploration over Navigation** | No traditional nav bar in primary flow. Discovery is the UX. Users find content by interacting with the environment, not by reading a menu. |
| **2. Transformation over Static Pages** | Every meaningful interaction must visually change the environment. Nothing should feel like a page load or a scroll. |
| **3. Story over Information** | Content is revealed as a narrative arc — problem, insight, action, impact — not presented as static text dumps or bullet lists. |
| **4. Layered Identity, Never Competing** | Product leadership, artistic expression, and AI engineering (Albot) are presented as one integrated voice. The paintings inform the systems; the systems contain the paintings; Albot proves the engineering is real, not claimed. |
| **5. Clarity Earns Complexity** | Visual richness is earned through clear entry points. Complexity that confuses is a product failure, not an aesthetic statement. |

---

## 6. Feature Specifications

### 6.1 The Living City — Home / Entry Experience

The primary navigation surface. As of v1.3, this is a calm, surreal **3D WebGL scene** built with Three.js and GSAP, targeting a specific visual reference: a soft sunset sky (lavender → dusty pink → peach → gold), a glowing low sun, and four clear glass/crystal forms — a cube, a flattened lens/disc, a four-sided pyramid, and a tall rectangular prism — floating above a still, mirror-like water surface that reflects them cleanly. No traditional navigation exists here — **the city is the menu**. The camera drifts through the scene via lerp-based mouse parallax and scroll, and painting-derived color ultimately drives the sky's environment map rather than serving as flat 2D layers.

#### Entry State Requirements

- WebGL scene initializes immediately on load — the four glass forms, water surface, sun, and cinematic lighting are visible before any interaction
- Minimal UI — no headers, footers, or visible menus at entry
- A single orienting prompt: soft copy that invites exploration without prescribing a path
- Critical render within 2.5 seconds on standard broadband
- A no-WebGL fallback (static image + navigation) is required for browsers/devices without WebGL support

#### Interactive Element Behaviors

| Element Type | Behavior |
|---|---|
| Cube, lens/disc, pyramid, tall prism | Clickable via raycasting — each maps to a project world or About (Contact mapping is an open gap, see Section 12) |
| Water surface | Ambient only — mirrors the forms above it, not interactive |
| Hidden objects | Easter egg triggers — reward curiosity with micro-experiences |
| Sun / bloom highlights | Idle animation state — bloom intensity nudges up slightly during idle |

#### Interaction System

| Trigger | System Response |
|---|---|
| Mouse movement | Continuous, lerp-eased camera parallax — calmer and smaller-range than a typical parallax effect, matching the still mood of the reference |
| Hover (raycast hit) | Subtle emissive glow on the form, label hint, cursor change — low commitment signal |
| Click (raycast hit) | Camera eases toward the form, then a full transition to the destination experience |
| Scroll | Camera moves further into the 3D scene via lerp, bound to scroll progress |
| Idle (8+ seconds) | Bloom intensity nudges up slightly — environment "breathes" |
| Mobile tap | Equivalent to click; parallax range reduced, post-processing and the reflective water tier both disabled on low-end devices |

#### Technical Approach

Four forms use `MeshPhysicalMaterial` with `transmission` enabled for a true glass/crystal look, refracting a procedurally-generated sunset environment map (built via `THREE.PMREMGenerator`, with an owner-painted equirectangular image as the eventual upgrade path). The water surface uses Three.js's own `Water` module for true planar reflection of the forms and sky — falling back to a lighter, non-reflective gradient shader on mobile and low-end devices, since the reflection render pass is the most expensive part of the scene. Cinematic atmosphere comes from a hemisphere light, a warm low-angle directional light with soft shadow mapping, a bloom-catching sun disc, and a post-processing pass (bloom + subtle film grain via Three.js's `EffectComposer`). Camera motion is driven entirely by per-frame linear interpolation (lerp) toward continuously-updated mouse and scroll targets — this produces the "elastic, weightless" feel rather than a mechanical 1:1 input mapping. Full working reference code, including the two-tier water strategy, lives in `01-living-city/3d-scene-implementation.md` in the feature-folder breakdown of this PRD.

---

### 6.2 Project Worlds

Each featured project occupies its own world — a unique visual environment that transforms the entire viewport rather than loading a new page. Projects are not case studies; they are narrative experiences.

#### Per-World Requirements

- Unique visual identity derived from the project's domain — no generic templates
- Narrative structure: Problem Context → Strategic Frame → Execution Highlights → Measurable Impact
- Content revealed progressively through scroll or interaction — no full-page text dumps
- Animated transitions connect narrative stages within the world
- Clear exit and return mechanism to the Living City — accessible but not intrusive

#### Content Architecture per Project World

| Stage | Content Requirements |
|---|---|
| Problem Context | The situation, constraints, and stakes — told as a scenario, not a resume line |
| Strategic Frame | The insight that drove the approach — the thinking, not just the decision |
| Execution Highlights | Selected artifacts (screens, flows, frameworks) with contextual annotation |
| Measurable Impact | Quantified outcomes where available; qualitative signal where not |

> **MVP Scope:** 2–3 project worlds at launch. Prioritize range: one product systems project, one 0-to-1 product build, one cross-functional leadership story.

---

### 6.3 Artistic Integration

Original paintings are not decorative assets — they are structural elements that serve as both visual identity and navigation mechanism.

- Paintings embedded throughout the city environment as building surfaces, sky elements, and ground textures
- Each painting is individually clickable — expanding into a full-screen gallery experience with contextual notes
- Painted textures are used as transition surfaces — the brushstroke becomes the dissolve between states
- The artistic voice provides the color system — all UI colors are derived from the painting palette

---

### 6.4 About Experience

An animated, interactive portrait experience. Entry: clicking the portrait element in the Living City. The portrait morphs — a realistic representation dissolves into an abstract painted version — as biographical content reveals progressively.

#### Content Sections (Revealed Progressively)

- Leadership philosophy — expressed as principles, not biography
- Career arc — key inflection points framed as the strategic choices made, not titles held
- Personal narrative — the intersection of product thinking and artistic practice
- Current focus — what problems are interesting right now

---

### 6.5 Contact Experience

A thematic, fully interactive contact mechanism. The contact surface should feel consistent with the Living City world — not a web form that breaks the illusion.

#### Design Options (Select One at Implementation)

- **Mailbox** — open the mailbox, compose a letter, close and send
- **Phone booth** — pick up the receiver, speak or type a message
- **Paper airplane** — compose and launch; animated flight to submission

#### Functional Requirements

- Working form submission — name, email, message — routed to owner's email
- Submission confirmation — delightful animation state acknowledging receipt
- No raw form fields exposed — all inputs themed within the metaphor

---

### 6.6 Easter Eggs

Hidden interactive elements that reward curiosity and create shareability. Easter eggs should feel like personal signatures — they reveal something true about the owner, not arbitrary novelty.

- Hidden clickable objects in the city trigger micro-experiences: ambient sound, secret rooms, unexpected animations
- Konami code or similar input sequence triggers a special state
- Return visitors see one variation not visible on first visit
- Easter eggs are non-disruptive — they reward exploration but never block the primary experience

---

### 6.7 Albot — Custom AI Agent

An embedded, custom-trained conversational AI agent named Albot lives within the Living City. Albot is discoverable through a city-consistent interaction — not a generic chat widget — and answers visitor questions about the owner's work, philosophy, and projects, grounded strictly in content already defined in this PRD (no invented claims).

#### Requirements

- Discoverable via a themed city element (e.g., a terminal, lit window, or figure) consistent with the painted aesthetic
- Conversational interface uses the site's own design tokens — no default chat-widget styling
- Responses stream token-by-token via the Anthropic Claude API
- Grounded only in the content from Section 6.2 (Project Worlds) and Section 6.4 (About) — single source of truth, no duplicated content
- Discloses on first interaction that it is an AI agent, never impersonates the owner as human
- Gracefully handles out-of-scope questions, jailbreak attempts, and off-topic input without breaking character
- Rate-limited per session and per IP to control API cost
- Persists conversation data to a shared schema used by the lead scoring system (Section 6.8)

#### Conversation Data Model

```ts
interface Conversation {
  id: string
  sessionId: string
  startedAt: Date
  visitorName?: string
  visitorEmail?: string
  messages: Message[]
  leadScore?: number
  flagged?: boolean
}
```

---

### 6.8 Lead Scoring & Automation

A backend system evaluates every active Albot conversation against a lead-quality rubric. When a conversation crosses the high-value threshold, a digest is automatically compiled and emailed directly to the owner — no manual monitoring required.

#### Scoring Approach

- Two-tier evaluation: a cheap, rules-based pre-filter triggers a full LLM-based scoring pass only on signal match or conversation idle (5+ minutes) — keeps API cost down
- Signals include explicit hiring/collaboration intent, role/seniority disclosed, specific next-step requests, company context, urgency, and engagement depth
- Scores map to low (0–39), medium (40–69), and high (70–100) thresholds
- Only high-threshold conversations trigger an automatic digest email
- Deduplication prevents repeat digests for the same conversation

#### Digest Contents

The email digest includes the lead score, matched signals with evidence, visitor info (if captured), an LLM-generated conversation summary, and a recommended next action — sent via the same Resend integration used for the contact form.

#### Privacy

Conversation and lead data is for internal follow-up only — never sold or shared with third parties. A retention policy must be defined and disclosed to visitors via Albot's first-interaction disclosure line.

---

## 7. Technical Requirements

### 7.1 Technology Stack

| Layer | Technology |
|---|---|
| Framework | Next.js (React) — App Router; static export for CDN hosting |
| Primary Animation Engine | GSAP (GreenSock) — timeline-based, drives camera motion and transitions |
| UI Transitions | Framer Motion — component-level enter/exit animations for DOM UI |
| 3D Engine | Three.js (vanilla) — confirmed. Powers the Living City scene: geometry, materials, lighting, raycasting |
| Materials | `MeshPhysicalMaterial` (transmission) for the four glass forms; `THREE.Water` for true reflective water, with a lightweight GLSL fallback on low-end devices |
| Environment Lighting | `THREE.PMREMGenerator` over a procedural sunset gradient — gives glass forms correct refraction colors; an owner-painted equirectangular image is the eventual upgrade path |
| Post-Processing | Three.js `EffectComposer`, `UnrealBloomPass`, `FilmPass` — bloom (sun glow + glass highlights) and film grain |
| Styling | Tailwind CSS — design tokens derived from painting palette |
| LLM | Anthropic Claude API — powers Albot conversations and lead scoring |
| Database | Supabase (Postgres) — recommended for conversation and lead data; Vercel Postgres viable alternative |
| Form Handling | Resend or Formspree — serverless email delivery; Resend also powers lead digest emails |
| Hosting | Vercel — Edge Network, automatic preview deployments |

### 7.2 Performance Requirements

| Metric | Target |
|---|---|
| Largest Contentful Paint (LCP) | Under 2.5 seconds on broadband |
| First Input Delay (FID) | Under 100ms |
| Cumulative Layout Shift (CLS) | Under 0.1 |
| Initial JS bundle | Under 200kb gzipped on the core route, excluding Three.js (loaded async) |
| Animation frame rate | Consistent 60fps on mid-range hardware, including 3D scene with post-processing |
| WebGL pixel ratio | Capped at 2x regardless of device DPR |
| WebGL draw calls (Living City scene) | Under 30 |
| Asset loading strategy | Critical path: 3D scene shell + entry animation. Project world and gallery assets lazy-loaded. |
| No-WebGL fallback | Required — static image + navigation for unsupported browsers/devices |

### 7.3 Browser and Device Support

- Desktop (primary): Chrome, Firefox, Safari, Edge — latest 2 versions
- Mobile (simplified experience): iOS Safari, Chrome for Android
- Minimum screen width: 375px (iPhone SE)
- No IE11 support required

---

## 8. Responsive Strategy

| Viewport | Experience Design |
|---|---|
| Desktop (1280px+) | Full immersive Living City experience. All interactions, all animations, full easter egg set. |
| Tablet (768–1279px) | City environment preserved. Reduced interaction complexity — hover states simplified. Animations maintained. |
| Mobile (under 768px) | Streamlined navigation with accessible fallback menu. Core project content preserved. Ambient animations reduced for performance. Contact experience fully functional. |

> **Mobile is not a degraded experience** — it is a considered adaptation. The narrative structure and artistic identity must remain fully intact across all viewports.

---

## 9. Content Requirements

### 9.1 Content Inventory (MVP)

| Content Type | Status Required at Launch |
|---|---|
| City environment — base illustration/painting | Final approved artwork |
| 2–3 project case studies (structured narratives) | Draft for review; final copy before dev handoff |
| About — leadership philosophy (4–6 principles) | Owner-authored; editorial review recommended |
| About — career arc (3–5 inflection points) | Owner-authored |
| Painting gallery (6–12 original works) | Final high-res exports at 2x resolution |
| Contact routing (email destination) | Confirmed before launch |
| Easter egg concepts (2–3) | Concepts approved; copy written |

### 9.2 Copy Principles

- Write in first person, direct voice — no third-person bio language
- Avoid portfolio clichés: "passionate," "user-centric," "innovative," "results-driven"
- Every section has a point of view — an opinion, not just a description
- Titles and labels are written as invitations, not identifiers

---

## 10. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation Strategy |
|---|---|---|---|
| Over-complexity causing user confusion | Medium | High | Implement subtle onboarding cues on first visit. Provide optional fallback navigation. User-test entry experience with 3 people outside of design. |
| Performance degradation from heavy animation | High | High | Progressive loading for all project worlds. Performance budget enforced per section. GSAP timeline pausing for off-screen elements. |
| Mobile experience feels broken vs desktop | Medium | Medium | Define mobile as its own experience spec — not a desktop adaptation. Separate QA pass on all mobile breakpoints. |
| Content delays blocking launch | Medium | High | Decouple content production from engineering. Build with placeholder content. Define content lock date 3 weeks before launch. |
| Easter eggs distracting from primary goals | Low | Medium | Easter eggs must not interrupt the critical path. All hidden elements are opt-in via curiosity, never auto-triggered. |

---

## 11. MVP Scope & Phasing

### Phase 1 — Launch (MVP)

- Living City — base interactive environment with entry animation and clickable navigation zones
- 2–3 Project Worlds — full narrative structure with scroll-triggered reveals
- Artistic integration — paintings as environment elements and expandable gallery
- About experience — animated portrait with progressive content reveal
- Contact experience — single themed metaphor with functional form submission
- 2–3 Easter eggs
- Albot — embedded AI agent grounded in project and about content, with streaming chat interface
- Lead scoring and automation — backend evaluation of Albot conversations with automated digest emails for high-value leads
- Mobile-responsive simplified experience
- Performance-optimized asset pipeline

### Phase 2 — Enhancement

- Additional project worlds (up to 5 total)
- Ambient sound design layer
- Enhanced easter egg set with return-visitor variations
- AI-driven content personalization (referrer-based context adaptation)
- Gamification layer — hidden achievement tracking
- Interactive storytelling paths — branching narrative within project worlds

---

## 12. Open Questions

| Question | Owner / Target Resolution Date |
|---|---|
| Which contact metaphor — mailbox, phone booth, or paper airplane? | Owner decision — required before design kickoff |
| Which 2–3 projects anchor the MVP? | Owner decision — defines Phase 1 content scope |
| ~~Will Three.js be required, or is Canvas + GSAP sufficient?~~ | **Resolved (v1.2):** Three.js is confirmed as the primary 3D engine |
| Vanilla Three.js or React Three Fiber? | Owner decision — vanilla recommended for consistency with the rest of the GSAP-driven stack, see `01-living-city/3d-scene-implementation.md` Section 1 |
| Which destination maps to which glass form (cube, lens/disc, pyramid, or tall prism)? | Owner decision — required before the interactive layer is wired up |
| How should Contact be reached, given the reference image shows only 4 forms but the site needs 5 destinations? | Owner decision — add a 5th form, route through fallback nav only, or merge two destinations — see `01-living-city/living-city.md` Section 2 |
| What is the primary hosting environment and domain? | Owner — required before DNS and Vercel configuration |
| Will the portrait element use a photo or a painted illustration? | Owner — affects art production timeline |
| Is analytics tracking (Plausible or PostHog) in scope for launch? | Owner — affects data infrastructure decisions |
| What city metaphor should Albot use for discovery? | Owner decision — required before Albot visual design begins |
| Which database — Supabase or Vercel Postgres? | Owner decision — required before Albot/lead scoring development begins |
| What are the confirmed lead scoring signals and thresholds? | Owner decision — directly determines what reaches the owner's inbox |
| What is the data retention period for conversation and lead data? | Owner decision — required before launch, affects privacy disclosure |

---

## 13. Claude Code Usage Notes

This PRD is designed to be uploaded directly into Claude Code. Reference section numbers when prompting to keep decisions traceable and avoid scope drift.

### Recommended Implementation Order

1. Set up Next.js project scaffold with Tailwind, GSAP, and Framer Motion
2. Build the Living City canvas shell — static environment first, then add ambient animation
3. Implement the interaction system (hover, click, scroll) per Section 6.1 with placeholder transitions
4. Build one project world end-to-end as the template pattern; replicate for remaining worlds per Section 6.2
5. Implement the About and Contact experiences per Sections 6.4 and 6.5
6. Build Albot per Section 6.7, grounded in the now-complete project and about content
7. Build lead scoring and digest automation per Section 6.8, reusing Albot's conversation data
8. Add easter eggs last — must not block other features per Section 6.6
9. Performance audit and mobile QA pass against targets in Sections 7.2 and 8 before launch

### Prompting Pattern

When starting a new Claude Code session, open with:

```
I'm building a portfolio website. The full PRD is attached. 
Today's task: [specific feature].
Relevant sections: [e.g., Section 6.1 — Living City interaction system].
Stack: Next.js, Tailwind, GSAP, Framer Motion.
```

### Content Placeholder Convention

Use these placeholders during engineering so content can be swapped without code changes:

| Placeholder | Replaces |
|---|---|
| `[PROJECT_TITLE]` | Project world name |
| `[PROJECT_PROBLEM]` | Narrative problem context paragraph |
| `[PROJECT_STRATEGY]` | Strategic frame paragraph |
| `[PROJECT_IMPACT]` | Measurable impact statement |
| `[PAINTING_SRC]` | Image path for each painting asset |
| `[PAINTING_ALT]` | Accessibility description for each painting |
| `[OWNER_NAME]` | Albot self-reference in system prompt and disclosure |
| `[ALBOT_VOICE_DESCRIPTION]` | Albot's tone and personality definition |
| `[ALBOT_DISCLOSURE_LINE]` | First-message AI disclosure copy |
| `[LEAD_DIGEST_SUBJECT_TEMPLATE]` | Subject line for high-value lead emails |
| `[LEAD_DATA_RETENTION_PERIOD]` | How long conversation/lead data is stored |
| `[OWNER_EMAIL]` | Contact form routing destination |
