# Mamak Express: System Boundary Lab
GitHub Pages link: https://wshiangting.github.io/mamak-express-boundary-lab/    
Demo video (2-3 minutes): [link]  
Participant: Wong Shiang Ting, A227517

## Concept & objectives
Course: TTTT1113 System Analysis and Design  
Topic: Chapter 4 — Requirements Modeling: System Boundary and Scope Management  
After using the simulator, users will be able to:
1. Distinguish internal in-scope Use Cases from external actors (human users and third-party APIs such as Maybank QR, GrabFood, and LHDN MyInvois) and unapproved scope creep traps.
2. Evaluate how boundary classification decisions impact project budget (RM), timeline (weeks), and scope baseline across iterative release stages (MVP, Delivery Expansion, and Regulatory Compliance).
3. Interpret standard UML 2.5 Use Case Diagram structure (primary actors on the left, Use Cases inside the system boundary box, and external systems on the right).

## Ideas from past research
1. **Alami, D., & Dalpiaz, F. (2017).** *A Gamified Tutorial for Learning about Security Requirements Engineering*. Proceedings - 2017 IEEE 25th International Requirements Engineering Conference (RE 2017), pp. 418–423. DOI: `10.1109/RE.2017.67`
    - **Interactive element adopted:** **Guided Step-by-Step Scaffolding & Progression** — structures requirements boundary modeling into bite-sized tutorials (Quick-Start Guide), contextual Socratic coaching hints, and progressive XP ranks (*Junior Analyst* to *Requirements Scout*).
2. **Ochoa, O., & Babbit, A. (2019).** *Incorporating a Virtual Reality Environment in the Teaching of Analysis of Software Requirements*. Proceedings - Frontiers in Education Conference (FIE), art. no. 9028676. DOI: `10.1109/FIE43999.2019.9028676`
    - **Interactive element adopted:** **Situated Stakeholder Role-Play** — immerses learners in a realistic Malaysian *Mamak Express* restaurant digitalization scenario with client avatar **Encik Farid** and live `Client Rush Request` scope negotiations.
3. **Speth, S., Hofmeister, L., Becker, S., & Breitenbucher, U. (2023).** *Gamify-IT - A Web-Based Gaming Platform for Software Engineering Education*. Proceedings - 2023 IEEE/ACM 5th International Workshop on Software Engineering Education for the Next Generation (SEENG 2023), pp. 25–28. DOI: `10.1109/SEENG59157.2023.00009`
    - **Interactive element adopted:** **Browser-Based Multi-Level Practice & Active Recall** — delivers zero-install web interactivity across three progressive SDLC levels paired with a blurred-canvas **Quick Recall** quiz to reinforce retention.
4. **Feichas, F. A., & Seabra, R. D. (2023).** *Evaluation of Perception of Use of a Gamified Platform from the Student Perspective: An Approach for Studying Unified Modeling Language*. Informatics in Education, 22(3), pp. 369–394. DOI: `10.15388/infedu.2023.22`
    - **Interactive element adopted:** **Predict First & Automated UML 2.5 Visualization** — prompts learners to predict the impact of their boundary placements before rendering a live **UML 2.5 Use Case Diagram** with color-coded visual feedback.
      
## Design
- **Metaphor:** Malaysian *Mamak Express* restaurant digitalization workshop, where the student acts as a Junior System Analyst assisting owner **Encik Farid** to define the software boundary under strict budget (RM) and timeline (weeks) caps.
- **Input:** Card classification (`In-Scope` vs. `External Environment`), custom `Max Budget Cap` slider adjustment, `Client Rush Request` scope-crisis injections, and `Predict First` multiple-choice selection.
- **Output:** Real-time Budget/Timeline/Scope Creep gauges, strikethrough `Excluded` visual contrast for out-of-scope items, Socratic coaching hints, Prediction vs. Reality diagnostics, an auto-generated **UML 2.5 Use Case Diagram**, and an unlockable Chapter 4 Study Card.
- **Elements:**
  - **Predict First:** Requires learners to commit to a hypothesis about their boundary impact (Optimal Boundary, Scope Creep Overrun, or Incomplete Core System) before clicking *Validate Boundary*.
  - **Avatar:** **Encik Farid** (Mamak Express Owner) delivers contextual project briefs, live client reactions, and urgent rush requests.
  - **Repetition:** Three progressive scenarios (Level 1 Dine-In MVP -> Level 2 Delivery Boom -> Level 3 LHDN e-Invoice Mandate) plus a blurred-canvas **Quick Recall** quiz for spaced retrieval.
  - **DDA (Dynamic Difficulty Adjustment):** Interactive `Max Budget Cap` slider, on-demand `Client Rush Request` triggers, and adaptive next-step progression prompts based on validation mastery.

## Use of generative AI
- **Tools:** Google Gemini (Canvas / Chat) for iterative single-file HTML5/Tailwind CSS/vanilla JavaScript prototyping (`index.html`), pedagogical scaffolding, and technical auditing; Scopus AI & NotebookLM for literature synthesis.
- **Prompts used (1–5):**
  1. *Prompt 1 — Version 1 (MVP Foundation):* Acted as Frontend Developer and SE Educator to build a single-file `index.html` simulator for *Mamak Express Ordering & Kitchen System* featuring drag-and-drop/click boundary placement, Encik Farid client chat cards, real-time Budget/Risk meters, and basic validation.
  2. *Prompt 2 — Version 2 (Predict First & Course Code Fix):* Fixed course code references to `TTTT1113`, added the mandatory **Predict First** (Option A/B/C) hypothesis check before validation, and enforced non-punitive warm amber/indigo coaching feedback (+25 XP bonus, zero negative deductions).
  3. *Prompt 3 — Version 3 (Parameter Variation & 3-Level Crisis Progression):* Spelled out *Minimum Viable Product (MVP)*, added the 3rd live metric (**Timeline in Weeks**), built interactive **Max Budget Cap** slider (RM 10k–25k) and **Client Rush Request** scope-creep triggers, and expanded into 3 progressive Malaysian business levels (Dine-In MVP, Sudden Delivery Boom, and LHDN e-Invoice Mandate).
  4. *Prompt 4 — Version 4 (Visual Onboarding, Socratic Hints & UML Diagram):* Added the 3-step **Quick-Start Guide** tour (`?` button), **Ch. 4 Visual Rules** cheat sheet, real-time Socratic micro-coaching hints on card placement, one-click **UML Use Case Diagram** rendering, and the non-punitive **Over Cap** badge.
  5. *Prompt 5 — Final Polish, Quick Recall & Targeted Copy Refinements:* Decluttered UI labels, added strikethrough `Excluded` badges for out-of-scope items, implemented the post-validation blurred-canvas **Quick Recall & Study Card** (+50 XP), and applied targeted text-only edits to clarify *Predict First* wording and consolidate the 3-color legend into the Quick-Start Guide.
- **AI mistakes found & how they were verified:**
  1. *JavaScript `ReferenceError` during full-file regeneration:* When regenerating the entire file in a later iteration, the AI referenced an undefined variable (`externalPlacedInside`), halting card rendering. Verified via browser DevTools Console (`F12`), restored the working version, and switched to strict targeted text-only replacement prompts (preserving existing HTML/CSS/JS structure) for final copy edits.
  2. *Static copy mismatch in Quick Recall:* When adjusting the `Max Budget Cap` slider away from RM 15,000, Quick Recall Q2 still hardcoded `"RM 15,000"`. Fixed by updating the wording to `"approved MVP budget & 6-week timeline"`.
  3. *UML 2.5 & Baseline Risk simplifications (caught in Step 4 Audit):* The audit check identified that auto-generated UML diagrams render deferred scope-creep cards as external stick figures, pair associations via array modulo (`%`), and assign a `5%` baseline risk per core item. Verified against OMG UML 2.5.1 specifications and documented as deliberate educational simplifications rather than over-complicating the single-file code.

## Accuracy checks
- **Trace table (Sample Run — Level 1 Dine-In MVP, Cap = RM 15,000 / 6 wks):**

| Step | Action | Inside Boundary | Outside (Excluded) | Budget | Timeline |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | Initial load (`level1`) | 0 | 0 | RM 0 / 15k | 0 / 6 wks |
| 1 | Place *Calculate Roti Canai & Teh Tarik Bill* Inside | 1 | 0 | RM 3,500 / 15k | 1.5 / 6 wks |
| 2 | Place *Send Order to Kitchen Display* Inside | 2 | 0 | RM 8,000 / 15k | 3.5 / 6 wks |
| 3 | Place *Generate Daily Sales Report* Inside | 3 | 0 | RM 11,000 / 15k | 5.0 / 6 wks |
| 4–6 | Place *Maybank QR*, *GrabFood GPS*, & *Loyalty Blockchain* Outside | 3 | 3 | RM 11,000 / 15k (unchanged) | 5.0 / 6 wks (unchanged) |
| 7 | Select Prediction Option A & click *Validate Boundary* | 3 (Accurate) | 3 (Excluded) | RM 11,000 / 15k (Green) | 5.0 / 6 wks (Green) |

- **Boundary cases tested:**
  - *TC-01 Empty System (`0` items inside):* Verified meters show `RM 0 / 15k` and `0 / 6 wks` without `NaN` errors, and UML view displays a fallback empty-boundary message.
  - *TC-02 Maximum Overload (`8` items inside including Rush Requests):* Verified cost (`RM 79,000`), timeline (`29.5 wks`), and risk clamping (`100%`) trigger warm-amber `OVER CAP` alerts.
  - *TC-03 Tight Budget Cap (`RM 10,000` slider with `RM 11,000` valid core scope):* Verified `OVER CAP` badge activates while preserving 6/6 boundary classification accuracy.
  - *TC-04 Incomplete Placement Guard:* Verified clicking *Validate Boundary* with pending cards displays a gentle warning instead of throwing script errors.
  - *TC-05 XP Idempotency on Reset:* Verified replaying a mastered level does not infinitely farm XP while updating adaptive progression hints.
- **Notes & references verified against:**
  - UKM Lecture Notes: *TTTT1113 SYSTEM ANALYSIS AND DESIGN — Chapter 4: Requirements Modeling*, FTSM, UKM.
  - Tilley, S., & Rosenblatt, H. J. (2020). *Systems Analysis and Design* (12th ed.), Chapter 4: Requirements Modeling. Cengage Learning.
  - IEEE / ISO / IEC. (2018). *ISO/IEC/IEEE 29148: Systems and Software Engineering — Life Cycle Processes — Requirements Engineering*. IEEE Standards Association.
  - Object Management Group (OMG). (2017). *OMG Unified Modeling Language (UML) Version 2.5.1*, Clause 18: UseCases.
- **Friend:** Tested on GitHub Pages by [Friend's Name] — confirmed clear navigation, intuitive `Predict First` prompt, and readable UML Use Case output.
- **Checked by (optional):** [course lecturer's name]
