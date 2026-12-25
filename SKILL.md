---
name: design-language
description: Choose an existing design variant before building or restyling a web or mobile interface. Apply its tokens, responsive rules, and interaction patterns across the whole screen. Capture reusable patterns from an approved design for review in this library.
---

# Design language

1. Identify the product, platform, and requested variant. Read the project's existing design tokens and conventions. Use the variant named by the user or project. If no variant is named and the project has no established system, use the starter as a baseline and identify that choice before editing.
2. Read the variant file and the patterns that match the request. In Alter, use `read_skill` with a relative `file` path.
3. Apply the tokens consistently to navigation, content, and controls. Preserve the selected variant across screens, including loading, empty, error, focused, disabled, and selected states where applicable.
4. Check the actual UI at a narrow phone width and a desktop width. Test keyboard navigation, long labels, and the relevant empty and error states. Report what you verified and any checks you could not run.

## Library

| Variant | Use it for | Spec |
| --- | --- | --- |
| `starter` | A new interface with no established design system. | [Starter](variants/starter.md) |

| Pattern | Use it for | Spec |
| --- | --- | --- |
| Project picker | Selecting a recent project, browsing folders, or cloning a repository. | [Project picker](patterns/project-picker.md) |

## Capture a pattern

When asked to learn from a project, describe the decision, when it applies, which tokens or states it uses, and how to verify it. Keep reusable rules and synthetic examples. Remove private paths, credentials, internal copy, and app-specific assets before sharing.

If Alter Code offers `stage_design_pattern`, use it to prepare the proposed rules for the library project. In the library, update the matching variant or pattern and its index entry as needed. Keep approved rules unless the proposed change supersedes them. Review and commit through the library's own Changes panel.
