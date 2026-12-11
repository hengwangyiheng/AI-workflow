# Harvest 42 · Web Coding Foundation

Business cards are restricted strictly to **Summary Card, Small Card, and Big Card**. Select the required card types and quantities according to the task card. The business content area must adopt V5 layouts and slots. Place Side Navigation and Tab Bar into their corresponding navigation or tool slots.

## Global Title Component

Use `Title · Harvest Dashboard` (Figma `127:24953`) from Foundation v4.2. Whenever generating a Harvest Dashboard, place the Title at the page root level as the first visible child element of `body`, sitting as a sibling to the content `main`. It is independent of V5 Layouts, Slots, container max-widths, and content area padding. Outer top/left/right margins/spacings are all `0`, its width spans the full available viewport, and it remains `sticky top:0` upon scrolling. Retain Figma's internal padding of `16px` top/bottom and `20px` left/right. Reuse `Foundation_v2/n24953.html` and registered components from the package; all three navigation labels must share the same font size, line height, and alignment, with the active indicator line positioned separately. Keep the brand, navigation, and right-side status on a single line, allowing local horizontal scrolling inside the Title on narrow viewports.


**V5 Sheet Reference**　0d = Function map (find functions by business problem); 1b = Component placement (find component roles, layouts, regions, slots, and binding rules by function); 0b = Metric Data Map (look up data fields, units, and join keys); 0c = Approved components (look up component candidates, usage, and actual approval columns). These are worksheets in the V5 Google Sheets, and Figma node links serve as the design basis. Retain the 42-item index below for quick selection; any changes to fields, approvals, or rules are governed by the online V5 sheet.

## Page Generation Sequence

1. **Clarify the current page task.** Read the role, management question, stage, output page, and designated Frame. Cross-reference the scenario, candidate output page, and confirmation status against V5's `0a_Approved scenarios`.
2. **Define the full-page skeleton first.** Open the [Page Architecture Draft](https://www.figma.com/design/02eG15MiN2hECU63OhxaUg/?node-id=0-1). `2:33` is the structural overview; `15:2` is the artboard of 9 layouts and 2 interaction patterns; `49:4623` is the geometric reference for regions and components in data-dense dashboards. Per `1a_Layout selection`'s LS-GATE, read the actual internal structure when a Frame is designated; only select candidates based on management questions when selection is explicitly authorized. When neither designated nor authorized, list candidates and pending reasons. Record the selected Frame, reading order, navigation position, primary/secondary areas, column/stacking layout, and scrolling behavior before proceeding to component arrangement. Overlay interaction patterns only in their corresponding stages.
3. **Confirm business functions for this page.** Locate the F-ID from `0d_Function map`; if an ID is already provided, verify its business purpose directly. When combining multiple functions onto one page, each function follows the same page skeleton.
4. **Determine the placement of each module.** From `1b_Component placement`, look up PL rules, component candidates, usage roles (primary result / related details / controls), and original Layout/Region/Slot by F-ID. Use `1_Layout spec` to check permitted Regions, Slots, and capacities for the current page layout. Preserve source rules while registering actual placements on this page. Record Figma's L01–L09 and V5's LYT-* separately, adopting only substantiated mappings.
5. **Verify data and content.** Check `0b` for fields, units, granularity, and join keys; check `0c` for C-ID applicability conditions and approval status. For tables, also check `SPEC Table columns`. Log specific gaps whenever fields, capacities, or approvals are insufficient.
6. **Check reuse first, then invoke the engineering package.** First lock in the full-page Layout and compatible existing Foundation shell. Search by business ID / engineering ID / node ID, then check the Composite manifest, source code, and V5 reuse log by component form, input fields, and required interactions. Explicitly record whether it is direct reuse, reuse with extension, or brand-new development. If extension or new development is required, pause according to the approval rules below. During assembly, populate content slots and add Atoms as needed. Record package version, instances, and actual nodes. Stage A handles information architecture, Stage B handles grayscale static states, Stage C connects authorized interactions, and Stage D applies formal assets.
7. **Verify the full page.** First compare the page against the Frame recorded in Step 2 to verify primary/secondary placements and capacities, then inspect component details. Handle insufficient space using the line-wrapping or scrolling strategies confirmed for this page.

**Figma Full-Page Candidate Quick Reference** (Reference artboard dimensions do not automatically become the delivery viewport)

| Artboard Entry | Frame Node |
| --- | --- |
| L01 Overview and Breakdown / V2+V4 | 15:6 |
| L02 Parallel Dimensions / V2+V4 | 15:67 |
| L03 Hub-and-Spoke / V2+V4 | 15:133 |
| L04 Hierarchical Drill-Down Layout / V2+V4 | 15:199 |
| L05 Sequential Workflow / V2+V4 | 15:230 |
| L06 Matrix Grid / V2+V4 | 15:281 |
| L07 Data Overview / V2+V4 | 15:345 |
| L08 Data Analysis / V2+V4 | 15:381 |
| L09 Data Details / V2+V4 | 15:416 |
| L05 Sequential Workflow / V2+V4 · Process Trace | 34:127 |
| I01 Master–Detail Linking / V3 / S0 Default | 15:538 |
| I01 Master–Detail Linking / V3 / S1 Select A | 15:607 |
| I01 Master–Detail Linking / V3 / S2 Select B | 15:666 |
| I01 Master–Detail Linking / V3 / S3 No Matches | 15:723 |
| I02 Hierarchical Drill-Down / V3 / S0 Company | 15:772 |
| I02 Hierarchical Drill-Down / V3 / S1 Business Unit A | 15:803 |
| I02 Hierarchical Drill-Down / V3 / S2 Department B | 15:834 |
| I02 Hierarchical Drill-Down / V3 / S3 Return to A | 15:866 |

| Asset Layer | Invocation Content |
| --- | --- |
| Atom | Reuse filters, date controls, and icons. Page 2 includes Text Filter `112:22582`, Multiple Select `112:22679`, and Datepicker `106:20163`. Prioritize corresponding SVGs for icons. |
| Foundations | Select one of the three shells below. The shell provides the header, fixed padding, tool slots, and content slots. |
| Composite Component | Load charts, standard table bodies, or table bodies with sparklines/mini-pie charts. Sparklines are determined by column specifications and data. Navigation may be placed independently into page slots. |

**Tracing from V5 to V4 Engineering Files**　After obtaining placement rules and column specifications, use the F-ID, PL-ID, and specification ID to look up engineering paths, versions, verification evidence, and approval status in V5's [6_Code reuse log](https://docs.google.com/spreadsheets/d/1PT8sv7fo0fuLnz_msjVwNH6U8IMmN17_y_JF2NreEAQ/edit#gid=598900517). If only candidate records exist, submit a gap proposal following the existing Composite approval workflow; if no records are found, inspect the source code inside the package by display form, fields, and interactions first, then register a candidate.

**F-036 Capability Debt Identification**　`PL-036-01` → `C-TBL` → `TBL-036` → Reuse Record `MAP-F036-TBL036` → V4 Standard Detail Table `106:19138`, file `Harvest_Atoms/Foundation_v2/Composite/templates/n19138.html`. `106:20259` is a grouped crosstab. Join records by `gapId` and display five columns: `gapTitle`, `missedPeriods`, `projectId`, `delayDuration`, and `debtType`; enable row numbers per approved configuration. `PL-036-UI` handles filtering, and the result table uses `SLOT-SUM-MAIN`. Currently a static template candidate; temporary extension `TMP-F036-TABLE` is proposed for `Composite/extensions/f036-table.js` inside the package, to be implemented and verified for field bindings, filter results, and slot capacity upon approval.

**Code Sources & Interfaces**　Check V5's `6_Code reuse log` and project source code first. Registered and approved components are invoked by version. When only Figma nodes exist, inspect the main component, variants, sub-layer layouts, and SVGs; if reconstruction is needed, follow the Composite approval process above. HTML defines structure, CSS controls layout, and JavaScript handles data, resize behavior, and authorized interactions. The recommended chart interface is `renderChart(slot, data, options)`, reading the actual net width and height of the slot. The current node table records design assets; engineering file paths, runtime results, and versions must be supplemented from the codebase.

**Shared Sizing Rules**　`Fixed` is locked by the component and must not be overridden on instances. `Flexible` is allocated by the parent container within approved axes and ranges. `Configurable` only accepts exposed parameters. `Conditional` switches variants via template conditions. Read Figma `Fixed/Hug/Fill` axis by axis. When ranges are unknown, retain reference dimensions or log a capacity gap; whole-card `scale` or `zoom` is prohibited. At 100% browser zoom, verify longest labels, legends, fixed controls, and net slots at both the reference size and another approved size. All dimensions below are design reference sizes in `px`.

## Composite Reuse, Gaps & Approval

Lock in the full-page Layout and existing Foundation shell first before deciding what goes into each content slot. A content slot is the container inside a card that holds a table or chart; a V5 Slot records a module's position on the page. When new creation is needed, scope is limited to Composite.

- **Historical Retrospective.** F-018 was registered in V5 as `C-MATRIX`; early simulations searched only by name and missed the `Heatmap` inside the package. Always search by ID first, then verify by visual form, inputs, and interactions to avoid reinventing components.
- **Pre-Generation Registration.** Whenever a Composite requires extension or new creation, or when input fields or business thresholds are missing, first submit the temporary engineering ID, F-ID / source rule, reuse source, input fields and gaps, expected behavior, and candidate file paths. Attach actual regions, existing card variants, and net slot capacity checks. If capacity is insufficient, adjust page placement or choose another existing shell first while keeping the Foundation fixed. Write components, populate slots, and generate webpages only after user approval.
- **Field Exceptions.** When V5 omits a field that actually exists in the input data, document its source and binding; explicit formula derivations remain optional and are disabled for now. Submit missing real inputs or thresholds for review first.
- **Delivery.** Once new creation or extension is approved, deliver the webpage and the standalone Composite engineering package separately. The component package must include entry points, styles, manifest, preview, and input/event conventions for subsequent engineering reuse.

**Fallback Case F-018.** V5 retains `F-018` / `PL-018-01` / `C-MATRIX`; the engineering candidate is V4 Heatmap `106:19600` (temporary ID `TMP-HEATMAP-RISK-018`), whose existing template and hover state can be reused. Inputs are `impactBand`, `urgencyBand`, and `eventId`; the gap is plotting data across the two bands and notifying the page upon cell click to update the `PL-018-02` / `TBL-018` event table. Candidate paths under `Composite/risk-heatmap/` are `risk-heatmap.js`, `risk-heatmap.css`, `manifest.json`, and `demo.html`. Actual shell and capacity await review alongside this page; the current candidate is unapproved.

## Summary Card

Select horizontal or vertical layout according to the actual node. All Page 2 summary shells below have `padding 20` on all four sides, `radius 4`, and `Fixed` width and height. Bind title, primary value, breakdown items, or icons respectively; distinguish identically named variants by node ID. Variant-by-variant mapping to `C-STAT1–5` still requires verification of fields and sources.

| Variant | Node | Reference W × H | Direction | gap |
| --- | --- | --- | --- | ---: |
| summary card 1 风险统计卡 (Risk Stat Card) | 106:19637 | 270 × 160 | VERTICAL | 32 |
| summary card 3  风险统计卡 (Risk Stat Card) | 106:19660 | 270 × 160 | VERTICAL | 32 |
| summary card 2  风险统计卡 (Risk Stat Card) | 106:19683 | 141 × 160 | VERTICAL | 46 |
| summary card 4  add icon 风险统计卡 (Risk Stat Card) | 106:19695 | 226 × 160 | VERTICAL | 10 |
| summary card 5 add icon 风险统计卡 (Risk Stat Card) | 106:19745 | 227 × 160 | VERTICAL | 34 |
| summary card 7 | 106:19762 | 310 × 133 | VERTICAL | 4 |
| summary card 8 | 106:19775 | 310 × 133 | HORIZONTAL | 4 |
| summary card add icon 8 | 106:19793 | 310 × 160 | HORIZONTAL | 4 |
| summary card 9 | 106:19809 | 169 × 133 | HORIZONTAL | 4 |
| small summary card | 106:19814 | 387 × 104 | VERTICAL | 10 |
| small summary card (Composite Layer) | 106:19850 | 387 × 104 | VERTICAL | 10 |

## Small Card

Both `106:19535` and `106:19547` on Page 2 are named `S2`, with `416 × 252` shells and `Fixed` axes. Use `106:19535` for the full filter header; `106:19547` has only a single-line title. Historical S1/S2 references `66:3898` / `66:4341` were not located in this round, and there is no verified S1 in the current package. Node IDs must be paired with their respective files.

| Full Header | Controls | Header Height | Data Slot x / y | Net W × H |
| --- | --- | ---: | --- | --- |
| S1 | AI / source actions, expand | 50 | 20 / 90 | 376 × 142 |
| S2 | Single-select filter, expand | 54 | 20 / 94 | 376 × 138 |

Fixed `padding 20`, header-to-content `gap 20`, `radius 6`. Header line spacing `4`, title `16/24`, expand slot `18 × 18`. S2 filter has top/bottom & left/right `padding 3/8`, `gap 8`, `radius 4`, and chevron `16`. Truncate long titles with ellipsis within their own slot; collapse metadata only when both sides are empty per template. Recalculate net height after collapsing.

Net Width = Outer Width − Left/Right Padding − Border Occupancy. Net Height = Outer Height − Top/Bottom Padding − Actual Header Height − Gap − Border Occupancy. Without borders, Minimum Outer Width = `2 × padding + max(Minimum Readable Header Width, Minimum Readable Content Width)`. Charts recalculate axes, shapes, and label coordinates based on the net slot.

## Big Card

| Page 2 Variant | Node | Reference W × H | W / H | Shell |
| --- | --- | --- | --- | --- |
| Big Card Layout 1 | 106:19504 | 1704 × 610 | Fixed / Fixed | Top/Right/Bottom/Left `20/20/52/20`, `gap 10`, `radius 10` |
| Big Card Layout 2 | 106:19492 | 1704 × 630 | Fixed / Hug | Same as above |

Layout 1's Tab Bar is `1664 × 32`, with the content reference area starting at `y62`. When selecting V3's T1/T2/T3, use corresponding full header heights `50/53/54`, with the table block starting at `y80/83/84`. Keep column headers fixed while the table body scrolls independently; reference height for column headers and standard rows is `40`. Bottom whitespace sits outside the scroll area; specified values of `20–40` may only be used for approved compact tables. Standard tables and tables with sparklines share the same appropriate shell, with columns selected per `SPEC Table columns`. V3's large-screen KPI `40` padding and `10` radius apply only to their corresponding proposed variants.

### Chart Content Nodes · Select Among Three Shells by Slot

Extract only the plot area along with its associated axes, units, legends, labels, and authorized states. Card titles, tools, and outer padding are provided by the host. The table below matches chart types to Page 2 while preserving original V5 component IDs and node records. Verify `0c` approvals and data requirements before use.

| V5 ID | Content Candidate Node | Minimum Data Structure (0c) | Candidate Functions Among the 42 Items (0d) |
| --- | --- | --- | --- |
| C-LINE | 106:18275 | Series ID, timestamp, value, unit | F-003, F-013, F-015, F-016, F-021, F-027, F-042 |
| C-COLUMN | 106:18343 | Category or discrete period, value, unit | F-024, F-032 |
| C-BAR | 106:18423 | Category ID, display name, comparable value, unit | F-004, F-014, F-020, F-040 |
| C-BUBBLE | 106:18496 | Point ID, X/Y values, third positive-scale value | No direct match |
| C-SANKEY | 106:18557 | Source, target, flow value, and unit | No direct match |
| C-BOX | 106:18646 | Group, Q1, median, Q3, upper/lower whisker values | F-026 |
| C-SCATTER | 106:18754 | Point ID, two X/Y values, and unit | F-039 |
| C-AREA | 106:18798 | Series, timestamp, value, fill baseline | No direct match |
| C-STEP | 106:18818 | Series ID, timestamp, state value | No direct match |
| C-DONUT | 106:18883 | Breakdown ID, breakdown value, total, unit | F-019 |
| C-FUNNEL | 106:18996 | Stage ID, sequence, cohort count on identical basis | No direct match |
| C-RADAR | 106:19079 | Dimension, series, score, common scale | No direct match |
| C-HEAT | 106:19600 (Visual candidate; business mapping TBD) | Personnel, time slot, workload, color scale, details | F-022 |

### V5 Function Index

Look up corresponding rows in `1b` following the candidate order below; place primary results, details, and filters into their respective slots. The Shell depends on the selected Frame and business capacity. A single chart type may serve multiple functions. Keep candidates separate from formal approvals. When rules are insufficient, retain known slots, use equal-sized placeholders in Stage B, and log the gaps.

| Function | Business Item | 0d Candidate Components | Layout | 1b Rules |
| --- | --- | --- | --- | --- |
| F-001 | Daily Management Summary | C-TBL | LYT-SUM | PL-001-01, PL-001-UI |
| F-002 | Key Event Prioritization | C-TBL | LYT-FOCUS | PL-002-01, PL-002-UI |
| F-003 | Cross-Metric Correlation Analysis | C-LINE / C-TBL | LYT-PAR | PL-003-01, PL-003-02, PL-003-UI |
| F-004 | Metric Dimension Filtering & Comparison | C-BAR / C-TBL | LYT-PAR | PL-004-01, PL-004-02, PL-004-UI |
| F-005 | Anomaly Impact Scope Linking | C-TBL | LYT-FOCUS | PL-005-01, PL-005-UI |
| F-006 | Decision Option Comparison | C-TBL | LYT-PAR | PL-006-01, PL-006-UI |
| F-007 | Similar Historical Decisions | C-TBL | LYT-FOCUS | PL-007-01, PL-007-UI |
| F-008 | Resolution Process Tracking | C-STAGE / C-TBL | LYT-FOCUS | PL-008-01, PL-008-02, PL-008-UI |
| F-009 | Decision Outcome Feedback | C-FORM | LYT-FOCUS | PL-009-01, PL-009-UI |
| F-010 | Metric Target Setting | C-FORM | LYT-FOCUS | PL-010-01, PL-010-UI |
| F-011 | Data Source Target Sync | C-FORM / C-TBL | LYT-FOCUS | PL-011-01, PL-011-02, PL-011-UI |
| F-012 | Current–Target–Gap Comparison | C-TBL | LYT-FOCUS | PL-012-01, PL-012-UI |
| F-013 | Stage Threshold Tracking | C-LINE / C-FORM / C-THRESH | LYT-FOCUS | PL-013-01, PL-013-02, PL-013-03, PL-013-UI |
| F-014 | Target Gap Ranking | C-BAR / C-TBL | LYT-SUM | PL-014-01, PL-014-02, PL-014-UI |
| F-015 | Target Achievement Path | C-LINE | LYT-SUM | PL-015-01, PL-015-UI |
| F-016 | YoY / MoM Analysis | C-TBL / C-LINE | LYT-FOCUS | PL-016-01, PL-016-02, PL-016-UI |
| F-017 | Custom Comparison Benchmark | C-FORM / C-TBL | LYT-FOCUS | PL-017-01, PL-017-02, PL-017-UI |
| F-018 | Safety & Quality Risk Matrix | C-MATRIX / C-TBL | LYT-FOCUS | PL-018-01, PL-018-02, PL-018-UI, PL-018-ROLE-ALL, PL-018-ROLE-DEPT |
| F-019 | Internal / External Discovery Comparison | C-STAT1 / C-DONUT / C-TBL | LYT-PAR | PL-019-01, PL-019-02, PL-019-03, PL-019-UI |
| F-020 | Quality Issue Ranking | C-BAR / C-TBL | LYT-SUM | PL-020-01, PL-020-02, PL-020-UI |
| F-021 | Workforce Efficiency Trend Analysis | C-LINE / C-TBL | LYT-PAR | PL-021-01, PL-021-02, PL-021-UI |
| F-022 | Personnel Workload Heatmap | C-HEAT / C-TBL | LYT-FOCUS | PL-022-01, PL-022-02, PL-022-UI |
| F-023 | Current Capacity Coverage Assessment | C-FORM / C-TBL | LYT-FOCUS | PL-023-01, PL-023-02, PL-023-UI |
| F-024 | Capacity Scenario Simulation | C-FORM / C-COLUMN / C-TBL | LYT-PAR | PL-024-01, PL-024-02, PL-024-03, PL-024-UI |
| F-025 | Task Backlog Diagnosis | C-TBL | LYT-FOCUS | PL-025-01, PL-025-UI |
| F-026 | Processing Duration Distribution | C-BOX / C-TBL | LYT-SUM | PL-026-01, PL-026-02, PL-026-UI |
| F-027 | Throughput Trend Analysis | C-LINE | LYT-SUM | PL-027-01, PL-027-UI |
| F-028 | High-Duration Low-Output Alert | C-QUAD / C-TBL | LYT-FOCUS | PL-028-01, PL-028-02, PL-028-UI |
| F-029 | High-Workload High-Error Identification | C-QUAD / C-TBL | LYT-FOCUS | PL-029-01, PL-029-02, PL-029-UI |
| F-030 | Reallocatable Capacity Identification | C-TBL | LYT-FOCUS | PL-030-01, PL-030-UI |
| F-031 | Reassignment Plan Comparison | C-TBL | LYT-PAR | PL-031-01, PL-031-UI |
| F-032 | Cross-Team Support Simulation | C-FORM / C-COLUMN / C-TBL | LYT-PAR | PL-032-01, PL-032-02, PL-032-03, PL-032-UI |
| F-033 | Strategic Goal Decomposition | C-TREE / C-TBL | LYT-SUM | PL-033-01, PL-033-02, PL-033-UI |
| F-034 | Improvement Theme Creation | C-FORM | LYT-FOCUS | PL-034-01, PL-034-UI |
| F-035 | Capability Gap Inventory | C-TBL | LYT-SUM | PL-035-01, PL-035-UI |
| F-036 | Capability Debt Identification | C-TBL | LYT-SUM | PL-036-01, PL-036-UI |
| F-037 | Metric–Action Matching | C-TBL | LYT-FOCUS | PL-037-01, PL-037-UI |
| F-038 | Quick Win / Long-Term Initiative Classification | C-TBL | LYT-SUM | PL-038-01, PL-038-UI |
| F-039 | Construction Project Priority Portfolio Map | C-SCATTER / C-TBL | LYT-FOCUS | PL-039-01, PL-039-02, PL-039-UI |
| F-040 | Project Prioritization Ranking | C-TBL / C-BAR | LYT-SUM | PL-040-01, PL-040-02, PL-040-UI |
| F-041 | Project Milestone Tracking | C-STAGE / C-TBL | LYT-FOCUS | PL-041-01, PL-041-02, PL-041-UI |
| F-042 | Dual-Track Construction Progress & Impact | C-LINE / C-TBL | LYT-PAR | PL-042-01, PL-042-02 |

Sources: [Page 2 Components](https://www.figma.com/design/w77VKc3kfNeIvXImAXfmwG/?node-id=106-17892) · [V5 Function Sheet](https://docs.google.com/spreadsheets/d/1PT8sv7fo0fuLnz_msjVwNH6U8IMmN17_y_JF2NreEAQ/edit#gid=179828662) · Desktop Original `v3Foundation_v2(3).md`.


**V4 Invocation Notes**　The internal directory name `Foundation_v2` inside the ZIP is a path. `manifest.json` locates nodes within the package; production launch approval depends on V5 approvals and reuse logs. Charts and table bodies are sample templates; pages must separately bind business records and rendering logic. Atom's `filter-change` only reports the field and selected value; read-only Stage B displays static conditions. For Scenario 1's new placements and calculation basis, see `场景1_桌面周检.md` (Scenario 1 Desktop Weekly Review); V5 source Slots are retained for traceability.