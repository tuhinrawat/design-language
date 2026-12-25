# Design Language

A reusable design skill for Alter and other tools that can load a `SKILL.md`. The library starts with a neutral layout baseline and a project picker pattern.

## Install in Alter

1. Open **Integrations → Skills**.
2. In **From GitHub**, enter `https://github.com/tuhinrawat/design-language`.
3. Install the skill and use **Reload now** if prompted. Reimport the repository when you want to refresh the installed snapshot.

## Capture and update patterns

Open this repository as a Code project. From a different project, ask Alter to capture an approved pattern for the design library. Use the handoff to open this checkout and review the draft. After sending the draft, review the resulting file diff in **Changes** before committing and pushing.

Keep public examples generic. The repository uses relative paths so the installed skill can read the same files on any host. Put visual variants in `variants/`, reusable component patterns in `patterns/`, and link them from [SKILL.md](SKILL.md).
