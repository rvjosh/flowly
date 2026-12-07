# Required reading and delivery order

- Before changing code, read the spec of the area you change (find it in `docs/SPEC-OUTLINE.md`) and the `docs/PROGRESS.md` entries for that area. Search these large files instead of reading them whole.
- The user's later single-root decision supersedes multi-repo product behavior. Read `docs/SINGLE-ROOT-SPEC.md` before modifying project, task, workspace or tool behavior.
- Write or update the spec before implementing a feature: behavior, errors, data contracts and acceptance criteria. A spec holds the contract only; progress, review rounds and history go to `docs/PROGRESS.md` or `docs/verification/`. Keep it in sync with changes. Routine implementation choices within the accepted scope do not require another approval.
- Record completed, failed, and unrun checks separately. A plugin reporting `running` alone does not prove UI or agent behavior.
