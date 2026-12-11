# AGENTS.md

On initial AI agent usage, invoke a sandbox using steps in support/python/PYTHON.md

Do not execute code external to this folder.
Do not modify files external to this folder.
Request permission when requesting files external to this folder.

Exception: CLI logins may save their credentials outside this folder, in the tool's default location
(e.g. `neon login` → `~/.config/neonctl/`). This covers saving credentials only. It does not allow installing
tools globally or changing other files outside this folder, which still need permission.

## GitHub Accounts

Several GitHub accounts are logged in to the `gh` CLI. Approved accounts may be used for git operations in this
folder without asking first, including switching to one with `gh auth switch --user <account>`
(which saves to `~/.config/gh/`). Switch back to the previously active account when done.

Approved accounts:

- DesktopFolders

Ask before using any other account.

## Start Website

Each site runs in its own folder on its own port. Before starting a site, check that its port is free:
`lsof -nP -iTCP:<port> -sTCP:LISTEN`. If the port is already taken by the same site, it is already running.

Sites:

- Cal: folder `commons/cal`, port 3000, setup in `support/cal/README.md`. Hosted at https://commons-cal.vercel.app (deploy: `support/cal/vercel-deploy.sh`)

When adding a site, give it an unused port, add it to the list above and a section below.

### Secrets in `commons/.env`

`commons/.env` holds the secrets for every site component, so each name must start with its component's prefix:
`CAL_DATABASE_URL`, not `DATABASE_URL`.

- Never add generic names like `DATABASE_URL`, `NEXTAUTH_SECRET` or `PORT` to `commons/.env`. Two sites would clash, and direnv loads the file into every shell in `commons/`.
- Exception: tokens for shared tools keep the tool's own name, e.g. `NEON_API_KEY` and `VERCEL_TOKEN`.
- Keep each site's non-secret settings in its own env file (e.g. `cal/.env`), under the names the site expects.
- Run site commands through `site-env <PREFIX>` (in `support/bin/`, which is on the PATH via `.envrc`). It exports each `PREFIX_NAME` as `NAME` for that one command:
  `site-env CAL yarn start` → Cal sees `DATABASE_URL`.

### Cal (port 3000)

Cal optionally uses a Neon PostgreSQL database (see `support/neon/README.md`). Its secrets are the `CAL_*` entries in `commons/.env`.
If `cal/` is missing, or `CAL_DATABASE_URL` in `commons/.env` is empty, follow `support/cal/README.md` steps 0-4 first.
If `cal/apps/web/.next` is missing, run `site-env CAL yarn build` first.

```bash
cd cal
PORT=3000 site-env CAL yarn start
```

Open http://localhost:3000

## Pull

- **"pull"** or **"pull all"**: pull commons, every initialized submodule (listed in `.gitmodules`: engine, localsite, veil and studio-square), and every git-ignored clone in this folder (`cal` when present).
- **"pull [name]"**: pull only that repo.

The script's first line, `git pull --ff-only`, pulls commons itself. That updates the submodule commits commons records, but not the files checked out in each submodule, so the loop after it updates each submodule separately on its default branch (origin's HEAD on GitHub, usually `main`). Run from the commons folder; the loop uses `bash -c` since zsh doesn't split unquoted variables:

```bash
git pull --ff-only
bash -c '
for p in $(git config -f .gitmodules --get-regexp "^submodule\..*\.path$" | awk "{print \$2}"); do
  [ -e "$p/.git" ] || { echo "$p: not initialized"; continue; }
  [ -z "$(git -C "$p" status --porcelain)" ] || { echo "$p: uncommitted changes, skipped"; continue; }
  start=$(git -C "$p" rev-parse --short HEAD)
  git -C "$p" fetch -q origin || { echo "$p: fetch failed"; continue; }
  git -C "$p" remote set-head origin -a >/dev/null 2>&1
  def=$(git -C "$p" symbolic-ref --short -q refs/remotes/origin/HEAD); def=${def#origin/}; def=${def:-main}
  branch=$(git -C "$p" symbolic-ref --short -q HEAD)
  if [ -z "$branch" ]; then
    git -C "$p" merge-base --is-ancestor HEAD origin/$def || { echo "$p: detached HEAD has commits not on origin/$def, skipped"; continue; }
    git -C "$p" checkout -q $def
  elif [ "$branch" != "$def" ]; then
    echo "$p: on branch $branch, skipped"; continue
  fi
  git -C "$p" merge --ff-only -q origin/$def || { echo "$p: cannot fast-forward"; continue; }
  end=$(git -C "$p" rev-parse --short HEAD)
  [ "$start" != "$end" ] && echo "$p: $start -> $end ($(git -C "$p" rev-list --count $start..$end) commits)"
done
for p in */; do
  p=${p%/}
  [ -d "$p/.git" ] && git check-ignore -q "$p" && { git -C "$p" pull --ff-only -q && echo "$p: pulled" || echo "$p: pull failed"; }
done
true'
git status --short
```

- Report each submodule that moved, using the commit checked out before the pull and the one after, as the script prints. Don't compare the local branch before and after: it's often older than the detached commit that was checked out.
- Report anything skipped or failed, and ask before resolving it. For a skipped detached HEAD or a failed fast-forward, merge rather than reset, so no local commits are lost.
- Afterwards, `git status` shows ` M <submodule>` for each submodule now newer than the commit commons records. A pull leaves those pointer updates uncommitted: don't commit them unless asked.
- **Repository not found** on a fetch or pull usually means the wrong `gh` account is active. commons, veil and studio-square are `DesktopFolders` repos (see GitHub Accounts above). engine and localsite are public `ModelEarth` repos.

## Push

- Pushing a submodule includes this webroot's pointer to it: when asked to push (or commit and push) changes in a submodule, commit and push them in the submodule first, then commit and push the updated submodule pointer in this repo, unless asked not to update the webroot. Commit only that pointer, not other pending changes here.

## Git Commits

Never add AI Agent attribution or co-authored-by lines to commits.