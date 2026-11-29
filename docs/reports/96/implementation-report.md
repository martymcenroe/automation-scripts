# Implementation report: issue 96

The earlier rewrite (issue 94) already changed the repository's own files. The move check still listed two lines in `.agents/rules/repo-claude-md.md` (lines 72 and 80), the agy copy that `agy_repo_rules.py` generates and `old_root_rewrite.py` never rewrites.

What changed: `.agents/rules/repo-claude-md.md` was regenerated with `agy_repo_rules.py --apply`. 3 lines changed: 2 lines now read `cd /home/mcwiz/Projects/AssemblyZero` instead of `cd /c/Users/mcwiz/Projects/AssemblyZero`, and the generated header carries the new source hash for the AssemblyZero CLAUDE.md.

Rewrite: `old_root_rewrite.py --claude-md --apply` found 0 lines to change. Restored lines: none.

Check: `agy_repo_rules.py --check` prints `automation-scripts-96: ok`. The last dry run: `DRY RUN: 0 lines in 0 files would change; 1 lines kept; 0 CLAUDE.md lines` (the kept line is a record).
