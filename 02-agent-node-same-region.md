# Lecture 02 – Agent Node in the Same Region

> Goal: Create a new EC2 (agent) in the **same region** as the master, connect the master to it over SSH,
> and run a simple job that works inside the `/home/ec2-user/jenkins-agent` folder.

---

## 1. Concept (simple)

```
 [ Jenkins Master ]  ---- SSH (port 22, private IP) ---->  [ Agent EC2 ]
   UI + control                                           work runs here
                                                          /home/ec2-user/jenkins-agent
```

- The master logs in to the agent over **SSH**, copies `agent.jar`, and starts it.
- Same region + same VPC, so we use the **private IP** (fast, free, safe).
- **Do not install Jenkins on the agent.** It only needs **Java** (and git).

### Two ways to connect in the same region

| | **Way 1: Private IP** ✅ (recommended) | **Way 2: Elastic IP (public)** |
|---|---|---|
| Host in the node config | Agent's **Private IPv4** (e.g. `172.31.x.x`) | Agent's **Elastic IP** |
| Agent SG – port 22 source | `jenkins-master-sg` (SG ID) | `<MASTER-EIP>/32` (master also needs an Elastic IP) |
| Does the IP change on Stop/Start? | **No** – a private IP stays the same for the life of the instance | No – that's what the Elastic IP is for |
| Traffic goes over | AWS internal network | Public internet |
| Cost | Free | Small hourly Elastic IP / public IPv4 charge + some data transfer |
| Security | Better – port 22 is never exposed to the internet | Port 22 is reachable from the internet (limited to the master's IP) |

**Use Way 1 (private IP)** whenever both servers are in the same region and VPC. That's what the steps below use.

Use **Way 2** only if the servers are in different VPCs (without peering) or you want the same setup as the cross-region lecture.
For Way 2, just change two things in the steps below:
1. Allocate Elastic IPs for both master and agent (EC2 → Elastic IPs → Allocate → Associate).
2. Agent SG port 22 source = `<MASTER-EIP>/32`, and in the node config set **Host** = `<AGENT-EIP>`.

> Note: when the master connects to the agent's **public/Elastic IP**, AWS sees the traffic coming from the master's **public IP**, not its SG. So the "source = master SG" rule only works with the **private IP**.

---

## 2. Create the agent EC2

EC2 → **Launch instance** (same region as the master)

| Setting | Value |
|---|---|
| Name | `jenkins-agent-1` |
| AMI | Amazon Linux 2023 (x86) |
| Instance type | m7i-flex.large (t3.micro / t3.small is fine for light work) |
| Key pair | Same `jenkins-key` (same region, so the same key works) |
| VPC / Subnet | **The same VPC as the master** (default VPC) |
| Security group | New → `jenkins-agent-sg` |
| Storage | 20 GB gp3 |

### Agent Security Group

| Type | Port | Source | Why |
|---|---|---|---|
| SSH | 22 | **`jenkins-master-sg`** (select the SG ID, like `sg-0abc...`) | Only the master can SSH into the agent |
| SSH | 22 | My IP | So you can log in and set it up |

> 💡 Using the **master's Security Group** as the source (instead of an IP) is the best trick. The rule keeps working even if the master's IP changes.
> (This only works inside the same region/VPC. Not across regions — see Lecture 03.)

---

## 3. Prepare the agent server

Log in to the agent (from your laptop):
```bash
ssh -i jenkins-key.pem ec2-user@<AGENT-PUBLIC-IP>
```

Install + create the folder:
```bash
sudo dnf update -y
sudo dnf install -y java-21-amazon-corretto-headless git

# Jenkins will use this folder
mkdir -p /home/ec2-user/jenkins-agent

java -version   # should show 21 (keep the same major version as the master)
```

> ⚠️ The agent's Java version should **match** the master (both 21). An older version will fail to connect.

---

## 4. Create an SSH key for Master → Agent

Log in to the **master** and create a new key pair (only for the Jenkins agent):

```bash
ssh-keygen -t ed25519 -f ~/.ssh/jenkins_agent_key -N ""
cat ~/.ssh/jenkins_agent_key.pub     # copy this PUBLIC key
```

On the **agent**, add the public key:
```bash
mkdir -p ~/.ssh
echo "<PASTE-PUBLIC-KEY-HERE>" >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Test from the **master** (use the agent's **Private IP** — "Private IPv4 address" in the EC2 console):
```bash
ssh -i ~/.ssh/jenkins_agent_key ec2-user@<AGENT-PRIVATE-IP> "hostname && java -version"
```
Type `yes` the first time. If you see the hostname and Java version → SSH is ready ✅

Now copy the **private key** (it goes into Jenkins):
```bash
cat ~/.ssh/jenkins_agent_key
```
(Copy everything from `-----BEGIN OPENSSH PRIVATE KEY-----` to `-----END ...-----`.)

> Shortcut: If both instances use the same `jenkins-key.pem`, you can paste the `.pem` content as the private key. A separate key is safer and cleaner though.

---

## 5. Add a credential in Jenkins

Jenkins → **Manage Jenkins** → **Credentials** → **System** → **Global credentials** → **Add Credentials**

| Field | Value |
|---|---|
| Kind | **SSH Username with private key** |
| ID | `agent-ssh-key` |
| Description | Jenkins agent SSH key |
| Username | `ec2-user` |
| Private Key | **Enter directly** → Add → paste the private key |

Click **Create**.

---

## 6. Create the node in Jenkins

Jenkins → **Manage Jenkins** → **Nodes** → **New Node**

- Node name: `agent-1` → **Permanent Agent** → Create

| Field | Value |
|---|---|
| Number of executors | `2` (how many jobs can run at the same time) |
| **Remote root directory** | `/home/ec2-user/jenkins-agent` |
| **Labels** | `linux agent1` (jobs use this label to run on this node) |
| Usage | *Only build jobs with label expressions matching this node* |
| **Launch method** | **Launch agents via SSH** |
| Host | `<AGENT-PRIVATE-IP>` |
| Credentials | `ec2-user (agent-ssh-key)` |
| Host Key Verification Strategy | **Manually trusted key Verification Strategy** (trusts the key on first connect) |
| Availability | Keep this agent online as much as possible |

**Save**. Click `agent-1` in the node list → open **Log**. At the end you should see:
```
Agent successfully connected and online
```

> Don't see "Launch agents via SSH"? → Manage Jenkins → Plugins → Available → install **SSH Build Agents**.

### (Optional, best practice) Stop builds on the master
Manage Jenkins → Nodes → **Built-In Node** → Configure → **Number of executors = 0** → Save.
Now all jobs run only on agents and the master stays free.

---

## 7. Simple task: work inside the agent folder

Jenkins → **New Item** → name `agent-test` → **Freestyle project** → OK

1. **General** → ✅ *Restrict where this project can be run* → Label Expression: `agent1`
2. **Build Steps** → *Add build step* → **Execute shell**:
   ```bash
   echo "Which server am I on:"
   hostname
   echo "Current folder (workspace):"
   pwd

   # Create a file in the agent's main folder
   echo "Hello from Jenkins - build #$BUILD_NUMBER - $(date)" >> /home/ec2-user/jenkins-agent/hello.txt
   cat /home/ec2-user/jenkins-agent/hello.txt

   ls -la /home/ec2-user/jenkins-agent
   ```
3. **Save** → **Build Now**
4. On the left, click build `#1` → **Console Output**.

Expected:
- `hostname` shows the **agent's** name/IP (not the master's) ✅
- `pwd` → `/home/ec2-user/jenkins-agent/workspace/agent-test`
- `hello.txt` gets one new line on every build

Check on the agent yourself:
```bash
cat /home/ec2-user/jenkins-agent/hello.txt
ls /home/ec2-user/jenkins-agent/workspace/
```

> 📁 Jenkins creates a separate folder for each job: `<remote root>/workspace/<job-name>`. The `remoting/` folder and `remoting.jar` also appear in this root automatically.

---

## ✅ Lecture 02 Checklist

- [ ] `jenkins-agent-1` EC2 created, SG allows 22 only from the master SG
- [ ] Java 21 + git on the agent, folder `/home/ec2-user/jenkins-agent`
- [ ] Master → Agent SSH key test passed
- [ ] Jenkins credential `agent-ssh-key` created
- [ ] Node `agent-1` is **online**
- [ ] `agent-test` job created `hello.txt` on the agent

⬅️ [Lecture 01](01-jenkins-master-aws-setup.md) | ➡️ [Lecture 03 – Agent in a different region](03-agent-node-different-region.md)
