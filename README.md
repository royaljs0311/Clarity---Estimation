# Clarity — Detailed Estimation and Engagement Proposal

**Prepared for:** Counterpoint <br/>
**Date:** 27 April 2026 <br/>
**Version:** 1.0

---

## 1. Executive summary

This document sets out the proposed scope, effort, schedule and engagement model for completing the Clarity internal tool, building on the proof of concept already deployed on AWS Amplify.

Following your responses to my earlier clarification questions, the picture is now clear enough to commit to a firm estimate. The work is split across five buckets — workflow and data integrity, the report editor framework and its section editors, the reviewer experience and reference data, the preview and LaTeX export, and final polish and infrastructure.

Headline numbers:

- **Total estimated effort:** ~720 hours
- **Indicative duration:** approximately 18 weeks of elapsed time
- **Proposed kick-off:** Monday 4 May 2026
- **Indicative completion:** early September 2026

---

## 2. My understanding of the project

Clarity is an internal tool that captures structured information about manufacturing companies in the aerospace and defence supply chain. The core unit of content is a **company profile**, which feeds into one or more **reports**, each covering a specific product area such as Environmental Control Systems, Landing Gear or Engine Components.

A profile is authored in two layers. The first is the **cross-report layer** — written once per company and reused across every report — covering ownership, description and history, financials, locations, customers, M&A, and recent developments. The second is the **report-specific layer** — written once per company per report — covering a report-specific introduction, capabilities, customers and contracts, strategy, the Counterpoint commentary, and a set of inclusion toggles that decide whether the cross-report ownership, locations, contracts and M&A lists are pulled into that particular report.

The proof of concept already implements the editorial workflow (save edits, switch between current and draft, submit for review, reviewer actions, approve, delete, autosave with a navigation guard, move report applicability) and the cross-report fields. The work in this engagement focuses on the report-specific authoring surface, the reviewer experience, the preview and export pipeline, and final polish ahead of internal rollout.

Based on your confirmation, the data model already supports per-save revisions, with each data point keyed by `companyID`, `general or report-name`, `profile section`, and `draftID`, alongside a status flag for draft versus published content. I will keep this structure intact and avoid changes that would require a backfill.

---

## 3. Engagement model and approach

The proposed working model:

- **Resourcing.** 1 software engineer.
- **Working hours.** 8 engineering hours per working day.
- **Quality.** Each feature is self-tested against its acceptance criteria; you exercise the change on staging; issues are logged and worked down between features.
- **Environments.** A two-environment topology: a **staging** environment for ongoing development and your review, and a **production** environment as the canonical deployment. Both hosted in `eu-west-2`.
- **Definition of done.** A backlog item is complete when it has been merged to staging, demonstrated against its acceptance criteria, and acknowledged by you in writing.

---

## 4. Scope of work

The scope below reflects the backlog you provided, refined by your answers to my clarification questions. Items already marked complete in the proof of concept are not re-estimated.

### 4.1 Workflow and data integrity

This bucket finishes the editorial workflow already in place and hardens the data layer for daily use.

- **Administrative unblock for stuck drafts.** A new admin view that lists every company profile currently checked out, by user and timestamp, with a force-reassign action that records an audit entry on the affected draft.
- **Nightly backups.** Configuration of point-in-time recovery and scheduled on-demand backups for every DynamoDB table the application uses, in `eu-west-2`, with a documented restore runbook.
- **Staging environment.** A properly configured staging environment that mirrors production, with branch-based deployment so every pull request is testable in isolation when needed.
- **History rollback.** An admin interface that lets a user choose a profile, pick a date and time, and roll the profile back to that point. Because the per-save revision foundation already exists in the data model, this becomes a focused piece of work on the rollback action and its admin interface, rather than a foundational rewrite.
- **Reviewer notes on change requests.** A note field on the request-changes transition, displayed alongside the draft when the original author returns to edit it.
- **Submitter visibility.** The reviewer sees who submitted the draft directly in the review header.
- **Save shortcut.** Pressing Ctrl+S saves the current draft and confirms with a non-blocking notification.

### 4.2 Report editor framework and section editors

This is the heart of the engagement. It introduces the navigation surface for reports inside a profile, and the report-specific editing surface that the proof of concept currently lacks.

The report-specific data shape, as you described, is uniform across sections: a `include_section` flag, a small set of inclusion booleans for the cross-report content the section pulls in, and a `report_specific_intro` rich-text field. I will build a single shared section component on top of this shape, then specialise it for each section. This keeps build effort and ongoing maintenance lower than a per-section bespoke approach.

- **Sidebar and section framework.** The profile sidebar lists the reports applicable to the company. Each report expands into its sections. Each section opens its own editor. Routes, breadcrumbs, and keyboard navigation are part of this work.
- **Report-specific introduction, ownership, M&A, locations, capabilities, customers and contracts, strategy, recent developments, and Counterpoint comment.** Each section is a thin specialisation of the shared component. The M&A section uses four separate inclusion checkboxes — being acquired, doing acquisitions, divesting, and joint ventures — each with its own commentary field. The Customers and contracts section integrates with the aircraft programmes catalogue described below.
- **Financials.** A richer specialisation that includes the table builder for the financial table types described in your template (entity-wide financials, segment, revenue breakdown, subsidiary, and other), with currency, financial year ending, source and notes, plus the table shortcode that the editor inserts into the rich-text body. The table itself is rendered at preview and export time, not inside the editor — this matches the rendering model you described.

The shortcode behaviour, per your guidance, is render-only. The editor inserts a small piece of text such as `[Company P&L>Entity-wide financials]`. The preview and the LaTeX export resolve that text into the corresponding rendered table. There is no editor-side parsing or live preview of the resolved table inside the editor.

### 4.3 Reviewer experience and reference data

- **Field-level diff highlighting.** When a reviewer opens a draft, fields that differ from the published version are highlighted, and the reviewer can see the previous value in a side panel. Per your direction, this is field-level rather than character-level. This delivers the practical benefit of the feature in roughly half the time of a full inline diff and is the right trade-off for the reviewer's actual workflow.
- **Aircraft programmes catalogue.** A two-level hierarchical catalogue, where a programme has a family (for example A320neo) and optional series under it (for example A321-XLR). The admin can upload a CSV of approximately 400 entries, which is the size you indicated. Where a programme is not yet in the list, the user can type a free-text value in the customers and contracts section. The customer picker lets the user pick at either the family or the series level.
- **Engine programmes catalogue.** A flat catalogue with the same upload and free-text fallback. I will mirror the aircraft model so that, if you decide later to introduce a hierarchy for engines, the change is small.

### 4.4 Preview and LaTeX export

These two features share the same underlying assembled-document model.

- **Shortcode resolver.** A single resolver that takes the rich-text body and the structured tables and quotes attached to a section, and produces a flat ordered list of content blocks. Used by both the preview and the LaTeX export.
- **Preview.** A separate browser window that renders the assembled report in HTML and updates as the author types in the editor.
- **LaTeX export.** The admin can export a `.tex` file for any report-profile section. The exporter reuses the assembled-document model produced by the resolver and serialises it as LaTeX, applying the necessary escaping and structural mapping for tables, lists and special symbols. Per your direction, the deliverable is the source file. Server-side compilation to PDF is out of scope.

### 4.5 Polish and infrastructure

- **Sign-in and landing page redesign.** A clean MUI-based redesign of the landing page and the sign-in page.
- **Styling pass.** A consistency review across the application covering fonts, icon set, density and spacing.
- **Custom subdomain.** Cutover to `clarity.counterpoint.aero`, including domain configuration in Amplify, DNS, and certificate validation.

---

## 5. Detailed estimation

The hours below are given as a low-to-high range to reflect the uncertainty in each item.

### 5.1 Workflow and data integrity

| # | Item | Hours (low – high) |
|---|---|---|
| A1 | Administrative unblock for stuck drafts | 18 – 24 |
| A2 | Nightly DynamoDB backups in `eu-west-2` | 8 – 14 |
| A3 | Staging environment, branch deploys, promotion process | 14 – 18 |
| A4 | History rollback to a chosen point in time | 16 – 24 |
| A5 | Reviewer notes on change requests | 8 – 10 |
| A6 | Submitter visibility for reviewer | 6 – 8 |
| A7 | Ctrl+S save shortcut | 6 – 8 |
| | **Subtotal** | **76 – 106** |

### 5.2 Report editor framework and section editors

| # | Item | Hours (low – high) |
|---|---|---|
| B1 | Sidebar, section framework, shared section component | 30 – 38 |
| B2 | Section: Introduction (report-specific) | 8 – 10 |
| B3 | Section: Ownership | 8 – 10 |
| B4 | Section: M&A with four-checkbox split and commentary | 10 – 14 |
| B5 | Section: Financials with table builder and shortcode chips | 22 – 28 |
| B6 | Section: Locations | 8 – 10 |
| B7 | Section: Capabilities | 8 – 10 |
| B8 | Section: Customers and contracts with hierarchical aircraft picker | 16 – 22 |
| B9 | Section: Strategy | 8 – 10 |
| B10 | Section: Recent developments | 8 – 10 |
| B11 | Section: Counterpoint comment | 8 – 10 |
| | **Subtotal** | **134 – 172** |

### 5.3 Reviewer experience and reference data

| # | Item | Hours (low – high) |
|---|---|---|
| C1 | Field-level diff highlighting in review mode | 24 – 36 |
| C2 | Aircraft programmes catalogue, hierarchical, CSV upload, free-text fallback | 24 – 36 |
| C3 | Engine programmes catalogue, CSV upload, free-text fallback | 10 – 16 |
| | **Subtotal** | **58 – 88** |

### 5.4 Preview and LaTeX export

| # | Item | Hours (low – high) |
|---|---|---|
| D1 | Shortcode resolver shared between preview and export | 10 – 16 |
| D2 | Preview window with assembled HTML and live updates | 40 – 56 |
| D3 | LaTeX export from the assembled-document model | 40 – 56 |
| | **Subtotal** | **90 – 128** |

### 5.5 Polish and infrastructure

| # | Item | Hours (low – high) |
|---|---|---|
| E1 | Sign-in and landing page redesign | 8 – 14 |
| E2 | General styling pass | 10 – 16 |
| E3 | Custom subdomain `clarity.counterpoint.aero` | 6 – 8 |
| | **Subtotal** | **24 – 38** |

### 5.6 Total estimated effort

| Bucket | Hours (low – high) |
|---|---|
| Workflow and data integrity | 76 – 106 |
| Report editor framework and section editors | 134 – 172 |
| Reviewer experience and reference data | 58 – 88 |
| Preview and LaTeX export | 90 – 128 |
| Polish and infrastructure | 24 – 38 |
| **Engineering subtotal** | **382 – 532** |

Together with testing, deployments, project communication and the usual contingency, the total estimated effort for the engagement is:

> **720 hours**

At eight engineering hours per working day, this corresponds to approximately **18 weeks of elapsed time**.

---

## 6. Indicative schedule

The schedule below is based on a Monday 4 May 2026 kick-off. Dates are indicative; I will firm them up at kick-off.

| Week | Milestone | Deliverables |
|---|---|---|
| 1 (4 May) | Kick-off and spike | Project setup, environment audit, Tiptap diff and shortcode spike, schedule baseline |
| 2 – 3 | Foundations | Staging environment, nightly backups, sidebar and shared section framework, save shortcut |
| 4 – 8 | Section editors and reference data | Report-specific section editors, aircraft and engine catalogues, customers picker |
| 9 – 10 | Reviewer experience | Field-level diff, reviewer notes, submitter visibility, history rollback, administrative unblock |
| 11 – 14 | Preview and export | Shortcode resolver, preview window, LaTeX export, end-to-end run against your existing template |
| 15 – 16 | Polish | Sign-in and landing page, styling pass, subdomain cutover |
| 17 – 18 | Acceptance and handover | Final walkthrough, fixes, runbooks for backups and rollback, handover notes |

I propose two go / no-go checkpoints — one at the end of week 3 (foundations complete) and one at the end of week 10 (editor and reviewer flow ready for end-to-end use). These give you natural points to redirect scope or pause the engagement if priorities change.

---

## 7. Assumptions

The estimate is built on the following assumptions, drawn from your answers and from the proof of concept as it stands today.

- The rich-text editor is Tiptap and remains so for the duration of the engagement.
- Per-save revisions are already persisted in the data model, with the keying you described, and rollback can be implemented without a data migration.
- The report-specific data shape is uniform across sections (`include_section`, a small set of inclusion booleans, and a `report_specific_intro` rich-text field), and I am free to introduce a shared section component on this shape.
- Shortcodes are a render-time concern only; the editor stores the shortcode as plain text, and the preview and export resolve it.
- Diff highlighting is field-level, not character-level.
- LaTeX deliverable is a `.tex` source file; PDF compilation is out of scope.
- The aircraft programmes list is approximately 400 entries, hierarchical to two levels, and changes infrequently.
- Engine programmes are flat for now, with the data shape ready to support a hierarchy later if needed.
- Hosting region is `eu-west-2` for both staging and production.
- Authentication and user management remain on Amplify-managed Cognito as configured in the proof of concept.
- Existing data in the proof of concept is the starting state; no migration of historical data from any prior system is required.
- Acceptance testing is performed by your team on the staging environment, with my support during demos and through async messages.

---

## 8. Risks and mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Diff library does not handle Tiptap node types as expected | Medium | Medium | Resolved in the week 1 spike; if a library swap is needed, there is time before the diff feature begins in week 9. |
| LaTeX rendering quirks for edge-case content (nested lists, special characters, table layout) | Medium | Medium | Run the LaTeX export against your real Collins template early in week 11 and iterate against actual content rather than synthetic samples. |
| Hierarchical catalogue and customer picker introduce more complexity than expected | Low | Low | Two-level hierarchy is a known pattern; additional hours are already allocated on the catalogue item and on the customers picker to absorb iteration. |
| Scope additions discovered during build-out (for example new section types, additional shortcodes, additional report types) | Medium | Variable | Handled per section 9. |
| Your availability for review and acceptance | Low | Medium | Demos are weekly and acceptance items can be batched if you are away. |
| Key-person availability (illness or unforeseen absence) | Low | Medium | I will flag any expected absences in advance and keep the staging environment, repository and documentation in a state that supports continuity. |

---

## 9. Handling scope changes

The estimate covers the scope listed in section 4. Small adjustments and clarifications are absorbed within the existing estimate. Anything larger — say, a new section type, a new report, or a change to the data model — I will flag in advance with a short note on the additional hours involved, so that you can decide whether to add it now, defer it, or drop something else from scope. I will keep a short running list of these items in our shared channel so nothing gets lost.

---

## 10. Out of scope

The following are explicitly outside this engagement and would be addressed in a follow-on phase:

- The external-user surface of the application. Internal data model decisions will keep external use in mind, including the hide-from-external-users flag, but the external-facing surfaces are not built here.
- Server-side LaTeX-to-PDF compilation.
- Migration of historical data from any prior system.
- Native mobile applications or mobile-specific layouts beyond responsive web behaviour.
- Single sign-on integration with a corporate identity provider, beyond the existing Amplify-managed authentication.

---

## 11. Acceptance criteria per bucket

To remove ambiguity at the end of each bucket, I propose the following acceptance criteria:

- **Workflow and data integrity:** an administrator can identify a stuck draft and reassign it; a profile can be rolled back to a chosen point in time; nightly backups have run successfully on three consecutive nights and a restore has been tested into the staging environment.
- **Report editor framework:** every report-specific section listed in section 4.2 can be opened from the sidebar, edited, saved as a draft, submitted for review, and published.
- **Reviewer experience and reference data:** a reviewer opening a draft can see which fields differ from the published version, who submitted the draft, and any notes left when changes are requested. The aircraft and engine catalogues can be uploaded from CSV, edited, and consumed in the customers and contracts section, including selection at family or series level for aircraft.
- **Preview and LaTeX export:** for a given report profile, the preview opens in a separate window and refreshes as the editor changes content; a `.tex` export produces a file that compiles cleanly with the same toolchain you currently use for the Collins template, given equivalent input.
- **Polish and infrastructure:** the application is reachable at `clarity.counterpoint.aero`, the sign-in and landing pages match the agreed design, and the styling pass items are signed off via a short walkthrough.

---

## 12. Next steps

To move forward, I would like to:

1. Confirm the kick-off date of Monday 4 May 2026, or align on an alternative.
2. Receive access to the AWS account, the Amplify environments, the source repository, and any design assets to reuse for the styling pass.
3. Agree the communication channel for written updates and the recurring slot for the weekly demo.
4. Sign off this proposal and the approach to scope changes described in section 9.

I am ready to begin the week 1 spike on confirmation, and will share a baselined schedule with concrete dates against every milestone within the first three days.

---

*End of document.*
