# Lecture 06 – Git Setup WITH the Plugin + GitHub Webhook

> Goal: Connect a repo using the Git plugin and run the Jenkins job automatically on every `git push`.

---

## 1. Check plugins
Manage Jenkins → **Plugins** → **Installed** should have (they come with suggested plugins):
- **Git**
- **GitHub** (for webhooks)
- **Credentials Binding**

If missing, install from **Available plugins** → restart Jenkins.

git must be installed on the node (`sudo dnf install -y git`).

---

## 2. Create a GitHub credential (for private repos)

1. GitHub → Settings → Developer settings → **Personal access tokens (classic)** → Generate
   - Scope: `repo` (add `admin:repo_hook` if Jenkins should manage webhooks)
2. Jenkins → Manage Jenkins → Credentials → Global → Add
   - Kind: **Username with password**
   - Username: GitHub username
   - Password: **the token** (not your GitHub password!)
   - ID: `github-creds`

> Public repos don't need a credential.

---

## 3. Freestyle job with the Git plugin

New Item → `git-with-plugin` → Freestyle

| Section | Setting |
|---|---|
| General | Restrict to `agent1` |
| **Source Code Management** | **Git** |
| Repository URL | `https://github.com/<user>/<repo>.git` |
| Credentials | `github-creds` (if private) |
| Branch Specifier | `*/main` |
| **Triggers** | ✅ **GitHub hook trigger for GITScm polling** |
| Build Steps → Execute shell | (below) |

```bash
echo "Branch: $GIT_BRANCH"
echo "Commit: $GIT_COMMIT"
ls -la
```

Save → run **Build Now** once manually (the webhook trigger only works after the first build).

What the plugin gives you:
- Automatic clone/pull
- A **Changes** page with the commit list
- `$GIT_COMMIT`, `$GIT_BRANCH` variables
- Webhook support

---

## 4. GitHub Webhook setup

### Step 1: Open port 8080 for GitHub
The master SG has 8080 set to **My IP** → GitHub cannot reach it.
- Change 8080 → Source **Anywhere (0.0.0.0/0)**
  (safer: only GitHub's hook IP ranges – the `hooks` list at https://api.github.com/meta)

> ⚠️ After making 8080 public, use a **strong admin password**. Also use an Elastic IP so the webhook URL doesn't change.

### Step 2: Fix the Jenkins URL
Manage Jenkins → **System** → Jenkins URL = `http://<MASTER-EIP>:8080/`

### Step 3: Add the webhook in GitHub
GitHub repo → **Settings → Webhooks → Add webhook**

| Field | Value |
|---|---|
| Payload URL | `http://<MASTER-EIP>:8080/github-webhook/` (**the trailing `/` is required**) |
| Content type | `application/json` |
| Events | Just the push event |
| Active | ✅ |

Add webhook → **Recent Deliveries** should show a **green tick (200)**.

### Step 4: Test
Change any file in the repo → commit → push. `git-with-plugin` runs automatically ✅
The build page says: *"Started by GitHub push by <user>"*.

---

## 5. Webhook not working? (quick checks)

| Problem | Fix |
|---|---|
| Red ❌ "timed out" on GitHub | 8080 not open for GitHub in the SG |
| 403 / 404 | URL must end with `/github-webhook/` |
| 200 but no build | "GitHub hook trigger" not ticked, repo URL doesn't match the job's URL, or no manual build was run first |
| IP changed | Use an Elastic IP and update the webhook URL |

---

## 6. Plugin vs No Plugin

| Feature | No plugin (L05) | With plugin (L06) |
|---|---|---|
| Clone/pull | Your own script | Automatic |
| Credentials | Manual binding | Pick from dropdown |
| Commit history page | ❌ | ✅ |
| Webhook trigger | ❌ | ✅ |
| Pipeline `checkout scm` | ❌ | ✅ |

---

## ✅ Lecture 06 Checklist
- [ ] `github-creds` created
- [ ] Job clones via Git SCM
- [ ] Webhook is green (200)
- [ ] A push starts a build automatically

⬅️ [Lecture 05](05-git-without-plugin.md) | ➡️ [Lecture 07 – Pipeline (Jenkinsfile)](07-pipeline-jenkinsfile.md)
