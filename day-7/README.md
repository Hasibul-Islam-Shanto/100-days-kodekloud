# Day 7 — KodeKloud 100 Days Challenge

This document covers Day 7 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Linux SSH Authentication

### Scenario
The system admins team of **xFusionCorp Industries** has set up scripts on the jump host that run at regular intervals and perform operations on all app servers in Stratos Datacenter. To make these scripts work properly, the `thor` user on the jump host needs password-less SSH access to all app servers through their respective sudo users (e.g., `tony` for App Server 1).

**Task:**  
Set up password-less SSH authentication from user `thor` on the jump host to all app servers through their respective sudo users.

### Solution

1. **Confirm the active user session on the jump host:**
   ```bash
   whoami && hostname
   ```

2. **Generate an SSH key pair for `thor` on the jump host (if one does not already exist):**
   ```bash
   ls -l ~/.ssh/id_rsa.pub 2>/dev/null || ssh-keygen -t rsa -b 4096 -N "" -f ~/.ssh/id_rsa
   ```

3. **Copy `thor`'s public key to each app server's sudo user** (enter the password for `tony`, `steve`, and `banner` when prompted for the first time):
   ```bash
   # App Server 1
   ssh-copy-id tony@stapp01

   # App Server 2
   ssh-copy-id steve@stapp02

   # App Server 3
   ssh-copy-id banner@stapp03
   ```

4. **Test password-less SSH access:**
   ```bash
   ssh tony@stapp01
   ssh steve@stapp02
   ssh banner@stapp03
   ```

---

## 2. 100 Days of Cloud (AWS) — Change EC2 Instance Type

### Scenario
During the migration process, the **Nautilus DevOps** team created several EC2 instances in different regions. While reviewing resource utilization, they discovered that one of the EC2 instances was underutilized and decided to change its instance type.

> **Note:** Make sure the instance status check is completed (not still in the `Initializing` state) before making any changes.

**Task Requirements:**
1. Change the instance type from `t2.micro` to `t2.nano` for the `xfusion-ec2` instance.
2. Ensure the `xfusion-ec2` instance is in the `running` state after the change.

### Solution

#### Using the AWS Management Console
1. **Stop the instance:**
   - Log in to the AWS Console with the provided credentials and navigate to **EC2**.
   - Select the `xfusion-ec2` instance and stop it.

2. **Change the instance type:**
   - With `xfusion-ec2` selected, go to **Actions** → **Instance settings** → **Change instance type**.
   - Change the instance type to `t2.nano` and save.

3. **Start the instance:**
   - Select the `xfusion-ec2` instance and start it, then wait until it is in the `running` state.
