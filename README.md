# Jenkins Setup on AWS – Lecture Notes

Step-by-step notes for setting up a Jenkins master + agents on an AWS free account.
Each lecture is a separate file. Read them in order.

## 🗺️ Architecture

```
GitHub --(webhook, port 8080)--> [ Jenkins Master ]  (ap-south-1, m7i-flex.large)
                                    |          |
              SSH, private IP (L02) |          | SSH, Elastic IP (L03)
                                    v          v
                         [ agent-1 ]            [ agent-usa ]
                         ap-south-1             us-east-1
              /home/ec2-user/jenkins-agent     /home/ec2-user/jenkins-agent
```

## 📚 Lectures

| # | File | What you learn |
|---|---|---|
| 01 | [01-jenkins-master-aws-setup.md](01-jenkins-master-aws-setup.md) | Create EC2 (m7i-flex.large), ports/SG, install Java 21 + Jenkins LTS, first login |
| 02 | [02-agent-node-same-region.md](02-agent-node-same-region.md) | Agent node in the same region, SSH key, create a node, run a task in `/home/ec2-user/jenkins-agent` |
| 03 | [03-agent-node-different-region.md](03-agent-node-different-region.md) | Agent in a different region – SSH via public IP, WebSocket inbound agent, VPC peering |
| 04 | [04-first-project-freestyle.md](04-first-project-freestyle.md) | Project types, Freestyle job, parameters, triggers, artifacts |
| 05 | [05-git-without-plugin.md](05-git-without-plugin.md) | Git without the plugin (clone/pull with shell, deploy key, token) |
| 06 | [06-git-with-plugin-webhook.md](06-git-with-plugin-webhook.md) | Git plugin + GitHub webhook (auto build on push) |
| 07 | [07-pipeline-jenkinsfile.md](07-pipeline-jenkinsfile.md) | Pipeline job, Jenkinsfile, multi-node stages |
| 08 | [08-troubleshooting-and-cost.md](08-troubleshooting-and-cost.md) | Common errors, backup, security, AWS cost control |
| 09 | [09-jenkins-sudo-access.md](09-jenkins-sudo-access.md) | Give the `jenkins` user sudo access safely (visudo, sudoers.d, NOPASSWD) |
| 10 | [10-task-worker-node-private-repo.md](10-task-worker-node-private-repo.md) | **Task:** register worker `jenkins-node-1`, run a job on it that clones a **private** repo with the Git plugin |

## ⚡ Quick Install (Amazon Linux 2023, LTS)

```bash
sudo dnf update -y
sudo curl -o /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo
sudo dnf install -y fontconfig java-21-amazon-corretto git
sudo dnf install -y jenkins
sudo systemctl daemon-reload
sudo systemctl enable --now jenkins
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
Browser: `http://<PUBLIC-IP>:8080`

## 🔌 Ports cheat sheet

| Port | Where it's open | Used for |
|---|---|---|
| 22 | Master SG (My IP) | Your SSH login |
| 8080 | Master SG (My IP; Anywhere for webhooks) | Jenkins UI + GitHub webhook + WebSocket agent |
| 22 | Agent SG (master SG / master EIP) | Master → Agent SSH |
| 50000 | Master SG (only for old-style JNLP agents) | Inbound TCP agent |

Reference: https://www.jenkins.io/doc/book/installing/linux/#red-hat-centos
