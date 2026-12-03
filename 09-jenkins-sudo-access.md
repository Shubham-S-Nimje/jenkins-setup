# Lecture 09 – Giving Jenkins sudo Access

> Goal: Let Jenkins jobs run commands with `sudo` (install packages, restart services, etc.) safely.

---

## 1. First, which user runs the job?

| Where the job runs | Linux user running it | sudo already works? |
|---|---|---|
| **Master** (Built-In Node) | `jenkins` | ❌ No – you must set it up (this lecture) |
| **Agent** via SSH (Lecture 02/03) | `ec2-user` (the username in the SSH credential) | ✅ Yes – on Amazon Linux, `ec2-user` already has passwordless sudo |

Check it yourself with a job:
```bash
whoami
sudo -n true && echo "sudo OK" || echo "NO sudo"
```

> So for jobs on **agents**, you usually don't need to do anything. This lecture is mainly for jobs on the **master**.

---

## 2. Important: the sudoers file

- Main file: `/etc/sudoers`
- Extra rule files: `/etc/sudoers.d/` (**put your rules here**, cleaner and safer)
- **Always edit with `visudo`**, never with `nano /etc/sudoers` directly.
  `visudo` checks the syntax before saving. A typo made with nano can break sudo for **everyone**, and then you can't fix it without sudo.

---

## 3. Method 1 – Full passwordless sudo (easy, for learning)

On the **master**:
```bash
sudo visudo -f /etc/sudoers.d/jenkins
```
Add this line, then save and exit:
```
jenkins ALL=(ALL) NOPASSWD: ALL
```
Fix permissions and check the syntax:
```bash
sudo chmod 440 /etc/sudoers.d/jenkins
sudo visudo -c          # should say "parsed OK"
```

Now the `jenkins` user can run **any** command with sudo, without a password.

> ⚠️ This is powerful: anyone who can create a job can now control the whole server as root. OK for a learning lab, **not for production**.

---

## 4. Method 2 – Only specific commands (recommended)

Allow only the commands the jobs really need:
```bash
sudo visudo -f /etc/sudoers.d/jenkins
```
```
jenkins ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx, /usr/bin/dnf install -y *
```
```bash
sudo chmod 440 /etc/sudoers.d/jenkins
sudo visudo -c
```

- Always use the **full path** (find it with `which systemctl`).
- Any other sudo command will be refused.

---

## 5. Why not `usermod -aG sudo jenkins`?

You will see this tip online. It has two problems here:

1. On **Amazon Linux / RHEL** the admin group is called **`wheel`**, not `sudo`. (`sudo` group is for Ubuntu/Debian.)
   ```bash
   sudo usermod -aG wheel jenkins     # Amazon Linux
   sudo usermod -aG sudo jenkins      # Ubuntu
   groups jenkins                     # verify
   ```
2. The group gives sudo **with a password**. The `jenkins` user has no password, and a job can't type one, so `sudo` in a job will just fail.
   You would still need the `NOPASSWD` rule from Method 1 or 2.

> If you do change groups, run `sudo systemctl restart jenkins` so the service picks up the new group. sudoers file changes work right away with no restart.

---

## 6. Task: test sudo from a job

New Item → `sudo-test` → Freestyle
- Restrict to label: `built-in` (runs on the master) – first set the Built-In Node executors back to `1` if you set them to 0 in Lecture 02.
- Execute shell:
  ```bash
  whoami                       # jenkins
  sudo -n whoami               # root  -> sudo works
  sudo -n dnf install -y tree
  tree -L 1 /var/lib/jenkins
  ```
- Save → Build Now → Console Output.

> 💡 Always use `sudo -n` (non-interactive) in jobs. If sudo is not allowed, it fails at once with an error,
> instead of hanging forever waiting for a password.

Run the same job on an agent (label `agent1`): `whoami` shows `ec2-user` and sudo works without any setup.

---

## 7. Undo

```bash
sudo rm /etc/sudoers.d/jenkins
sudo gpasswd -d jenkins wheel      # only if you added the group
```

---

## ✅ Lecture 09 Checklist
- [ ] Know which user runs jobs on master vs agent
- [ ] `/etc/sudoers.d/jenkins` created with `visudo`, `visudo -c` passes
- [ ] `sudo-test` job prints `root` from `sudo -n whoami`

⬅️ [Lecture 08](08-troubleshooting-and-cost.md) | ➡️ [Lecture 10 – Task: worker node + private repo](10-task-worker-node-private-repo.md)
