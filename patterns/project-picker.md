# Project picker pattern

Use this pattern when people switch among existing projects, open a folder, or clone a repository. Keep the current project visible until the next project opens.

| Action | Information and controls |
| --- | --- |
| Recent projects | Show the project name first and the location or branch as secondary text. Filter the list when it is long. |
| Browse folders | Show a navigable location, parent action, and folder list. Keep the selected path visible beside the Open action. |
| Clone repository | Show the repository URL and the destination. Keep progress and errors in the dialog until the clone is usable. |

At phone widths, stack the main controls, let the list scroll independently, and keep the primary action reachable. Names with similar prefixes still need a distinguishing suffix or path. Empty recent history should lead directly to browsing or cloning.

Test that keyboard focus enters the picker, follows reading order, and returns to its trigger on close. Verify an empty recent list, a long directory path, a failed clone, and successful selection on both phone and desktop.
