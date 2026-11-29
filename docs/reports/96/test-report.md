# Test report: issue 96

Data-only change: the one changed file is `.agents/rules/repo-claude-md.md`, a generated Markdown rule file. No suite was run (law rule 34).

- R1: `old_root_rewrite.py --checkout <worktree> --claude-md` prints `DRY RUN: 0 lines in 0 files would change; 1 lines kept; 0 CLAUDE.md lines`.
- R2: `agy_repo_rules.py --repo <worktree> --check` prints `automation-scripts-96: ok`.
- R3: changed-file list is 1 Markdown file.
