# Lecture 10 – Task: Worker Node + Private Repo with the Git Plugin

> **Task:**
> 1. Configure a worker (slave) node `jenkins-node-1` and register it in the master `jenkins-server`.
> 2. Create a job on the master that **executes on the worker node**.
> 3. The job clones a **private** GitHub repo using the **Git plugin**.
> 4. All work happens on the worker in `/home/ec2-user/jenkins-agent`.

---

## 1. The setup

```
 jenkins-server (MASTER)                         jenkins-node-1 (WORKER)
 m7i-flex.large, ap-south-1b                     m7i-flex.large, ap-south-1b
 Jenkins + Java + Git                            Java + Git only (NO Jenkins)
 Jenkins UI on port 8080        --- SSH 22 --->  /home/ec2-user/jenkins-agent
 job is created here                             job runs + repo is cloned here
                                                         ^
                                                         | git clone (HTTPS + token)
                                                   GitHub private repo
```

**Why m7i-flex.large for the master?**
The Jenkins master is a Java web app with a GUI. It uses a lot of RAM (Java heap, plugins, UI, build history).
On small instances (t2/t3.micro, 1 GB RAM) the UI becomes very slow or Jenkins crashes with out-of-memory errors.
m7i-flex.large has 2 vCPU and **8 GB RAM**, which is enough.
The worker only runs builds, so it can be smaller if your builds are light. We use m7i-flex.large for both here.

**Why a separate worker?**
- The master stays fast because it only manages jobs and the UI.
- Builds can't break or fill up the master server.
- You can add more workers later to run more builds at once.

> ⚠️ **Check first:** Jenkins must be installed on **jenkins-server**, and `http://<jenkins-server-public-IP>:8080` should open the Jenkins UI.
> If the UI opens on **jenkins-node-1's** IP instead, you installed Jenkins on the wrong server.
> Either rename the instances (EC2 → click the name → edit) so the one running Jenkins is called `jenkins-server`, or install Jenkins on the right one ([Lecture 01](01-jenkins-master-aws-setup.md)).

---

## 2. Security Groups

**jenkins-server (master) SG:**

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| Custom TCP | 8080 | My IP |

**jenkins-node-1 (worker) SG:**

| Type | Port | Source | Why |
|---|---|---|---|
| SSH | 22 | **master's SG ID** (`sg-...` of jenkins-server) | Master can SSH into the worker |
| SSH | 22 | My IP | You can log in for setup |

> The worker does **not** need port 8080. Same region + same VPC → we use the worker's **private IP** (see [Lecture 02](02-agent-node-same-region.md) for private IP vs Elastic IP).

---

## 3. Prepare the worker node (jenkins-node-1)

SSH into **jenkins-node-1**:
```bash
ssh -i jenkins-key.pem ec2-user@<NODE-1-PUBLIC-IP>
```

Install Java (same major version as the master) and Git, and create the work folder:
```bash
sudo dnf update -y
sudo dnf install -y java-21-amazon-corretto-headless git

mkdir -p /home/ec2-user/jenkins-agent

java -version     # must show 21
git --version     # the Git plugin uses the git command on the node, so git MUST be here
```

> 📁 Linux paths are case-sensitive: `jenkins-agent` and `Jenkins-agent` are **different folders**.
> Pick one spelling and use exactly the same one in the node config.

> ❗ Do **not** install Jenkins on the worker. The master copies `remoting.jar` to it automatically.

---

## 4. SSH key: master → worker

On **jenkins-server** (master):
```bash
ssh-keygen -t ed25519 -f ~/.ssh/jenkins_agent_key -N ""
cat ~/.ssh/jenkins_agent_key.pub        # copy this
```

On **jenkins-node-1** (worker):
```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "<PASTE-PUBLIC-KEY>" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Test from the **master** using the worker's **private IP** (EC2 console → jenkins-node-1 → Private IPv4 address):
```bash
ssh -i ~/.ssh/jenkins_agent_key ec2-user@<NODE-1-PRIVATE-IP> "hostname && java -version && git --version"
```
Type `yes` the first time. If you see all three outputs, SSH is ready ✅

Copy the private key for Jenkins:
```bash
cat ~/.ssh/jenkins_agent_key
```

---

## 5. Register the worker in the master (Jenkins UI)

### 5.1 Credential for SSH
Jenkins → **Manage Jenkins** → **Credentials** → System → Global credentials → **Add Credentials**

| Field | Value |
|---|---|
| Kind | SSH Username with private key |
| ID | `node1-ssh-key` |
| Username | `ec2-user` |
| Private Key | Enter directly → paste the private key |

### 5.2 Create the node
Jenkins → **Manage Jenkins** → **Nodes** → **New Node** (or "Set up an agent" on the dashboard)

- Node name: `jenkins-node-1` → **Permanent Agent** → Create

| Field | Value |
|---|---|
| Number of executors | `2` |
| Remote root directory | `/home/ec2-user/jenkins-agent` |
| Labels | `worker node1` |
| Usage | Only build jobs with label expressions matching this node |
| Launch method | **Launch agents via SSH** |
| Host | `<NODE-1-PRIVATE-IP>` |
| Credentials | `ec2-user (node1-ssh-key)` |
| Host Key Verification Strategy | Manually trusted key Verification Strategy |
| Availability | Keep this agent online as much as possible |

**Save** → open the node → **Log**. The last line should be:
```
Agent successfully connected and online
```

### 5.3 Stop builds on the master
Manage Jenkins → Nodes → **Built-In Node** → Configure → **Number of executors = `0`** → Save.
Now every job must run on a worker. The master only manages.

---

## 6. Private repo access (GitHub token)

### 6.1 Create a token in GitHub
GitHub → profile photo → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**
- Repository access: **Only select repositories** → pick your private repo
- Permissions → Repository permissions → **Contents: Read-only**
- Generate → **copy the token now** (GitHub shows it only once)

(Classic token also works: scope `repo`.)

### 6.2 Add it to Jenkins
Manage Jenkins → Credentials → Global → **Add Credentials**

| Field | Value |
|---|---|
| Kind | **Username with password** |
| Username | your GitHub username |
| Password | **the token** (not your GitHub password) |
| ID | `github-private-repo` |

> GitHub stopped accepting account passwords for git over HTTPS. You must use a token.

---

## 7. Create the job on the master that runs on the worker

Jenkins → **New Item** → name `private-repo-on-worker` → **Freestyle project** → OK

### General
- ✅ **Restrict where this project can be run** → Label Expression: `node1`
  (Jenkins shows "Label node1 matches 1 node" ✅)

### Source Code Management → **Git** (this is the Git plugin)
| Field | Value |
|---|---|
| Repository URL | `https://github.com/<your-username>/<private-repo>.git` |
| Credentials | `github-private-repo` |
| Branch Specifier | `*/main` (or `*/master` if your repo uses that) |

> If the URL field shows a red error like "Failed to connect to repository", that check runs from the **master**.
> Look at the error: it usually means the token or URL is wrong.

### Build Steps → Execute shell
```bash
echo "===== Where am I? ====="
whoami
hostname
echo "Workspace: $WORKSPACE"

echo "===== Repo info ====="
echo "Branch: $GIT_BRANCH"
echo "Commit: $GIT_COMMIT"
git log -1 --oneline

echo "===== Files from the private repo ====="
ls -la

echo "===== Agent folder ====="
ls -la /home/ec2-user/jenkins-agent
ls -la /home/ec2-user/jenkins-agent/workspace
```

**Save** → **Build Now** → click build `#1` → **Console Output**.

---

## 8. Verify the task is done

In the Console Output:
- [ ] `Building remotely on jenkins-node-1` near the top → the job ran on the **worker**, not the master
- [ ] `hostname` shows the **worker's** private hostname (e.g. `ip-172-31-...`), not the master's
- [ ] `Cloning repository https://github.com/...` and `Checking out Revision ...` → private repo cloned with the Git plugin
- [ ] `Workspace: /home/ec2-user/jenkins-agent/workspace/private-repo-on-worker`
- [ ] `Finished: SUCCESS`

Check on the worker yourself:
```bash
ssh -i jenkins-key.pem ec2-user@<NODE-1-PUBLIC-IP>
ls /home/ec2-user/jenkins-agent/workspace/private-repo-on-worker
```
You should see the files of your private repo ✅

Check the master has **no** copy of the repo:
```bash
sudo ls /var/lib/jenkins/workspace/     # private-repo-on-worker should NOT be here
```

---

## 9. Common errors

| Error | Fix |
|---|---|
| Job stuck: "Waiting for next available executor on node1" | Node is offline, or the label in the job doesn't match the node's label |
| `Authentication failed for 'https://github.com/...'` | Wrong token / token has no access to this repo / used your password instead of a token |
| `repository not found` | Wrong URL, or the token can't see this private repo |
| `git: command not found` / "Cannot run program git" | Install git on **the worker**: `sudo dnf install -y git` |
| `couldn't find remote ref refs/heads/main` | Your branch is `master` → change Branch Specifier to `*/master` |
| Node log: `Connection timed out` | Worker SG doesn't allow port 22 from the master SG, or you used the public IP with an SG-based rule |
| Node log: `java: command not found` / version error | Install Java 21 on the worker |
| Node log: `Permission denied (publickey)` | Public key not in the worker's `~/.ssh/authorized_keys`, or username isn't `ec2-user` |

---

## 10. (Optional) Same job using an SSH deploy key instead of a token

1. On the **master**: `ssh-keygen -t ed25519 -f ~/github_deploy -N ""`
2. GitHub repo → Settings → **Deploy keys** → Add → paste `~/github_deploy.pub` (read-only).
3. Jenkins → Credentials → Add → **SSH Username with private key** → Username `git` → paste `~/github_deploy` → ID `github-deploy-key`.
4. Manage Jenkins → **Security** → **Git Host Key Verification Configuration** → **Accept first connection**.
5. In the job: Repository URL `git@github.com:<your-username>/<private-repo>.git`, Credentials `github-deploy-key`.
6. Delete the key files from the master after adding them to Jenkins: `rm ~/github_deploy ~/github_deploy.pub`

---

⬅️ [Lecture 09](09-jenkins-sudo-access.md) | 🏠 [README](README.md)
