# Repository instructions

## Source-only commit policy

These rules apply to every session in this repository and take precedence over
conflicting repository instructions below.

1. Commit source files only: `.tex`, `.bib`, `.sty`, `.bst`, `.cls`,
   `latexmkrc`, `Makefile`, and source figures. The rules in `.gitignore`
   express José Iovino's intended tracking policy.
2. Never use `git add -f` or `git add --force`, and never commit a file that
   `.gitignore` excludes. If you think a file should be tracked against
   `.gitignore`, ask José first.
3. Never commit compiled PDFs, LaTeX build files (`.aux`, `.bbl`, `.log`,
   `.toc`, `.out`, `.synctex.gz`, `.fdb_latexmk`, `.fls`), or files produced
   by scripts, including `*.generated.json`, `*.generated.tex`, and other
   `*.generated.*` files.
4. Before every commit, run `git status` and inspect the complete staged
   list with `git diff --cached --name-status`. Check that no staged addition
   or modification is a build product or an ignored file. Use
   `git check-ignore --no-index` when checking ignored status for files
   already in the index. Staged deletions that only stop tracking build
   products are permitted; keep their working copies.
