---
title: "Technical Specification Proposal — AI Study Platform"
text-scale: 84%
h1-scale: 94%
h2-scale: 88%
h3-scale: 88%
table-scale: 77%
code-scale: 75%
quote-scale: 83%
---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @slide-gradient down slate-900/70 -> slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 88% -->
<!-- @slide Cover -->

# Technical Specification Proposal

<!-- @color cyan -->
**Study-material-grounded Exercise Generation and Practice Application**

<!-- @gap 2 -->

**Mohammadhossein Zare · DJSAMS**  
Supervisor: Sári Dávid  
Project ID: 2026-SD-03

<!-- @gap 1 -->

*Presentation 2 · Initial Technical Specification · Semester 1*
---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 90% -->
<!-- @slide Technical Stack at a Glance -->

## 1. Technical Stack: What I Will Use

<!-- @align center -->
<!-- @width 72% -->
| **DeepSeek Harness runtime** | │ | ![Official DeepSeek whale and wordmark](https://raw.githubusercontent.com/deepseek-ai/awesome-deepseek-integration/main/docs/_logo%20svg/COMBINE.svg) |
| :---: | :---: | :---: |

- **Web UI:** React + TypeScript, with Beautiful UI components.
- **AI foundation:** DeepSeek Harness Agent Loop, tools, sessions and model adapters.
- **Backend:** TypeScript study services built as Host-side Cordis plugins.
- **Data:** Harness Storage Domain backed by SQLite for study records; local files for materials.

<!-- @gap 2 -->

<!-- @color cyan -->
**Deployment:** One local computer hosts the application; browsers access it through the Harness Web Host.

---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 96% -->
<!-- @slide Application Architecture -->

## 2. Architecture: How the Parts Connect

**The Harness Web Client and Host provide the base for our study application.**

<!-- @width 84% -->
~~~mermaid
flowchart LR
    subgraph H["DeepSeek Harness"]
        direction LR
        UI["Study UI"] <-->|Remote API| ST["Study Plugins"]
        ST <--> A["Agent Loop"]
        ST <--> D[("Study Storage")]
    end
    A <--> M["AI Model"]
~~~

<!-- @gap 0 -->

**Browser:** React + TypeScript study interface.  
**Local Host:** Cordis plugins, AI sessions, SQLite study data and source files.

---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 90% -->
<!-- @slide How Harness Will Be Extended -->

## 3. Extending Harness: Cordis Plugins

**Cordis is the plugin framework underlying DeepSeek Harness.**

- **Browser/UI plugin:** Rebuild or replace the existing UI plugin, or create a new study-focused Client plugin.
- **Host plugin:** Register study services, validation rules and data operations.
- **Typed Remote API:** Expose selected Host methods to the browser.
- **Agent integration:** Use the learner’s current request, apply saved project instructions automatically, and retrieve relevant sources as needed.

<!-- @gap 4 -->

<!-- @scale 91% -->
<!-- @callout tip -->
> **Implementation boundary:** Harness manages AI execution and sessions; our plugins enforce educational rules and own study records.

---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 91% -->
<!-- @slide Custom Backend Development -->

## 4. Custom Backend: What I Will Implement

**Examples of the study-specific functionality missing from the general agent runtime:**

- Material ingestion, source tracking and document version records.
- Question and answer schemas, validation, edits and revisions.
- Question Bank, named exercise sets and topic/difficulty selection.
- MCQ scoring, short-answer feedback and practice attempt history.
- Typed UI operations and narrowly scoped AI study tools.
- **... and additional application-specific services.**

<!-- @gap 1 -->

<!-- @width 25% -->
![Study backend: custom plugins](https://img.shields.io/badge/Backend-Custom_Plugins-0D9488?style=flat-square)

<!-- @color cyan -->
**These are examples, not a complete list of the backend work.**
---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 89% -->
<!-- @slide Custom Frontend Integration -->

## 5. Frontend: React + TypeScript

<!-- @width 65% -->
| ![Frontend: React](https://img.shields.io/badge/Frontend-React-149ECA?style=flat-square&logo=react&logoColor=white) | ![Language: TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| :---: | :---: |

**They work together: React builds the interface; TypeScript is the language used to write it.**

- **UI strategy A:** Completely rework or replace Harness's existing UI plugin.
- **UI strategy B:** Build a new study-focused Client UI plugin within Harness.
- **React + TypeScript:** Write typed UI components (`.tsx`) and Host API contracts.
- **Beautiful UI:** Visual components for materials, chat, question bank and practice.

<!-- @color cyan -->
**Decision:** Test both UI integration paths, then choose one. The Host retains validation, grading and persistence.

---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 94% -->
<!-- @slide Harness Study Storage -->

## 6. Storage: Harness Domain + SQLite

<!-- @width 68% -->
| ![Persistence: SQLite](https://img.shields.io/badge/Persistence-SQLite-2563EB?style=flat-square&logo=sqlite&logoColor=white) | ![Storage: Local](https://img.shields.io/badge/Storage-Local--First-0F766E?style=flat-square) |
| :--- | :--- |

**Add a dedicated study domain; keep the existing Harness storage system.**

| Record type | Planned location |
| --- | --- |
| Questions, sets, revisions, attempts | **Study Storage Domain**, routed to SQLite |
| Uploaded original materials | **Local filesystem** |
| AI conversations | **Existing Harness session persistence** |
| Unchanged Harness domains | **Existing JSON backend** |

<!-- @gap 1 -->

<!-- @set-scale 90% -->
**Limitation:** Storage Domain remains a key-value API, not relational SQL. Test its query and transaction limits before considering another database layer.
---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 92% -->
<!-- @slide Technical Verification and Evaluation -->

## 7. Technical Validation: What I Will Verify

**Test realistic user requests — not just two predefined workflows.**

- **UI and Host integration:** Verify full UI replacement vs. a new Client plugin, typed Host calls and AI/tool responses.
- **Project context:** Verify saved instructions remain available automatically; use relevant sources as needed.
- **Result quality:** Assess relevance, grounding, traceability, correctness and validation.
- **Persistence:** Verify revisions and attempts survive save, reopen and restart.

<!-- @gap 2 -->

<!-- @color cyan -->
**Evaluation:** Full-document vs. retrieved-context generation; random vs. constraint-aware exercise selection. These are comparisons, not app modes.

---
<!-- @slide-theme slate cyan slate -->
<!-- @slide-bg slate-950 -->
<!-- @set-align left -->
<!-- @set-gap 1 -->
<!-- @set-width 92% -->
<!-- @slide Semester Two Implementation Plan -->

## 8. Semester-2 Implementation Plan

1. **Integration spike:** Pin Harness version; test both UI-plugin strategies, typed Host communication and persistent project context.
2. **Local persistence:** Configure the SQLite-backed study domain and verify save, reopen and recovery.
3. **Study services:** Implement materials, generated-question validation, practice, feedback and history.
4. **Evaluation:** Test request handling, source use and exercise selection; check desktop and smaller screens.

<!-- @gap 3 -->

<!-- @color cyan -->
**Expected result:** An implemented and evaluated local study prototype, built by extending Harness rather than rebuilding it.

### Thank you - Questions?

<!-- Official DeepSeek icon and wordmark used solely to identify the third-party runtime, not imply partnership:
https://github.com/deepseek-ai/awesome-deepseek-integration/blob/main/docs/_logo%20svg/COMBINE.svg
https://github.com/deepseek-ai/awesome-deepseek-integration/blob/main/docs/_logo%20svg/guidelines.md
-->

<!-- Technical references:
https://github.com/deepseek-ai/deepseek-harness/blob/master/README.md
https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md
https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cordis-primer.md
https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/web-client.md
https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/api-gateway.md
https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/storage/README.md
https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/storage/storage-domain/README.md
https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/storage/storage-sqlite/README.md
-->
