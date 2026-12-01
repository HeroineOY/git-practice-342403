# Practice Log

## Shared baseline for the collaboration exercise

The final conflict result combines collaborator version A and repository owner version B.

## Conflict exercise record

- Shared starting line: `The final conflict result is: shared baseline.`
- OxygenOY's version A commit: [1569495](https://github.com/HeroineOY/git-practice-342403/commit/1569495937059658adbd8fd440e1d99ac61c03df), proposed `collaborator version A`.
- Repository owner's version B commit: [37fdccb](https://github.com/HeroineOY/git-practice-342403/commit/37fdccb645a314d29616863335e423ba8c525238), proposed `repository owner version B`.
- Git reported `CONFLICT (content): Merge conflict in practice.md` when `main` was merged into `collaboration/conflict-a`.
- Resolution: combine both proposals in the final line so the log records both contributors' input.
- OxygenOY opened [PR #2](https://github.com/HeroineOY/git-practice-342403/pull/2); it remains the PR for the conflict exercise.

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
