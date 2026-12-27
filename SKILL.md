---
name: goetia-preflight
description: Run 18 website QA checks before launch or client handoff. Use for pre-publish review, website launch readiness, or "افحص الموقع قبل النشر", including Arabic RTL and English sites.
---

# Goetia Preflight

Use the requested URL or start the project's documented preview. Identify environment, routes, templates, forms and locales from navigation, sitemap and available source. Ask for a target only if ambiguous. Audit by default. When fixes are requested, preserve the design, patch the source and rerun affected checks and the project build. Never treat a review as permission to publish.

Use a real browser at 360 and 1440 CSS pixels and check narrow layouts at 320. Inspect each distinct template in each available language. Cover every reachable in-scope route and control where feasible. Record sampling and inaccessible states. Use synthetic data in isolated tests. Require explicit authorization for real submissions, messages, purchases or other external changes. Redact private data.

## Checks

1. Links — Follow safe navigation and redirects. Check anchor targets, dead ends and soft errors. Distinguish blocked requests from broken destinations.
2. Buttons — Activate each safe control by pointer and keyboard. Verify the intended result and recovery from errors. Isolate consequential actions in tests.
3. Mobile menu — Open, navigate, dismiss and reopen. Verify focus, scrolling and backdrop cleanup.
4. Horizontal overflow — Compare document and viewport widths. Locate offending elements and visually check clipping with menus open and closed.
5. Images — Rank by transferred bytes and compare natural sizes with rendered sizes and pixel density. When fixing, compress oversized assets and compare quality and bytes before and after.
6. RTL — Check language and direction attributes, reading order, directional icons and mixed phone numbers, prices and Latin text. Switch back to English where available.
7. Arabic typography — Verify loaded fonts, joined letters, diacritics, weights and line height in headings, inputs and buttons.
8. Placeholders — Inspect rendered copy, metadata and empty states for template text, dummy contacts and unfinished content.
9. Spelling — Proofread each locale including errors and labels. Preserve dialect and brand names.
10. Favicon — Resolve icon references and verify the browser loads the correct artwork.
11. Titles — Compare document titles across routes and locales, including after client navigation.
12. Social preview — Inspect initial HTML for share title, description, URL and image. Check absolute image URL, reachability and crop. Separate local validation from public crawler access.
13. WhatsApp — Check decoded destination against approved contact details and verify prefilled text and mobile handoff. Stop before sending.
14. Forms — Trace each form to its intended recipient or store. Verify receipt using an authorized test and independent destination evidence. A success banner alone cannot prove delivery.
15. Confirmations — Test invalid input, failure and success states in isolation. Verify localized feedback, retry behavior and promised receipts separately.
16. Missing page — Open an unknown safe path directly. Check HTTP 404, useful localized copy and working recovery links. Flag fallback pages returning 200.
17. Privacy — Check footer and form links, readability and consistency with observed collection and tracking. Report discrepancies without certifying legal compliance.
18. Copyright — Compare the displayed year or range with the current date and verify the owner. Preserve intentional historical dates.

## Report

Lead with Ready, Blocked (confirmed launch blocker), or Incomplete (coverage gaps without a confirmed blocker). Include target, tested widths, locales and coverage. Give all 18 numbered results with Pass, Fail, Unverified or N/A and concise evidence or reason. Keep partial coverage explicit. For failures give severity, route, reproduction steps, expected and actual behavior, and fix or retest outcome. Prioritize broken user journeys. Never infer a pass from source inspection alone for a runtime check.

## Final release decision

Before issuing the verdict, identify the candidate revision and environment. Reconcile the 18 browser checks with available build, regression, UI, security and performance evidence for that same release. Record owner, rollback path and any missing production evidence. Reject stale results as proof. Mark confirmed release blockers Blocked and unresolved required checks Incomplete. Keep these gates separate from the 18 numbered results. Give a retest step per blocker. A Ready verdict does not authorize deployment.
