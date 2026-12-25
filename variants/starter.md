# Starter variant

Use these baseline decisions when a project has no existing design system. Prefer the project's existing semantic color variables and typography wherever provided.

## Spacing and type

| Role | Value |
| --- | --- |
| Spacing scale | 4, 8, 12, 16, 24, 32 px |
| Page gutter | 16 px on phones, 24 px on larger screens |
| Section separation | 24 px |
| Form control and row gap | 8 px |
| Body text | 16 px with a line height around 1.5 |
| Metadata | 13 or 14 px with sufficient contrast |
| Primary phone controls | At least 44 px tall |

Assign semantic roles for page background, surface, foreground, secondary text, border, accent, focus, danger, and success. Check each foreground against its actual background in both theme modes when both are supported. Use labels or icons with text for statuses that matter.

## Controls and layout

- Give each section a clear purpose and one primary action. Keep destructive actions apart from frequent actions.
- Use a fluid, single-column layout on narrow screens. Allow long paths and filenames to wrap or truncate with a way to reveal the full value.
- Keep visible focus on interactive controls and restore focus after closing a dialog. Keep keyboard order aligned with reading order.
- Keep loading, empty, and error messages where the related content would appear. Leave the user with a clear way forward.
- Verify a 390 px phone viewport and a 1440 px desktop viewport. Check long names, keyboard navigation, and the relevant error state.
