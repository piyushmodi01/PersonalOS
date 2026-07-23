# Experience Master

Full experience source of truth. Every role, every bullet, every metric.
Use this file to tailor resumes for specific job applications — never trim this file itself.

---

## Current role

### Apple Inc. — Senior Product Designer, Contract
**Official title on contract:** UX Designer (Red Oak Tech, onsite at Apple)
**Resume title:** Senior Product Designer, Contract
**Period:** Jun 2025 — Present
**Type:** Contract

---

#### Atlas Design System

- Identified inconsistent look and feel across all Places team products when I joined — each was isolated with no shared system.
- Proposed, planned, and led the creation of Atlas as the team's unified design system. This was my initiative.
- Leveraged Bridge (existing internal Apple design system) for token foundation — stripped all unnecessary components, rebuilt every product-relevant component from scratch.
- Defined a 7-phase component process (Design → Audit → Spec → Build → Publish) that 3 other designers now follow; I audit all specs and ship to dev.
- Operates on a build-your-own-components model — engineers build each component from the Atlas spec rather than consuming a pre-built React library; I audit every build against spec before it ships.
- Wrote tokens.css and tokens.json for design-code synchronization across all products.
- Built centralized GitHub repository for component spec hosting — single source of truth for engineering handover.
- Launched Atlas v1 (June 2026): 218 typography tokens, 42 light + 42 dark semantic color tokens, 7 breakpoints (390–2580px), 25 live components including Header Nav, Secondary Nav, Buttons, Fields, Checkboxes, Radio Buttons, Switches, Accordions, Banners, Tabs, Tags, Menus, Modals, Stepper, Toast Notifications, and more.
- Currently progressing toward Atlas v2.
- Built a Sketch plugin to speed up component validation — reduced component review time by 40%.
- Presented Atlas v1 to Robert (3-level skip senior leader) — received strong positive reception.

---

#### Places Central Platform

- Sole designer across all of Places Central — an internal platform for managing Apple's global real estate, workplace operations, campus facilities, and document management. Used by thousands of Apple employees daily.
- Introduced 5-day design sprints as the team's delivery cadence (Monday scoping → wireframes → review → hi-fi → spec shipped to devs). Shipped user stories and design decisions docs for every sprint.
- **Buildings:** Designed and shipped Buildings Overview page and Grid page. Introduced CSS `@property` animated search interaction (first use in Places Central). Designed easter egg feature for the Grid page.
- **DMS (Document Management System):** Led design end-to-end — initial concept prototype, 6 leadership demo sessions with a metadata-based architecture proposal, Sprint 1 (consumer view integrated into Buildings Documents tab), Sprint 2 (admin section with custom admin-optimized components not in the core Atlas library). Defined a team-based template model, upload flows with identity-resolved team assignment, document card layout, bundle file handling, and a two-panel document viewer with per-type previews. Built a fully interactive HTML prototype to validate the architecture with engineers before sprint work began.
- **Places Intelligence:** Designed full AI chat platform embedded across all Places Central pages — 56px FAB, 390px chat panel, context-aware banner, citation system, animated entry state with custom flower logo, streaming + cancel, thumbs feedback with smart routing, file attachments, chat history, and an expanded view modal. Sprint 1 shipped May 2026. 30 features total catalogued; 8 future module integration sprints planned.
- **Stores:** Designed Apple Retail store detail page — new layouts for Sustainability, Store Hours, and Addresses panels. Delivered across all screen sizes.
- **Access Management (RBAC):** Designed role-based access control system for Places Central — role creation, inline panel-level permission configuration, member management, and impact-warning states for role edits. Built 4 working comparison prototypes to facilitate architecture decision. Facilitated stakeholder alignment session; architecture confirmed. Scoped a complex BRD down to a shippable two-surface Sprint 1: Mac 1440 hi-fi + 8 user stories shipped. Remaining breakpoints in progress.
- **Report Builder:** Designing a data export tool that replaces manual cross-grid Excel stitching. Core loop: pick a module tab (Buildings, Stores, Projects, etc.) → full data grid loads → apply filters → save the filtered view as a named Report → download as Excel/CSV. Saved reports surface as reusable shortcuts on a personal dashboard — a saved filtered view is the report, no separate creation step. Large-download UX: if calculated cell count exceeds 1,000, warns the user and redirects to a background download page instead of blocking. Designed in collaboration with PM Kimmi Shoemaker. Sprint 1 scoped and started June 2026; grid loading states, download modal, and saved reports landing page still in design.
- **Page Edit Mode (Inline Editing):** Designing inline editing for detail pages (e.g. Building Overview) — one click puts the entire page into edit mode, sticky Save/Cancel banner, every panel switches from read layout (label/value pairs) to input UI simultaneously. Handles two separate, overlapping permission systems: panel-level locking (Access Control-owned, renders a full panel read-only with a lock icon) and field-level locking (PM-managed, locks individual fields within an editable panel). Sprint 1 scope deliberately narrow: desktop only, Overview page only, Buildings module only — nail one page before expanding. All 8 panel edit patterns designed; 8 open questions remain (lock-state tooltip copy, Apple Directory integration for the contact picker, mobile edit-mode trigger) before handover. In progress since July 2026.
- **Activity Log:** Designed read-only audit feed — global feed + entity-level tab for every object in the platform. Sprint 1 delivered June 2026.
- **Campus Conference Center (CCC):** Full redesign of Apple's internal meeting room booking system across all campuses. Designed Quick Meeting Manager, standard booking flow, Phantom Calendar integration, and alternative room suggestion flow. Rebuilt entire product to match Atlas design system. Delivered mobile + web.
- **Pipeline Tracker Suite:** Designed real estate lease pipeline management — Critical Dates Dashboard, Pipeline Tracker, Negotiation Tracker, and Portfolio Dashboard. The 1-click edit feature for Pipeline Tracker was specifically praised by business stakeholders.
- **EV Strike Dashboard:** Designed the management interface for Apple's campus EV charging strike program — allows facilities team to manage strike records and process employee dispute requests. Delivered business + dev approved designs in 3.5–4 weeks.
- **WPW Notification Badges:** Designed notification badge system for Workplace Web (predecessor platform to Places Central). Delivered 3 approaches, business approved.
- **Places Support Delegation:** Designed the ticket delegation sub-feature — support executives on leave can delegate all open tickets to a backup for a defined date range.
- **Places Central Landing Page:** Designed high-fidelity landing page concept and presented directly to Robert (3-level skip senior leader) — received strong positive feedback.

---

#### Commute App Redesign (iOS V2.1)

- Led redesign of Apple's internal employee commute app (iOS V2.1) using Apple's iOS 26 Liquid Glass design language — light + dark mode, accessibility standards.
- Delivered 5 design sprints: Notification Settings, Destinations (new user), Destinations (returning user with time-of-day pattern recognition), Additional screens (Date/Time picker, Map Mode, onboarding), Routes + Favorites tab.
- Emergency Ride Home feature: full design cycle from wireframes → business approval → hi-fi with dark mode → accessibility team sign-off.
- Designed a combined Routes + Favorites tab — structural improvement over the existing app.
- Wireframes accepted by dev team as direct build reference — no hi-fi required. Unusual outcome; validated by business stakeholders.

---

#### AI-Powered Tools Built

- **Apple Accessibility Checker** — Built bookmarklet + Sketch plugin + browser extension for AA+ accessibility compliance checking against Apple's internal standards. Adopted internally by designers and PMs across teams for design review and bug logging. Presented at Apple's internal AI Show and Tell — recognized by PMs across multiple teams. v1.1.0 stable and in active use.
- **Design Agent (BRD Analyzer)** — Built and launched a static page on the Atlas Design System docs site. PMs copy a curated prompt, upload their BRD to chat.apple.com, and receive structured design-gap analysis before the BRD reaches a designer. Eliminates a full iteration cycle. No backend, no maintenance cost.
- **Atlas Grid Builder** — Built a React-based tool for designers to build AG Grid data tables visually and export as SVG for Sketch. Eliminates manual table drawing for data-heavy UI designs.
- **Wrike Bug Agent** — Scripted a tool to speed up logging UI bugs directly to Wrike. Used to log 21 design bugs from a single testing pass.
- **Apache ECharts Graph Tool** — Built a code-driven visualization tool to ensure consistency between design mock charts and engineering chart output.
- **MeasureX Plugin Update** — Obtained MeasureX codebase from Marcom team; used vibe coding to update the plugin and prepare it for the dev team.
- **Sketch Component Validation Plugin** — Built a Sketch plugin to speed up component validation, reducing review time by 40%.

---

#### Team & Process

- Onboarded and mentored 3 team members: Tanvi (designer), Naman (designer), Michelle (PM/QA for bug logging).
- Established Atlas component workflow: 3 designers design components → Piyush audits → spec pushed to dev.
- Introduced Design Investigation step prior to design assignment — improves BRD clarity for designers and reduces downstream back-and-forth with engineering.
- Introduced 5-day design sprint cadence across all Places Central modules.
- Presented Atlas v1 and Places Central work directly to Robert (3-level skip senior leader) on multiple occasions.
- Operated ahead of PM-directed process: independently analyzed BRDs, proposed sprint scopes, flagged open questions, and prepared design decisions documentation for dev handover and future case studies.

---

**Skills used:** Enterprise UX, Design Systems, Component Specs, AI Product Design, Agent Design, Prototyping, iOS Design, Usability Research, Accessibility, Mobile Design, Sketch, HTML/CSS/JS, React, Vibe Coding

---

## Previous roles

### Capmov — Co-Founder / Product Design Consultant
**Period:** Feb 2024 — Present
**Type:** Side practice alongside full-time work

- Led design and brand strategy for multiple clients, working directly with founders.
- Increased online reservations by 20% for a premium restaurant (Safar — premium restaurant & bar) through UX and brand improvements.
- Supported growth of boons.io (food delivery platform) to 150+ partner restaurants through UX and rebranding.
- Built reusable design systems and templates to scale delivery across clients.
- Designed 10+ responsive websites across food-tech, restaurants, and small businesses.
- Designed 100+ brand assets: logos, social media graphics, banners, flyers, business cards.
- Introduced AI-assisted workflows to speed up design iteration and client delivery.
- Clients: boons.io, Chulahh, Safar, and others.

---

### ChipReady — Product Design Advisor
**Period:** Nov 2024 — Jun 2025
**Type:** Part-time, remote

- Led design for an AI-powered workforce platform from early stages — shaped product and brand experience across platform, website, and learning content.
- Built and scaled UX and content for 40+ courses for semiconductor professionals.
- Worked closely with board and developers to shape product direction and delivery.
- Improved website engagement; organic traffic grew 30% post-launch.
- Defined visual identity and experience standards across the entire platform.

---

### Copal.ai — Product Designer
**Period:** Feb 2024 — Nov 2024
**Type:** Paid role (alongside Capmov)

Designed 3 AI-powered products for an education startup, end-to-end from concept through launch. Led a team of 2 designers.

**Products:**
- **FERPA Editor** — Video privacy tool for universities. AI-powered face hiding, voice changing, and name alteration. Built for FERPA compliance. Enables video redaction in a few clicks without manual editing.
- **Video Book** — Interactive platform for professors to create video-embedded books. Integrated gen-AI for automated quizzes, translation into 30+ languages, and content generation. Used by 5+ educational institutions.
- **Course Pack** — Enables media file upload to create full courses. AI provides translations, course maps, and auto-generated quizzes. Reduced course setup time by 30%.

**Design System:**
- Built a design system with 50+ responsive components used across all three products.
- Ensured consistent experience across three distinct products with different user types (professors, students, administrators).

**Research:**
- Led brainstorming and research sessions with professors, authors, and students.
- Drafted and conducted user tests with professors, students, and administrators — translated findings into product improvements.
- Drove feature prioritization and product roadmap with 20+ upcoming features scoped from user research.

---

### MathWorks — Product Designer
**Period:** Jun 2022 — Feb 2024
**Location:** Boston, MA

---

#### The Problem

MATLAB engineers generate plots constantly — sometimes dozens per session — to analyse simulation data and compare test results. Every time they re-ran their code, their manually arranged plot windows reset to chaos. MathWorks had already built a fix (Tab and Tile View). In a pre-Beta usability study: 1 out of 7 engineers could find it without help.

---

#### The Work

- Brought in to evaluate the full plot-viewing experience before Beta — not to fix one specific problem, but to find everywhere it was harder than it needed to be.
- Ran end-to-end usability testing of the current experience, then benchmarked against tools engineers already used daily: VS Code, Figma, Chrome DevTools, Power BI, Tableau. Goal: any improvement should fit mental models they already had.
- Ran an Impact-Effort Matrix session with the PM, researcher, and engineering lead — mapped every candidate improvement as stickies, four named cursors, one session. "Quick switching between views" landed High Impact, Low Effort. Unanimous.
- Identified the core discovery failure: the feature was buried in a 3-dot menu under "Tile All" — a label that meant nothing to someone looking for a grid layout. Even engineers who found the menu hit a second wall: a submenu with radio buttons and a 5×5 grid picker, like inserting a table in Word.
- Explored and rejected 3 design directions (parent header bar, toggle button in menu, View tab in ribbon) — each killed by real constraints: platform coordination overhead, missing toggle component in system, behavioral inconsistency with existing View tab patterns.
- Shipped solution: a checkbox — already used throughout MATLAB's menus, understood by engineers, supported by the 1980s codebase, and existing design system. Check it and the system picks the best grid layout automatically. No configuration.
- Also redesigned the context menu: grouped actions logically (Views at top, all-figure actions together, per-figure actions together), and removed two low-use options (Alphabetize, Tab Position) that appeared every session but were almost never used.

---

#### Impact

- Feature discovery: 1 out of 7 engineers → all 7 found it after the redesign.
- Plot arrangement time: 35–45 seconds → 5–8 seconds (65% faster).
- 10+ design directions explored to arrive at the constraint-valid solution.
- Developer reaction at final review was immediate — engineers who'd maintained the codebase for years said the fix was right before the PM or researcher responded.

---

#### Additional MathWorks Work

- Presented "Articulating Design Decisions" — a design session delivered to 100+ MathWorks UX Designers globally. Received 95% positive feedback.
- Researched and contributed to gen-AI enabled AI Chat Playground feature for MATLAB.
- Benchmarked and unified layout for MATLAB sub-community pages (Answers, Cody, Central, Community, File Exchange) — creating a cohesive experience across 5 interconnected surfaces.
- Designed responsive logo for MATLAB Mini Hack 2022 — a worldwide MATLAB coding competition.
- Engaged with 50+ MATLAB customers to understand workflows, identify pain points, and validate design decisions.
- Drafted UX inclusive toolkit for Accessibility at MathWorks.
- Standardized 63 badges across the MATLAB Cody platform.
- Design system used: Parula Design System (MathWorks internal).

---

**Skills used:** Usability Research, Interaction Design, Design Systems, Constraint-Based Design, Benchmarking, Impact-Effort Prioritisation, MATLAB, Sketch

---

### Tapestry — Product Researcher, Contract
**Period:** Dec 2020 — Aug 2021
**Employer:** Publicis Sapient (client: Tapestry — parent of COACH, Kate Spade, Stuart Weitzman)

- Led unmoderated user testing for Cart, Checkout, Product Display Pages, and Product Listing Pages across all three Tapestry brands (COACH, Kate Spade, Stuart Weitzman).
- Improved checkout completion rate by 16% through research-backed design recommendations.
- Translated user feedback and test results into actionable design recommendations for 5+ design teams.
- Designed and prototyped key e-commerce experiences: mini-cart, product quick-view, color palette selector for PLP.
- Created 6+ PLP components for Tapestry's e-commerce design system — improving consistency across brand websites.
- Led user research findings presentations to 10+ stakeholders, surfacing trends and recommending design actions.
- Led team-building activities with 30+ designers.

---

### Deloitte Consulting — Product Designer
**Period:** Aug 2017 — Dec 2020
**Location:** India → US engagements

---

#### The Problem

US government programs — child welfare, benefits intake, case management — ran on complex, custom-built data collection forms. Deloitte rebuilt those forms from scratch for every client engagement. Every project started with a blank Salesforce instance. Nothing carried over.

---

#### DCF — The Form Platform

- Identified that every client engagement was rebuilding the same form infrastructure. Proposed and led the design of DCF — a configurable form platform that let Deloitte teams deploy government forms without writing code per engagement.
- Designed two distinct form interfaces on one platform, toggled per deployment:
  - **Conversational UI** — one question at a time, focused, linear. Built for citizens applying for benefits online. Data quality was high; short forms felt effortless.
  - **Traditional UI** — full form visible, persistent progress panel on left showing all sections, question counts, and completion status. Built for case workers who operate face-to-face with families and need to plan the whole conversation before asking the first question.
- The Traditional UI decision came from a real client moment: a US State told us the Conversational UI wouldn't work mid-demo — their case workers sit across from children in difficult situations and need to see the whole form. I redesigned based on that direct feedback.
- Designed the Traditional UI around one question: what does a case worker need when they glance at the screen? Single column (no left-right scanning), persistent progress panel always visible. Conversation first, form second.

---

#### Platform Features Built After MVP

- **Conditional Logic Builder** — visual rule builder for non-technical Deloitte teams to configure which questions appear based on previous answers. No code required. Answer "No" and entire sections collapse in real time.
- **Themes** — theming system for state government clients to brand the platform as their own product (colors, typography, branding per deployment). One platform, many faces.
- **Multi-Language Support** — form content configurable in any language, UI adapts automatically. One form, any language, no separate builds.

---

#### Impact

- Platform deployed across 5+ US state government programs; still live and still expanding to new clients (found out from colleagues after leaving).
- Won 3+ government RFPs using a working platform demo instead of a proposal deck.
- Cut development time by 40% by eliminating per-engagement form rebuilds.
- Built a recruitment tool that reduced HR paperwork by 70% and improved campus hiring workflows.
- Launched an internal employee referral platform — referrals grew 22% in 6 months.
- Sole designer on a team of 6 — every visual decision was mine.
- Built two internal HR tools: Rekrut-U (campus recruitment platform — reduced hiring paperwork by 70%) and Referral Connect (employee referral platform — grew internal referrals by 22% in six months).
- Received two Deloitte Applause Awards — one for Rekrut-U, one for DCF — both awarded by senior managers skipping multiple levels.

---

**Skills used:** Product Design, Systems Design, Government UX, Salesforce, Conditional Logic, Form Design, Platform Design

---

## Education

- **San Jose State University** — MS, Human Factors & Ergonomics · Specialization: HCI · GPA 3.7
  - *Resume title: MS, Human-Computer Interaction (HCI is the specialization; more recognizable to hiring managers)*
- **Symbiosis International University** — BCA, Computer Applications · GPA 3.7 · Certificate of Merit
- **Osmania University** — PG Diploma, Computer Applications · GPA 8.63/10
  - *Typically omitted from US resumes; include only if timeline gap needs filling*

---

## Recognitions

- **Deloitte Applause Award** (Sep 2018) — Awarded by Senior Manager skipping three levels, announced to the team with cash bonus. Specifically for design work on Rekrut-U (paperless hiring platform) that helped win government contracts.
- **Hackathon Winner & SupplyShift Challenge** (Dec 2021) — Friends of Figma at SJSU.
- **Muzli Design Mention** (Dec 2020) — Dashboard Visual Design featured in Muzli's Weekly Top Designs.
- **3 employee performance awards** at Deloitte for UX design work.
- **Design Hackathon Winner**, SJSU.

---

## Volunteer Work

- **ADP List Mentor** — Mentoring junior designers on portfolio creation, storytelling, and navigating early career steps in UX.
- **Garrett Morgan Sustainable Transportation Competition** — Mentored middle schoolers to build product concepts for the annual sustainable transportation competition.
- **Guest Reviewer, Northeastern University** — Reviewed Interaction Design junior-level class projects; provided constructive feedback to help students think through design decisions.

---

## Quotes / References

- *"Technically strong and business savvy."* — CEO, Copal.ai
- *"Skilled designer and engineer rolled into one."* — Principal Leader (formerly Deloitte mentor; later Amazon, now TCS)
- *"Always deliver high-quality work."* — CEO, boons.io

---

## Minor Roles (timeline context only)

### SJSU — Product Design Student Assistant
**Period:** Dec 2021 — Jun 2022
- Improved UX for the SJSU SAVi website; designed and launched an online ticketing experience (100+ tickets sold in 2 weeks).
- Designed weekly graphics for web and social media.
- *Note: Part-time student assistant role. Keep on LinkedIn for timeline continuity. Not needed on resume.*

---

## Skills inventory

**Design:**
Enterprise UX, Interaction Design, Design Systems, iOS Design, Usability Research, Prototyping, Responsive Design, Accessibility, Design Thinking, Component Specs, Mobile Design, AI Product Design, Agent Design

**Tools:**
Sketch, Figma, Adobe Illustrator, HTML/CSS/JS, Framer, Salesforce

**AI & Emerging:**
AI in Product Design, Agent Design, MCP, Vibe coding, Claude API

---

## Side projects (portfolio)

- **Accessibility Checker** — Bookmarklet + Sketch plugin that audits text, contrast, and structure across designs and live web. Used internally at Apple.
- **AG-Grid Builder** — React tool for designers to build AG Grid tables via code and import into Sketch.
- **Design Agent** — Prompt-orchestrated assistant that converts BRDs into structured design briefs. Live on Atlas docs.
- **Symbol Override Manager** — Sketch plugin for managing symbol overrides at scale across libraries.
- **Full Detachment Plugin** — Sketch utility for fully detaching nested symbols in one pass.
- **Dark Mode Switch** — Experimental dark-mode switcher for internal design systems.

---

## Notes for tailoring

**Positioning:** Design Systems · Improving Experience · Leveraging Tech

**By role type:**
- **Design system roles:** Lead with Atlas (own initiative, v1 launched June 2026, 218 tokens, 25 components, 7 breakpoints). Support with MathWorks Parula (50+ components), Copal.ai (50+ components), Tapestry (design system contributions).
- **AI product roles:** Places Intelligence, Design Agent/BRD Analyzer, Copal.ai (3 AI products), Accessibility Checker, AI-assisted workflows.
- **Enterprise / internal tools:** Apple Places Central (sole designer, 8+ products), Deloitte (government SaaS platform, 5+ programs, RFP wins).
- **Research-heavy roles:** MathWorks (1-in-7 → 7/7 discovery stat, Impact-Effort Matrix, benchmarking 5 tools, 50+ customer interviews). Tapestry (user testing, 16% checkout improvement).
- **0→1 / platform design:** Deloitte DCF (built a platform, not a screen), Places Central (built from scratch), Copal.ai (3 products from concept to launch).
- **iOS / mobile:** Commute app (5 sprints, Liquid Glass), mobile coverage across all Places Central modules.

**Always:**
- Label Apple as Contract
- Label Tapestry as Contract (via Publicis Sapient)
- Use "Product Designer" consistently — not UX Designer
- Apple bullets: keep functional for public resumes; full detail only in master and internal walkthrough
- Portfolio: piyushmodi.com — case studies for MathWorks (detailed) and Deloitte (detailed); Apple is NDA walkthrough on request
