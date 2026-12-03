# Lecture 04 – Creating a Project (Job) in Jenkins

> Goal: Understand the main project types and configure a Freestyle job properly.

---

## 1. Project types

| Type | What it is | When to use |
|---|---|---|
| **Freestyle project** | Click through the UI and write steps | Learning, small tasks |
| **Pipeline** | Write the whole flow as code (Groovy) | Real projects, kept in version control → [Lecture 07](07-pipeline-jenkinsfile.md) |
| **Multibranch Pipeline** | A pipeline created automatically for every git branch | Team projects |
| **Folder** | Groups jobs together | When you have many jobs |

---

## 2. Create a Freestyle job – step by step

Dashboard → **New Item** → name `hello-freestyle` → **Freestyle project** → OK

### General
- **Description**: "My first job"
- ✅ **Discard old builds** → Max # of builds to keep: `10` (stops the disk filling up)
- ✅ **This project is parameterized** → *String Parameter*
  - Name: `NAME`, Default: `Shubham`
- ✅ **Restrict where this project can be run** → `agent1` (the label from Lecture 02)

### Source Code Management
- **None** for now (git comes in Lectures 05 and 06)

### Triggers (when the job runs by itself)
| Option | Meaning |
|---|---|
| Build periodically | Run on a schedule. E.g. `H/15 * * * *` = every 15 min |
| Poll SCM | Check git for changes, build if something changed |
| GitHub hook trigger | Run right away on a GitHub push (Lecture 06) |
| Build after other projects | Run after another job finishes |

> Cron format: `MINUTE HOUR DAY MONTH WEEKDAY`. `H` = Jenkins picks a random minute to spread the load.
> Example: `H 9 * * 1-5` = Mon–Fri around 9 AM.

### Environment
- ✅ **Delete workspace before build starts** (clean folder every time)
- ✅ **Add timestamps to the Console Output**

### Build Steps → Execute shell
```bash
echo "Hello $NAME"
echo "Job: $JOB_NAME | Build: $BUILD_NUMBER"
echo "Node: $NODE_NAME | Workspace: $WORKSPACE"

mkdir -p output
echo "Build $BUILD_NUMBER by $NAME" > output/result.txt
```

### Post-build Actions
- **Archive the artifacts** → `output/*.txt` (the file is saved in Jenkins and you can download it)

**Save** → **Build with Parameters** → enter NAME → Build.

---

## 3. How to read a build

- **Console Output** – full log
- Icon color: ✅ Green = Success, ❌ Red = Failed, 🟡 Yellow = Unstable, ⚪ Grey = Aborted
- **Workspace** – browse the files created on the agent
- **Build Artifacts** – archived files

---

## 4. Useful built-in variables

| Variable | Value |
|---|---|
| `$BUILD_NUMBER` | 1, 2, 3 ... |
| `$JOB_NAME` | job name |
| `$WORKSPACE` | job folder path |
| `$NODE_NAME` | which node it ran on |
| `$BUILD_URL` | link to this build |
| `$GIT_COMMIT`, `$GIT_BRANCH` | when using the Git plugin (Lecture 06) |

Full list: `http://<MASTER-IP>:8080/env-vars.html`

---

## 5. Chaining jobs (Upstream → Downstream)

Job `build-app` → Post-build → **Build other projects** → `deploy-app`
Now `deploy-app` runs automatically when `build-app` passes.

---

## ✅ Lecture 04 Checklist
- [ ] `hello-freestyle` ran with a parameter
- [ ] Artifact can be downloaded
- [ ] Cron triggers understood

⬅️ [Lecture 03](03-agent-node-different-region.md) | ➡️ [Lecture 05 – Git without plugin](05-git-without-plugin.md)
