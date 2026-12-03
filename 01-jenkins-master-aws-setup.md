# Lecture 01 – Jenkins Master (Controller) Setup on AWS

> Goal: Create an EC2 server on an AWS free account and install Jenkins (LTS version) on it.

---

## 1. Basic terms

| Term | Meaning |
|---|---|
| **Master / Controller** | The main Jenkins server. It runs the web UI and controls all jobs. |
| **Agent / Node** | Another server where the real work (builds, scripts) runs. We create one in Lecture 02. |
| **LTS** | Long Term Support. A stable version picked every 12 weeks. **We use this one.** |
| **Weekly** | A new version every week. Newer features, but less stable. Not needed for learning. |
| **Security Group (SG)** | The EC2 firewall. It decides which ports are open and for whom. |

---

## 2. Create the EC2 instance (Jenkins Master)

AWS Console → **EC2** → **Launch instance**

| Setting | Value |
|---|---|
| **Name** | `jenkins-master` |
| **AMI (OS image)** | **Amazon Linux 2023** (64-bit **x86**) |
| **Instance type** | **m7i-flex.large** (2 vCPU, 8 GB RAM) – shows as "Free tier eligible" on the new free plan |
| **Key pair** | *Create new key pair* → name `jenkins-key` → type RSA → format **.pem** → download and keep it safe |
| **Network** | Default VPC, default subnet, **Auto-assign public IP: Enable** |
| **Security group** | *Create security group* → name `jenkins-master-sg` (rules below) |
| **Storage** | **20 GB gp3** (free tier covers up to 30 GB) |

> ⚠️ **m7i-flex is x86**, so pick the x86 AMI, not ARM.
>
> 💰 On the new AWS free plan, usage is taken from your **credits**. When you finish working, **Stop** the instance (do not Terminate, or you lose all data).

### Security Group inbound rules (ports)

| Type | Port | Source | Why |
|---|---|---|---|
| SSH | 22 | **My IP** | Only you can log in from your laptop |
| Custom TCP | 8080 | **My IP** | Jenkins web page (open it in the browser) |

> 📝 More ports will be needed later:
> - GitHub webhook needs 8080 open to `0.0.0.0/0` (Anywhere) → Lecture 06
> - Old-style inbound (JNLP) agent needs 50000 → Lecture 03 (Option B)
>
> "My IP" changes when your home internet IP changes. If Jenkins suddenly stops opening, select **My IP** again in the SG.

Click **Launch instance**. In 1–2 minutes the instance will be **Running**.

---

## 3. Log in to the server (SSH)

Select the instance → copy the **Public IPv4 address**.

### Windows (PowerShell)
First fix the `.pem` file permissions (otherwise you get an "UNPROTECTED PRIVATE KEY" error):

```powershell
icacls.exe "C:\path\jenkins-key.pem" /reset
icacls.exe "C:\path\jenkins-key.pem" /grant:r "$($env:USERNAME):(R)"
icacls.exe "C:\path\jenkins-key.pem" /inheritance:r
```

Log in:
```powershell
ssh -i "C:\path\jenkins-key.pem" ec2-user@<MASTER-PUBLIC-IP>
```

### Linux / Mac
```bash
chmod 400 jenkins-key.pem
ssh -i jenkins-key.pem ec2-user@<MASTER-PUBLIC-IP>
```

> Easy way: AWS Console → instance → **Connect** → **EC2 Instance Connect** → Connect (opens a terminal in the browser).

---

## 4. Install Jenkins (LTS)

> ⚠️ **Important fix:** The official Jenkins doc (RHEL/CentOS section) says `java-21-openjdk`.
> **That package does not exist on Amazon Linux 2023.** Here Java is called **`java-21-amazon-corretto`**.
> Also, AL2023 uses `dnf` instead of `yum` (`yum` still works, it is just a shortcut to dnf).

```bash
# 1. Update the system
sudo dnf update -y

# 2. Add the Jenkins LTS (stable) repo
sudo curl -o /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo

# 3. Install Java 21 + fontconfig (Jenkins needs them)
sudo dnf install -y fontconfig java-21-amazon-corretto

# 4. Install Git too (needed later for git jobs)
sudo dnf install -y git

# 5. Install Jenkins
sudo dnf install -y jenkins

# 6. Tell systemd about the new service
sudo systemctl daemon-reload
```

Check everything installed correctly:
```bash
java -version      # should show openjdk version "21..."
jenkins --version  # Jenkins version number
```

> 🔁 **Want the Weekly release instead** (only to test new features)? Use this URL in step 2:
> `https://pkg.jenkins.io/rpm/jenkins.repo` — everything else stays the same.

> ❗ If you get a GPG key error: run `sudo dnf clean all` and then `sudo dnf install -y jenkins` again. If it still fails, run the key import command shown on https://pkg.jenkins.io/rpm-stable/.

---

## 5. Start Jenkins

```bash
sudo systemctl enable jenkins   # start automatically when the server reboots
sudo systemctl start jenkins    # start it now
sudo systemctl status jenkins   # check status
```

You should see:
```
Loaded: loaded (/usr/lib/systemd/system/jenkins.service; enabled; ...)
Active: active (running) since ...
```

Press `q` to exit the status screen.

---

## 6. Open Jenkins in the browser (first-time setup)

1. Open: `http://<MASTER-PUBLIC-IP>:8080`
   (note: it is **http**, not https)
2. The **Unlock Jenkins** page appears. Get the password:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
   Copy, paste → Continue.
3. Choose **Install suggested plugins**. (This includes Git, Pipeline, SSH Build Agents, Credentials, etc.)
4. **Create First Admin User** – fill in username, password, email. Remember these!
5. **Instance Configuration** – keep Jenkins URL as `http://<MASTER-PUBLIC-IP>:8080/` → Save and Finish.
6. **Start using Jenkins** ✅

---

## 7. Useful tips

- **The public IP changes** when you Stop → Start the instance. Then you must open Jenkins with the new IP and update
  `Manage Jenkins → System → Jenkins URL`.
  Fix: use an **Elastic IP** (EC2 → Elastic IPs → Allocate → Associate with jenkins-master). The IP then stays fixed.
  (An Elastic IP also has a small charge taken from credits.)
- All Jenkins data lives in: `/var/lib/jenkins`
- See the Jenkins log: `sudo journalctl -u jenkins -f`
- Restart Jenkins: `sudo systemctl restart jenkins` or open `http://<IP>:8080/restart` in the browser

---

## ✅ Lecture 01 Checklist

- [ ] EC2 `jenkins-master` (m7i-flex.large, Amazon Linux 2023) is running
- [ ] Ports 22 and 8080 are open in the SG (My IP)
- [ ] Java 21 + Jenkins LTS installed
- [ ] `systemctl status jenkins` → active (running)
- [ ] Logged in from the browser, suggested plugins installed

➡️ Next: [Lecture 02 – Agent node in the same region](02-agent-node-same-region.md)
