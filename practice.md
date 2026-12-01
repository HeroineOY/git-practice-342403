# Practice Log

## Shared baseline for the collaboration exercise

The final conflict result is: repository owner version B.

## Commands used so far

The following commands were used to create the baseline and start the personal feature branch:

```text
git add README.md practice.md
git diff --cached --check
git commit -m "docs: add shared practice baseline"
git push -u origin main
git switch -c feature/intro
git add README.md
git commit -m "docs: describe practice exercise goals"
```

The personal feature branch contains two meaningful commits and was merged through [PR #1](https://github.com/HeroineOY/git-practice-342403/pull/1). The PR is now merged into `main`.

Additional commands used for the personal PR and synchronization:

```text
git push -u origin feature/intro
gh pr create --repo HeroineOY/git-practice-342403 --base main --head feature/intro
gh pr merge 1 --repo HeroineOY/git-practice-342403 --merge
git switch main
git pull --ff-only
```

The shared baseline line above is unchanged. The collaboration and conflict-resolution exercise is pending the classmate's branch and PR.
