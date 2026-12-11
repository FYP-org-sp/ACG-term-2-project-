# Contributing

## The loop

1. **Pick or create an issue** on the Issues tab and assign it to yourself.
2. **Update main and branch off it:**
   ```bash
   git switch main
   git pull
   git switch -c feat/12-login-page
   ```
3. **Commit small, commit often** (see commit style below).
4. **Push and open a PR:**
   ```bash
   git push -u origin feat/12-login-page
   ```
   Then open the PR on GitHub (or `gh pr create`). Fill in the template and write `Closes #12` so the issue closes on merge.
5. **Get approval from @ashura-oss.** They are requested as reviewer automatically; fix review comments by pushing more commits to the same branch. Anyone can leave review comments, but only @ashura-oss's approval unlocks the merge.
6. **Squash and merge.** The branch is deleted automatically.
7. Back to step 2 for the next task.

You cannot push straight to `main`; GitHub will reject it. That is on purpose.

## Branch names

`<type>/<issue-number>-<short-description>`

| Type | Use for |
|---|---|
| `feat/` | a new feature |
| `fix/` | a bug fix |
| `docs/` | documentation only |
| `chore/` | setup, config, dependencies |
| `refactor/` | restructuring code without changing behaviour |

Example: `fix/27-crash-on-empty-input`

## Commit messages

```
<type>: <what changed, in present tense>
```

Examples: `feat: add login form`, `fix: handle empty input`, `docs: add setup steps`.

## Reviewing a PR

- Pull the branch and run it if you can, not just read the diff.
- Comment on anything unclear; use **Request changes** only for real problems.
- Approve when you would be happy to have it in `main`.

## Keeping your branch up to date

If `main` moved while you were working:

```bash
git switch main
git pull
git switch feat/12-login-page
git merge main
```

Fix any conflicts, commit, and push.

## Never commit

- Passwords, API keys, `.env` files
- Build output, `node_modules/`, virtual environments
- Large binaries (datasets, videos): share those another way
