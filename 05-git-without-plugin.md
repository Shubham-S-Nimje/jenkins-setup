# Lecture 05 – Git Setup WITHOUT a Plugin

> Goal: Clone/pull a repo and build using only shell commands, without the Git plugin.
> This shows what the plugin does for you behind the scenes.

---

## 1. When is this useful?
- You are not allowed to install plugins
- You need a custom git command
- You want to understand the concept

**Downside:** no commit info, no changelog, no webhook trigger – those are plugin features.

---

## 2. Requirement
**git must be installed** on the node where the job runs:
```bash
sudo dnf install -y git
git --version
```

---

## 3. Public repo – Freestyle job

New Item → `git-no-plugin` → Freestyle

- Restrict to label: `agent1`
- Source Code Management: **None** ❗ (we are not using the plugin)
- Build Steps → **Execute shell**:

```bash
REPO_URL="https://github.com/<your-username>/<your-repo>.git"
BRANCH="main"
DIR="app"

if [ -d "$DIR/.git" ]; then
  echo "Repo already exists -> pulling"
  cd "$DIR"
  git fetch origin
  git checkout "$BRANCH"
  git reset --hard "origin/$BRANCH"
else
  echo "First time -> cloning"
  git clone -b "$BRANCH" "$REPO_URL" "$DIR"
  cd "$DIR"
fi

echo "Latest commit:"
git log -1 --oneline
ls -la
```

> Don't tick "Delete workspace before build starts" here, or it will clone fresh every time.

Save → Build Now → the Console Output shows the latest commit ✅

---

## 4. Private repo – without the plugin

### Method 1: SSH Deploy Key (recommended)
On the **agent** (where the job runs):
```bash
ssh-keygen -t ed25519 -f ~/.ssh/github_deploy -N ""
cat ~/.ssh/github_deploy.pub
```
GitHub → Repo → **Settings → Deploy keys → Add deploy key** → paste the public key → Save.

SSH config on the agent:
```bash
cat >> ~/.ssh/config <<'EOF'
Host github.com
  IdentityFile ~/.ssh/github_deploy
  StrictHostKeyChecking accept-new
EOF
chmod 600 ~/.ssh/config

ssh -T git@github.com    # should say "successfully authenticated"
```

Change `REPO_URL` in the job:
```bash
REPO_URL="git@github.com:<your-username>/<your-repo>.git"
```

> The job runs on the agent as `ec2-user` (because the SSH credential uses username ec2-user), so ec2-user's `~/.ssh` is used.

### Method 2: Token (with Credentials Binding)
1. GitHub → Settings → Developer settings → **Personal access tokens** → create a token (repo read access).
2. Jenkins → Credentials → Add → **Username with password** → username = GitHub username, password = token, ID = `github-token`.
3. Job → Environment → ✅ **Use secret text(s) or file(s)** → *Username and password (separated)* → USER var `GH_USER`, PASS var `GH_TOKEN`, credential `github-token`.
4. Shell:
   ```bash
   git clone "https://${GH_USER}:${GH_TOKEN}@github.com/<your-username>/<your-repo>.git" app
   ```
   Jenkins hides the token in the log as `****`.

> ❌ Never write a token directly in the shell script.

> Note: "Credentials Binding" is itself a plugin (it comes with suggested plugins). "Without plugin" here means without the **Git** plugin.

---

## 5. Auto trigger (without the plugin)
Webhooks don't work without the plugin. Options:
- **Build periodically** → `H/10 * * * *` (build every 10 min)
- Skip the build if nothing changed (add after the clone/pull, inside the repo folder):
  ```bash
  OLD=$(cat ../last_commit 2>/dev/null)
  NEW=$(git rev-parse HEAD)
  [ "$OLD" = "$NEW" ] && { echo "No new changes"; exit 0; }
  echo "$NEW" > ../last_commit
  ```

---

## ✅ Lecture 05 Checklist
- [ ] Public repo cloned/pulled with shell
- [ ] Private repo works with a deploy key
- [ ] Understood what the plugin does automatically

⬅️ [Lecture 04](04-first-project-freestyle.md) | ➡️ [Lecture 06 – Git with plugin](06-git-with-plugin-webhook.md)
