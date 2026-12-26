# Day 22 — KodeKloud 100 Days Challenge

This document covers Day 22 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Clone Git Repository on Storage Server

### Scenario
The DevOps team previously established a bare Git repository on the Storage Server (`ststor01`) in Stratos DC. The **Nautilus** application development team now needs a non-bare clone of this repository.

**Task Requirements:**
1. Source repository: `/opt/official.git`
2. Clone it into `/usr/src/kodekloudrepos` so that the cloned (non-bare) repository is at `/usr/src/kodekloudrepos/official`.
3. Perform this task as the `natasha` user (do **not** clone with `sudo` or as `root`), ensuring the cloned repository is owned by `natasha` without modifying the source repository or existing directories.

### Solution

1. **Log in to the Storage Server (`ststor01`) as `natasha`:**
   ```bash
   ssh natasha@ststor01
   ```

2. **Clone the repository into `/usr/src/kodekloudrepos/official`:**
   ```bash
   git clone /opt/official.git /usr/src/kodekloudrepos/official
   ```

3. **Verify ownership of the cloned repository:**
   ```bash
   ls -ld /usr/src/kodekloudrepos/official
   ```
   *(Since it was cloned as `natasha`, it should already be owned by `natasha`.)*

---

## 2. 100 Days of Cloud (AWS) — Configuring Secure SSH Access to an EC2 Instance

### Scenario
The **Nautilus DevOps** team needs a new EC2 instance that can be accessed securely via password-less SSH from their landing host (`aws-client`).

**Task Requirements:**
- **Instance name:** `datacenter-ec2`
- **Instance type:** `t3.micro`
- **SSH key:** Create `/root/.ssh/id_rsa` on `aws-client` (if it doesn't already exist)
- **Access:** Add the public key to the `root` user's `authorized_keys` on the EC2 instance so `aws-client` can SSH as `root` without a password.

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

1. **Generate the SSH key pair on `aws-client` and copy the public key:**
   ```bash
   ssh-keygen -t rsa -b 2048 -f /root/.ssh/id_rsa -N ""
   cat /root/.ssh/id_rsa.pub
   ```

2. **Launch `datacenter-ec2` in the AWS EC2 Console:**
   - Log in with the provided credentials and go to **EC2** → **Launch instance**.
   - Set **Name** to `datacenter-ec2` and **Instance type** to `t3.micro`.
   - Under **Advanced details** → **User data**, paste the following script (with your public key):
     ```bash
     #!/bin/bash
     mkdir -p /root/.ssh
     chmod 700 /root/.ssh
     echo "<PASTE_PUBLIC_KEY_HERE>" > /root/.ssh/authorized_keys
     chmod 600 /root/.ssh/authorized_keys
     sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
     systemctl restart sshd || systemctl restart ssh
     ```
   - Launch the instance and wait for it to enter the **Running** state.

3. **Test password-less SSH access from `aws-client`:**
   ```bash
   ssh -i /root/.ssh/id_rsa root@<PUBLIC_IP>
   ```
