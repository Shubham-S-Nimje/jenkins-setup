# Lecture 03 – Agent Node in a Different Region

> Goal: The master is in one region (e.g. **Mumbai `ap-south-1`**) and the agent is in another (e.g. **N. Virginia `us-east-1`**).
> Connect them.

---

## 1. What is different from the same region?

| Item | Same region (Lecture 02) | Different region (this lecture) |
|---|---|---|
| IP | Private IP works | **Private IP does not work** (different VPC/network). Use the **public IP** |
| SG source | Could use the master's SG ID | SG ID **does not work**. Use the master's **public IP/32** |
| Key pair | Same `.pem` | Key pairs are per region → create a **new key pair** |
| Speed | Fast | A bit slower (longer distance), small data transfer charge |

> 🔑 Most important: put an **Elastic IP on both sides**. Otherwise the IP changes on Stop/Start and the connection breaks.

---

## 2. Three ways (pick one)

| Option | How | When to use |
|---|---|---|
| **A. SSH via public IP** ✅ (recommended) | Master → SSH to the agent's public IP | Simplest, same as Lecture 02 |
| **B. Inbound agent (WebSocket)** | The agent connects to the master itself (port 8080) | When you cannot open the agent's port 22 to the outside |
| **C. VPC Peering** | Join both VPCs, then private IP works | Advanced / company setups |

---

## Option A – SSH via Public IP (Recommended)

### Step 1: Give the master an Elastic IP
Region: **the master's region (ap-south-1)**
EC2 → **Elastic IPs** → Allocate → Associate → `jenkins-master`.
Note this IP: `<MASTER-EIP>`

### Step 2: Create the agent in the other region
Switch region from the top-right corner → **us-east-1**

EC2 → Launch instance:

| Setting | Value |
|---|---|
| Name | `jenkins-agent-usa` |
| AMI | Amazon Linux 2023 (x86) |
| Instance type | m7i-flex.large / t3.micro |
| Key pair | **New** → `jenkins-key-usa` (.pem) |
| Public IP | Enable |
| SG | New → `jenkins-agent-usa-sg` |

**Security Group rules:**

| Type | Port | Source | Why |
|---|---|---|---|
| SSH | 22 | `<MASTER-EIP>/32` | Only the master can connect |
| SSH | 22 | My IP | So you can log in for setup |

Give this agent an **Elastic IP** too (allocate it in us-east-1) → `<AGENT-EIP>`

### Step 3: Prepare the agent
```bash
ssh -i jenkins-key-usa.pem ec2-user@<AGENT-EIP>

sudo dnf update -y
sudo dnf install -y java-21-amazon-corretto-headless git
mkdir -p /home/ec2-user/jenkins-agent
```

### Step 4: Add the SSH key
You can reuse the Lecture 02 key (`~/.ssh/jenkins_agent_key` on the master).

On the master:
```bash
cat ~/.ssh/jenkins_agent_key.pub
```
On the agent:
```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "<PUBLIC-KEY>" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```
Test from the master (using the **public/Elastic IP**):
```bash
ssh -i ~/.ssh/jenkins_agent_key ec2-user@<AGENT-EIP> "hostname"
```

### Step 5: Node in Jenkins
Manage Jenkins → Nodes → New Node → `agent-usa` → Permanent Agent

| Field | Value |
|---|---|
| Remote root directory | `/home/ec2-user/jenkins-agent` |
| Labels | `linux usa` |
| Launch method | Launch agents via SSH |
| Host | `<AGENT-EIP>` (**public**, not private) |
| Credentials | `agent-ssh-key` (from Lecture 02) |
| Host Key Verification | Manually trusted key |

Save → the log should show `Agent successfully connected and online` ✅

### Step 6: Test job
New Item → `usa-test` → Freestyle → Restrict to label `usa` → Execute shell:
```bash
hostname
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/region; echo
echo "Built in USA region - $(date)" >> /home/ec2-user/jenkins-agent/hello.txt
cat /home/ec2-user/jenkins-agent/hello.txt
```
Build Now → Console Output (the region line should say `us-east-1`).

---

## Option B – Inbound Agent (WebSocket, no need to open port 22)

Here **the agent calls the master**. The master only needs **8080** open for the agent's IP.

1. **Master SG**: add 8080 → Source `<AGENT-EIP>/32`.
2. Jenkins → Manage Jenkins → **System** → Jenkins URL = `http://<MASTER-EIP>:8080/` (must be correct).
3. New Node → `agent-usa-ws` → Permanent Agent
   - Remote root: `/home/ec2-user/jenkins-agent`
   - Label: `usa-ws`
   - Launch method: **Launch agent by connecting it to the controller**
   - ✅ **Use WebSocket**
   - Save
4. Click the node → Jenkins shows a command. Run it on the agent (roughly like this):
   ```bash
   cd /home/ec2-user/jenkins-agent
   curl -sO http://<MASTER-EIP>:8080/jnlpJars/agent.jar
   java -jar agent.jar -url http://<MASTER-EIP>:8080/ \
        -secret <SECRET-FROM-JENKINS> \
        -name agent-usa-ws -webSocket \
        -workDir /home/ec2-user/jenkins-agent
   ```
   As soon as it says `Connected`, the node is online ✅

> If you close the terminal, the agent goes offline. To keep it always running, create a systemd service:
>
> ```bash
> sudo tee /etc/systemd/system/jenkins-agent.service > /dev/null <<'EOF'
> [Unit]
> Description=Jenkins Inbound Agent
> After=network.target
>
> [Service]
> User=ec2-user
> WorkingDirectory=/home/ec2-user/jenkins-agent
> ExecStart=/usr/bin/java -jar /home/ec2-user/jenkins-agent/agent.jar -url http://<MASTER-EIP>:8080/ -secret <SECRET> -name agent-usa-ws -webSocket -workDir /home/ec2-user/jenkins-agent
> Restart=always
>
> [Install]
> WantedBy=multi-user.target
> EOF
>
> sudo systemctl daemon-reload
> sudo systemctl enable --now jenkins-agent
> ```

> The old way (without WebSocket) uses port **50000**: Manage Jenkins → Security → Agents → TCP port = Fixed `50000`, and open 50000 in the master SG. WebSocket is easier, use that.

---

## Option C – VPC Peering (short)

1. Both VPCs need **different CIDRs** (all default VPCs use `172.31.0.0/16` → **clash**, so you need a custom VPC).
2. VPC → Peering connections → Create (requester: Mumbai VPC, accepter: us-east-1 VPC) → **Accept** in the other region.
3. In both VPCs' **route tables**, add the other VPC's CIDR → the peering connection.
4. Allow the other VPC's CIDR in the SG.
5. Now SSH over **private IP** works like Lecture 02.

Option A is enough for learning.

---

## ✅ Lecture 03 Checklist

- [ ] Elastic IP on the master
- [ ] Agent in another region + Elastic IP + new key pair
- [ ] Agent SG: 22 only from `<MASTER-EIP>/32`
- [ ] Node `agent-usa` online, label `usa`
- [ ] `usa-test` job ran on the agent

⬅️ [Lecture 02](02-agent-node-same-region.md) | ➡️ [Lecture 04 – First project](04-first-project-freestyle.md)
