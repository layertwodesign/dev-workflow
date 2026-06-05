# LayerTwo Dev Workflow Rules
**Locked 2026-06-05 by Cam.** Applies to: Cam, Erick, Jerry, Greg, and any Claude Code instance on any project.

## North Star
**GitHub is the only source of truth. Vercel is a mirror.**
No deploy bypasses Git. Ever. If you can't `git push`, you don't deploy.

---

## The 8 Rules (non-negotiable)

### 1. Every project lives in `github.com/layertwodesign/<repo>`
- One repo per Vercel project. Repo name matches Vercel project name exactly.
- Private by default. Public only when Cam says so.
- `main` is the production branch. Vercel auto-deploys `main` to production and every other branch to a preview URL.

### 2. Never `vercel deploy` from CLI on a Git-linked project
- `vercel deploy` skips Git. That breaks the source of truth.
- If you need a preview: `git checkout -b feat/whatever && git push -u origin feat/whatever`. Vercel will build it and post the preview URL.
- The only exception is bootstrapping a brand-new project before the repo exists. Once linked, CLI deploys are forbidden.

### 3. Pull before you work. Push before you stop.
```
git pull --rebase origin main      # at the start of every session
# … work …
git add -A && git commit -m "…"
git push origin <branch>           # at the end of every session, even if mid-feature
```
If two people might touch the same project in the same day, **branch.** Don't commit to `main` directly unless it's a one-line fix.

### 4. Branches over commits-on-main
- New work: `git checkout -b feat/<short-name>` (or `fix/`, `chore/`, `wip/`).
- Open a PR when ready, even if you're the only reviewer. The PR is the handoff artifact.
- Merge via "Squash and merge" so `main` stays linear and readable.
- Delete the branch after merge.

### 5. The `.gitignore` is sacred
Every new project starts with this minimum:
```
node_modules/
.next/
.vercel/
.env
.env.local
.env.*.local
*.log
.DS_Store
dist/
build/
out/
```
Never commit `.env*` files. Never commit `.vercel/`. Never commit `node_modules/`. If you accidentally push a secret: rotate the secret, then `git filter-repo` to scrub it.

### 6. Secrets live in Vercel env vars, not in code
- Local dev: `.env.local` (ignored).
- Production: Vercel dashboard → Project → Settings → Environment Variables.
- Pull them down with `vercel env pull .env.local` after `vercel link`.
- Never paste a secret into a commit message, README, or code comment.

### 7. Conflicts go to PR, not to chat
- If `git pull --rebase` hits a conflict, resolve it in a branch + PR. Don't paste diffs to each other in Telegram.
- If you can't figure out the conflict, leave the branch unmerged and ask. Don't force-push to `main`.

### 8. Claude Code instances follow the same rules
Both Cam's and Erick's Claude Codes must:
- Read this file at session start: `/Users/jerry/workspace/strategy/dev-workflow-rules.md` (or the GitHub mirror once it's there).
- Never run `vercel --prod` on a Git-linked project. Push to `main` instead.
- Never commit to `main` directly on shared projects. Always branch.
- Always `git pull --rebase origin main` before starting work.
- Always `git status` clean before ending a session — either commit + push, or `git stash` with a clear name.
- Show the human their `git log --oneline -10` and `git status` at session end.

---

## Project bootstrap checklist (new repo from scratch)
For Cam's or Erick's Claude Code to run on a brand-new project:

```bash
# 1. Inside the project folder
git init -b main
echo "node_modules/\n.next/\n.vercel/\n.env\n.env.local\n.env.*.local\n*.log\n.DS_Store\ndist/\nbuild/\nout/" > .gitignore
git add -A
git commit -m "Initial commit"

# 2. Create the GitHub repo (requires gh CLI or web UI)
gh repo create layertwodesign/<repo-name> --private --source=. --remote=origin --push

# 3. Tell Jerry the repo URL. Jerry will link it to the Vercel project.
```

## Linking an existing Vercel project to a repo
This is Jerry's job. The human says "link <project> to <repo>" and Jerry does it via the Vercel API. Future deploys then go through Git automatically.

---

## What Jerry + Greg need to know
- **Jerry** is the Vercel/GitHub plumbing operator. Linking, env vars, domain config.
- **Greg** stays out of CLI deploys. If Greg needs to ship code, he opens a PR like everyone else.
- Neither Jerry nor Greg pushes to `main` on a shared project without a PR.
- Both bots respect the same `.gitignore`, branch, and PR rules as the humans.

---

## Common failure modes (and what to do)

| Failure | Fix |
|---|---|
| "I pushed but Vercel didn't deploy" | Check project is git-linked, branch is `main` (or your preview branch), and the `vercel.json` / `next.config.ts` builds locally. |
| "Vercel is deploying the wrong commit" | Someone ran `vercel deploy` from CLI. Run `git push --force-with-lease origin main` to re-sync. |
| "My changes disappeared" | Someone force-pushed over them. Find the commit in `git reflog` and recover. Don't force-push without `--force-with-lease`. |
| "Erick and I both committed to main and now it's broken" | Branch from now on. Revert the broken commit, re-apply both changes in separate PRs. |
| "I committed a secret" | Rotate the secret immediately. Then scrub with `git filter-repo --invert-paths --path .env` and force-push. |

---

## TL;DR for Claude Code system prompts
Paste this into the system prompt of any Claude Code session:

> You are working on a LayerTwo project. Source of truth is GitHub at `layertwodesign/<repo>`. Vercel deploys from `main` automatically. NEVER run `vercel deploy` or `vercel --prod` on a Git-linked project — push to a branch and let Vercel build the preview. ALWAYS `git pull --rebase origin main` at session start. ALWAYS commit + push at session end. New work goes on a branch + PR, never directly on `main`. Read `/Users/jerry/workspace/strategy/dev-workflow-rules.md` (on Cam's machine) or `github.com/layertwodesign/dev-workflow` for the full rules.
