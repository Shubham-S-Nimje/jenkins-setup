# Lecture 08 – Common Problems, Backup and Cost Control

---

## 1. Common errors & fixes

| Problem | Cause | Fix |
|---|---|---|
| `IP:8080` doesn't open in the browser | 8080 closed in SG / My IP changed / Jenkins stopped | Check SG, run `sudo systemctl status jenkins` |
| `No match for argument: java-21-openjdk` | Amazon Linux doesn't use this name | Install `java-21-amazon-corretto` |
| Jenkins won't start | Java missing / port busy | Check `sudo journalctl -u jenkins -n 50` |
| Node offline: `Connection refused` / timeout | Agent SG blocks 22 from the master | Same region: source = master SG. Different region: master EIP/32 |
| Node offline: `Authentication failed` | Public key not in the agent's `authorized_keys` / wrong username | Redo Lecture 02 step 4, username `ec2-user` |
| Node offline: Java error | Java missing or too old on the agent | `sudo dnf install -y java-21-amazon-corretto-headless` |
| `git: command not found` | git not on the node | `sudo dnf install -y git` |
| Everything broke after Stop/Start | Public IP changed | Use Elastic IP, update Jenkins URL + node host |
| Disk full | Old builds/workspaces | Turn on "Discard old builds", check `df -h` |
| Jenkins is slow | Not enough RAM | m7i-flex.large (8 GB) is fine; set master executors to 0 |

Useful commands:
```bash
sudo systemctl status jenkins
sudo journalctl -u jenkins -f          # live log
df -h                                  # disk
free -h                                # RAM
sudo ss -tulpn | grep 8080             # what is listening on 8080
```

---

## 2. Backup (simple)
All Jenkins data is in `/var/lib/jenkins`.
```bash
sudo systemctl stop jenkins
sudo tar -czf ~/jenkins-backup-$(date +%F).tar.gz -C /var/lib jenkins
sudo systemctl start jenkins
```
Or take an EBS **Snapshot** in AWS (EC2 → Volumes → Create snapshot).

---

## 3. Update Jenkins (LTS)
```bash
sudo dnf update -y jenkins
sudo systemctl restart jenkins
```
Plugins: Manage Jenkins → Plugins → Updates.

---

## 4. Security basics
- Use a strong admin password; give extra users only the permissions they need (Manage Jenkins → Security)
- Never open port 22 to `0.0.0.0/0`
- Keep tokens/keys only in **Credentials**, never in scripts
- Don't run builds on the master (executors = 0)

---

## 5. 💰 Cost control (free account)
- Done for the day → **Stop** all instances (check both regions!)
- Elastic IPs and public IPv4 have a small hourly charge → **Release** the EIP when the project is over
- Billing → **Budgets** → create a $5 budget alert
- Project completely finished → **Terminate** instances, delete EBS volumes/snapshots, release EIPs

⬅️ [Lecture 07](07-pipeline-jenkinsfile.md) | ➡️ [Lecture 09 – sudo access](09-jenkins-sudo-access.md)
