# PRD Additions — Guided Graph Investigation

*Supplement to the full PRD (requirements, acceptance criteria, metrics, roadmap, risks) in `ArdraAS_prod_expReport.pdf`.*

## 1. Target Personas
- **Junior Developer (0–2 years):** Needs to understand unfamiliar repositories and key modules. Pain point: difficulty tracing relationships across files.
- **Experienced Developer (3+ years):** Needs to investigate complex dependencies and debug cross-module behaviour. Pain point: time spent navigating dense graphs and verifying relationships.

## 2. User Stories
- As a developer, I want to select a module and view its direct relationships so I can understand its role.
- As a developer, I want to expand connected nodes individually so I can investigate without overwhelming the graph.
- As a developer, I want to open supporting source code so I can verify the displayed relationships.
- As a developer, I want to return to my previous graph state so I don't lose my investigation context.

## 3. User Flow
```text
[Open Code0 Graph]
        ↓
[Select a Node]
        ↓
[Launch Focus Investigation]
        ↓
[View Direct Neighbours]
        ↓
[Need more details?] ── Yes ──→ [Expand a Neighbour] ──┐
        │                                              │
        No ←───────────────────────────────────────────┘
        ↓
[Inspect Source Evidence]
        ↓
[Return to Full Graph & Restore State]

+-------------------------------------------------------------------+
| Code0 – Focus Investigation                                       |
| Selected: application.js                                          |
+-------------------------------------------------------------------+
|  [INCOMING]              [SELECTED NODE]         [OUTGOING]       |
|  express.js [Expand] --> application.js  --> router [Expand]      |
|                                          --> request.js           |
|                                          --> response.js          |
+-------------------------------------------------------------------+
| Evidence Panel: Source reference available                        |
| [Open Source File]  [View Details]  [Expand Selected]             |
+-------------------------------------------------------------------+
|                                        [Return to Full Graph]     |
+-------------------------------------------------------------------+



---

### Step 5: Create `05-Code0-Usage-Reflection.md`
Create a new file named `05-Code0-Usage-Reflection.md` and paste:

```markdown
# Overall Code0 Usage Reflection

During the assessment, I used Code0 to explore the Express.js repository and understand how its modules interact.

- **How Code0 Helped:** Chat helped explain unfamiliar functions and trace implementation details. Graph gave a visual starting point for module relationships, and Git Tree helped explore repository history.
- **Independent Verification:** I compared AI-generated explanations directly against the source files and distinguished Express.js's own implementation from functionality delegated to external dependencies.
- **Limitations & Product Insight:** Moving between AI explanations, graph relationships, and supporting source code required repeated manual navigation. That friction directly inspired my Guided Graph Investigation proposal.
