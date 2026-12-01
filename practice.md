# Practice Log

## Shared baseline for the collaboration exercise

The final conflict result combines collaborator version A and repository owner version B.

## Conflict exercise record

- Shared starting line: `The final conflict result is: shared baseline.`
- OxygenOY's version A commit: [1569495](https://github.com/HeroineOY/git-practice-342403/commit/1569495937059658adbd8fd440e1d99ac61c03df), proposed `collaborator version A`.
- Repository owner's version B commit: [37fdccb](https://github.com/HeroineOY/git-practice-342403/commit/37fdccb645a314d29616863335e423ba8c525238), proposed `repository owner version B`.
- Git reported `CONFLICT (content): Merge conflict in practice.md` when `main` was merged into `collaboration/conflict-a`.
- Resolution commit: [dc62e3e](https://github.com/HeroineOY/git-practice-342403/commit/dc62e3e832fce73896b0c6760117fc5436e2bf96). I chose to combine both proposals so the final line records both contributors' input.
- OxygenOY opened [PR #2](https://github.com/HeroineOY/git-practice-342403/pull/2); it was merged into `main` as [4e0f7a5](https://github.com/HeroineOY/git-practice-342403/commit/4e0f7a59b125a736a4eb7149b0a5250993362416).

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

The shared baseline has been resolved and PR #2 is merged. The final line combines version A and version B.

Commands used for the collaboration conflict exercise:

```text
git fetch origin
git switch --track origin/collaboration/conflict-a
git merge main
git diff --check
git add practice.md
git diff --cached --check
git commit -m "docs: resolve collaboration merge conflict"
git push origin collaboration/conflict-a
gh pr merge 2 --repo HeroineOY/git-practice-342403 --merge
git switch main
git pull --ff-only
```
