# Harvest 42｜Stage C — Behavior, State Transitions & Edge Cases

## 1. Stage Objective

Building upon the confirmed Stage A information architecture and the current Stage B+D HTML prototype, add business state transitions, dynamic variables, user interactions, organizational permissions, system events, component routing, and edge cases to transform a static enterprise Dashboard into a runnable, testable, and verifiable business sandbox.

Preserve the core purpose of the original Stage C: verify how the system transitions from State A to State B after an event occurs, how variables mutate, how multiple events compete, conflict, or coexist, and how the system provides feedback and recovers under boundary conditions. Static screens alone cannot adequately verify event ordering, shared variables, conflict resolution, and cross-component consistency; therefore, these behaviors must be implemented and tested in an executable prototype. Animation is not a primary deliverable of this stage.

This specification applies to any subsequent Harvest 42 monitoring dashboard, analytical Dashboard, business operating system, or decision simulation sandbox. Select behavior dimensions based on the current round's task; not every page is required to implement all dimensions.

## 2. Current Round Inputs

- Current scenario task card: Scenario ID, Output ID, user roles, management questions, business scope, data definitions, interaction authorizations, and target views.
- Confirmed Stage A information architecture and full HTML code of the current Stage B+D prototype (serving as the build baseline for this round).
- V5 Implementation Specification: prioritize reading `0a_Approved scenarios`, `0d_Function map`, `0b_Metric Data Map`, `1b_Component placement`, `2_Generation states`, `4_Checklist`, `4A_Acceptance Examples`, and related component specs.
- Current Foundation invocation specifications, engineering package versions, approved components, and reuse records.
- Existing states, variables, events, role views, business rules, acceptance cases, and historical fix logs.

Inherit the current HTML's theme, fonts, icons, component styles, layout, fixed properties, data fields, existing legitimate interactions, and traceability attributes. Do not re-skin due to legacy Stage C grayscale requirements; pages that already possess formal styling do not need Stage D executed again.

## 3. In Scope｜Enterprise Behavior Scope

Before coding, identify whether the current page belongs to monitoring, diagnostic analysis, business operations, or decision simulation, and filter the behavior dimensions below according to the management task. For each dimension, record: `Applicable / Not Applicable / Pending Authorization`, along with the rationale. Candidate interactions must not be automatically treated as approved features.

### C-01. Organizational Context — Roles, Permissions & Responsibilities

Define visible pages, data scopes, field scopes, action scopes, and accountability corresponding to each role. Verify page differences across the Overall Lead, Department Leads, or other defined roles within the same business scenario, as well as applicable cases such as no access, permission scope changes, read-only modes, and restricted actions.

Role changes affect not only button or control visibility, but also all permission-constrained details, charts, summaries, aggregations, denominators, filter options, and historical snapshots. Clarify whether approved cross-department summary exceptions exist; never display out-of-scope data by default. Simulated role switching is for testing only and is not equivalent to real server-side authentication. Unconfirmed roles or permissions must be marked `Demo Assumption / TBD`.

### C-02. Business State & Risk Distribution

Define state objects, valid enums, transition conditions, triggering events, and affected components based on the business semantics of the current Function IDs. Distinguish among risk severity, time urgency, SLA compliance status, workflow progress, and data quality; use statuses such as normal, warning, overdue, in-progress, or completed only when corresponding fields and rules exist—never conflate different dimensions or invent production thresholds.

For applicable pages, simulate normal distribution, single category, zero high-risk items, total risk volume changes, risk concentration in a single team or process, risk shifting from one owner to another, and multiple concurrent anomalies. Observe whether risk levels, counts, ratios, rankings, event details, trends, and management decision criteria update under the same data basis. Clarify which changes represent shifts in total risk volume versus shifts in risk structure alone. Historical data must never be overwritten without basis as current risk changes.

### C-03. Data Integrity & Availability

Distinguish among normal, loading, valid zero, no matching records, missing fields, partial data loss, invalid data, stale data, and load failure. Define whether statistics are valid, whether partial display is permitted, gap explanations, snapshot retention conditions, and recovery mechanisms. Unknown values must never render as zero; zero denominators must never output misleading percentages. For partial gaps, distinguish between metrics that can be computed independently and those whose computation must halt; display actual coverage scope and statistical basis.

### C-04. User Interaction & Component Routing

Implement only filtering, sorting, searching, dimension switching, selection, Hover, expansion, reset, and other existing operations authorized in the current scenario. Define triggering components, inputs, preconditions, global or local scope, affected components, preserved regions, and recovery mechanisms. Generate all results from a shared data source and explicit data scope; results sharing the same basis must be consistent, while differing bases must be explicitly labeled without forcing all components to change simultaneously. Do not arbitrarily add drill-downs, detail pages, or new business functions.

**Chart-to-Table Hover Linking (Portfolio Demo).** When a chart and a detail table share business records, register this behavior in the Interaction & Component Routing Matrix: source chart and stable key, current role and snapshot, the set of records counted by that chart, target table, and row key. Upon mouse hover or keyboard focus on the chart element, simultaneously display the approved Tooltip and highlight rendered rows in the target table belonging to that set; if the chart element represents a group, that group may also be highlighted in a corresponding summary table. Match using the chart's actual statistical basis (e.g., a High ranking links only to High details). Highlighting preserves original row order, counts, and filter conditions; if all matching rows lie outside the table body's visible viewport, scroll only inside the table body to reveal the first matching row. Mouseout, blur, `Esc`, switching roles or snapshots, and resetting all clear existing highlights. Do not highlight details on zero values, no visible matches, or no access. Acceptance testing must cover positive cases, excluded records, and re-hovering after role switches; specific components, row keys, and expected values are provided by the current round's task card.

### C-05. Time, Snapshot & Refresh

Distinguish among real-time monitoring, periodic snapshots, and simulation time by scenario. Define current period, data update timestamp, refreshing, refresh failure, stale snapshots, historical revisions, period switching, and applicable SLA expiration behaviors. Clarify which fields change over time and which remain frozen; asynchronous responses must never overwrite latest results using stale roles, periods, or filters. If formal refresh frequencies, SLAs, or data versioning rules are absent, use explicitly labeled controlled Demo events rather than fabricating real services.

### C-06. Event Priority, Concurrency & Conflict

Define priority, trigger order, override, merging, queuing, blocking, and recovery mechanisms across user actions, system events, alerts, and feedback—such as multiple concurrent risk events, refreshes during filtering, role changes racing with stale responses, toast competition, and duplicate events. For operational pages with approved editing behaviors, also define object locking, duplicate submission prevention, and version conflicts. Include only applicable events in this round without adding unnecessary modals or alerts.

### C-07. Boundary & Edge Cases

Test minimum values, maximum values, valid zeros, empty sets, invalid enums, zero denominators, duplicate IDs, ranking ties, ultra-long labels, record counts exceeding display capacity, and multiple simultaneous edge conditions. Document valid ranges, steps (where applicable), defaults, and boundary behaviors for variables. Follow Foundation fixed properties and permitted flexible axes, prioritizing valid scrolling, ellipsis truncation, and state variants rather than shrinking font sizes, altering card geometry, or adding pages to mask capacity gaps.

### C-08. Action, Feedback, Recovery & Audit

Define preconditions, segregation of duties, confirmation, cancellation, success, failure, retry, duplicate-submission prevention, state rollback, and accountability trails solely for authorized business actions. Where applicable, log actor, object ID, before/after states, timestamp, reason, and outcome. Read-only monitoring and diagnostic pages must not arbitrarily add write operations such as approvals, task dispatching, editing, disposition, or submissions. Test logs and business audit logs must remain separate.

### C-09. What-if Simulation

Enable only when the management question requires forecasting, scenario comparison, or resource allocation. Define simulation inputs, units, valid ranges, steps, constraints, baselines, calculation rules, outputs, and reset behavior. Distinguish among actual data, hypothetical inputs, and simulated results; never write simulated outputs into real state or claim unverified predictive accuracy. Standard monitoring or analytical pages may perform behavior testing without adding business What-if features.

## 4. Starter Material & Specification Extension

Prioritize reading and reusing V5's existing Function IDs, State IDs, Placement IDs, Metric IDs, Check IDs, Case IDs, role view IDs, and approved component behaviors; supplement candidate rules only for parts undefined in the current round. The logical registries below may reuse existing tables or append required fields without forcing creation of all tables for every page. Mark non-applicable fields with `N/A` and rationale, mark unconfirmed fields `TBD`, and never present unknown rules as confirmed.

| Registry | Required Recording Fields |
|---|---|
| State Transition / Variable Registry | Object, variable, type, unit, valid enums or min/max/step, initial value, trigger condition, pre-state, next state, impact scope, boundary response |
| Role & Permission Matrix | Role, View ID, data scope, field scope, allowed/prohibited actions, authorization basis, post-switch data & UI response |
| UI State & Feedback Registry | State, target component, display condition, feedback content, layer/priority (if applicable), exit condition, preserved region, recovery mechanism |
| Business & System Event / Conflict Rules | Event ID, source, trigger condition, concurrent combination, priority, override/queue/merge/block policy, final state |
| Interaction & Component Routing Matrix | Input event, source component, conditions & fields, shared/local variables, receiving component, scope, preserved region, update outcome |
| Edge Case & Acceptance Registry | Test ID, initial data, action/injection condition, expected state, expected UI & values, recovery condition, pass/fail criteria |

Every behavior rule must at minimum trace back to a scenario, related function, existing state, and acceptance case; component-level behaviors also link to Placement, Metric, Component, and actual page instance IDs (where applicable). Preserve the distinction between V5 source Slots and actual page Slots. New rules must use explicit round-specific candidate identifiers and never masquerade as formal V5 IDs.

## 5. Execution Steps (Original Stage C Order Preserved)

1. **Sketch Behavior.** Use sketches, state tables, or code drafts first to describe pre- and post-interaction screens, state transitions, variable mutations, and conflict combinations. Clarify management tasks, applicable dimensions, and authorizations; inherit existing page layouts when sketching before/after states.
2. **Extend the Specification.** Retrieve existing V5 states, roles, components, and acceptance mappings, and supplement missing variables, triggers, routings, feedback, and conflict rules for this round. Clarify missing fields and pending approvals to avoid adding rules that duplicate existing specifications.
3. **Write Acceptance Checklist before Build.** Before coding, define at least 10 applicable binary acceptance cases covering normal behavior, variable boundaries, data anomalies, permission changes, and applicable multi-event conflicts. Test feedback replacement, competition, and dismissal rules on pages with feedback layers; substitute equivalent business event conflict cases on other pages. Every case must have observable expected outcomes and pass criteria.
4. **AI Build on Existing HTML.** Implement this round's behaviors on top of the provided Stage B+D HTML without regenerating page architecture. Directly reuse approved components and state variants, retaining original fixed styles and IDs. Log gaps first when new components, variants, extra layouts, or production rules are needed, and follow the Foundation approval workflow. Produce an offline-runnable single-file HTML and a standalone test interface.
5. **Regression Testing.** Re-run Stage A, Stage B, Stage C, and implemented Stage D acceptance items on every Stage C version. Retain at least two AI build versions, recording manual tests, automated tests, comparisons between both, and fixes/regressions across versions.

## 6. Behavior Test Interface

**Review Entry Point**. Double-clicking the review build reveals a standalone "Scenario Test" bar at the bottom of the viewport (a sibling element to business `main`, with reserved bottom spacing). When expanded, it contains only `Role | Scenario | Reset`; options use plain language, take effect immediately upon selection, and display `Current Scope · Expected Outcome` on the next line. Menus are generated from a single preset list, and every applicable case can be triggered via mouse or `Tab/Enter`, including fixed sequences of compound events. Business components receive only state and data; the test bar is not mounted in production release mode.

**Chart Hover**. Embed two authentic templates from `Harvest_Atoms/Foundation_v2/Composite/` in the v4.2 package: `source/n24831.inc` (Tooltips, `116:24831`, 3 label/value pairs) and `source/n24837.inc` (Group Tooltips, `116:24837`, title + 4 groups of label/value/detail). Use their respective `templates/n24831.html` and `templates/n24837.html` for visual comparison. Register native Composites in the order `templates.js` → `composite.js` along with corresponding CSS/assets; configure `getTooltip({node,target,x,y}) → {group,lines}` on instances. `group=true` selects Group Tooltip, while `false` uses the manifest's default template. For existing custom-drawn SVGs, delegate events on a stable chart container and render a single floating layer using the exact same templates and styles while preserving original data shapes. Single-file offline builds must embed all required assets.

Every column, bar, sector, and line point hits the current authorized snapshot via a stable data key; Hover or keyboard focus displays immediately, while mouseout, blur, or `Esc` dismisses it. Populate values in template text order, collapse empty rows, and apply viewport edge avoidance. Skip rendering when there is no hit or no permission (merely returning empty values may fall back to fake template numbers). Switching roles, changing data, or resetting clears existing overlays first, and hover triggers remain functional after redraw; stale requests must never resurrect old tooltips.

**Frontend Handoff**. Add a row for each component type in the existing Code Reuse Log: `Page Instance / Foundation Node → Target Library Component & Version → props, events & permission scope → Acceptance Case`. Mark as TBD for engineers if a target library component is missing. Compare prototypes against target components using identical cases; deliver the test bar to review environments only.

Provide a standalone Demo/Test Interface outside the formal business page (occupying no formal Dashboard layout by default, hideable) for injecting and combining applicable roles, data, risk distributions, variables, time, user inputs, and system events. The console itself is not considered a formal business feature or component library extension; the boundary between the console and the business page must be explicit.

- Support deterministic test presets, necessary variable controls, and compound event triggers.
- Support state readouts: current role and scope, period/data version, filter conditions, variables, current events, conflict resolutions, affected components, statistical basis, and validity (selected per scenario).
- Support `Reset Scenario` to restore data, variables, roles, selection states, event queues, and initial page state, preventing cross-test contamination.
- The formal business page must never depend on the test console to perform authorized user interactions; read-only business pages may accept externally injected states from the console.
- Use explicitly labeled synthetic data and simulated events; do not connect to production systems or implement real authorization or data writes.

## 7. Out of Scope

- Do not redesign Stage A's information architecture or B+D's page layout, theme, fonts, colors, icons, and fixed component sizes; do not treat decorative animation as a goal.
- Do not arbitrarily expand the 42 capabilities, add drill-downs, business writes, approvals, formal roles, or production thresholds. State variants or extended components require following approval rules.
- Do not require all scenarios to share an identical set of interactions; do not generalize scenario-specific data scales, roles, or assumptions into universal rules.
- Do not treat role simulations, event injections, calculations, or passing tests in the prototype as certification of production system security, compliance, or performance.

## 8. Acceptance & Deliverables

| Acceptance Item | Pass Criteria | Weight (Retains original Stage C 6 weights, substituting business objects) |
|---|---|---:|
| Concurrent Event Conflict Demo | Can trigger two applicable events live; state readouts and page results match explicit resolution rules | 15% |
| Combined State Demo | Roles, data, business states, or applicable feedback layers coexist legally; component display matches rules | 15% |
| Behavior Specification | Applicable registry fields complete, rule sources traceable, `N/A/TBD` explained, `TBD` not counted as passing | 15% |
| Checklist | At least 10 applicable binary cases covering concurrency/replacement or equivalent conflicts, variable boundaries, and key anomalies | 20% |
| Prototype Versions | At least two AI build versions, each an offline-openable single-file HTML with test interface, retaining corresponding build conversation logs | 15% |
| Test Log | Both versions run applicable A/B/C and implemented D acceptance checks, recording automated & manual test results, discrepancies, and fixes | 20% |

Deliverables: Stage C HTML, behavior specification deltas, Checklist, Test Log, Code Reuse Log, Fix Log, and Known Unknowns / approval gaps. Record results as `Pass/Fail`; unexecuted items must never be recorded as passing. Resolve blockers before freezing; candidate capabilities still awaiting authorization must be explicitly excluded from this round's acceptance scope or recorded as failed, never fabricating verification results.

## 9. Reuse Boundaries

- Global Behavior Rules: Cross-scenario reusable state semantics, data validity, permission isolation, recovery, and conflict principles.
- Function Behavior Rules: Reuse function-specific behaviors based on existing State, Placement, Metric, and Case mappings across `F-001` through `F-042`.
- Scenario Behavior Rules: Current scenario's roles, period, data scale, routing scope, Demo thresholds, and test cases. Use strictly within the current round's authorized scope.

## 10. Paste Current Round Materials

- Current Scenario Task Card & Scenario / Output ID:
- Users, Management Task, Page Type & Target View:
- Stage A Baseline & Stage B+D HTML:
- Related V5 Function / State / Placement / Metric / Case Entries:
- Foundation Invocation Spec, Engineering Package & Reuse Records:
- Permitted Behaviors, Roles & States in This Round:
- Demo Data, Business Rules, Anomaly & Conflict Cases:
- Existing Checklist / Test Log to Retain:
- Existing Full HTML Code:

---

Sources: Original HMI Stage C — Overlays and Variables (5-step execution process, boundaries, and 6 acceptance weights); `Harvest_Stage_BD_Prompt.md` (inheriting theme and HTML baseline); `Harvest_42_Implementation_SPEC_V5_Updated` (function, state, role, component, and acceptance traceability mechanisms). The nine enterprise behavior categories herein are adaptation recommendations and do not signify that formal production permissions, risk grading, or approval rules have been confirmed.