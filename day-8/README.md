# Day 8 — KodeKloud 100 Days Challenge

This document covers Day 8 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Install Ansible

### Scenario
During the weekly meeting, the **Nautilus DevOps** team discussed automation and configuration management solutions and decided to go with **Ansible** for its simple setup and minimal prerequisites. They want to use the **Jump host** as an Ansible controller to test tasks on the rest of the servers.

**Task:**  
Install Ansible version `4.10.0` on the Jump host using `pip3` only. Make sure the `ansible` binary is available globally so that all users on the system can run Ansible commands.

### Solution

1. **Check the hostname, Python 3, and `pip3` versions:**
   ```bash
   hostname
   python3 --version
   pip3 --version
   ```

2. **Install Ansible `4.10.0` globally with `pip3`:**
   ```bash
   sudo pip3 install ansible==4.10.0
   ```

3. **Verify the installation:**
   ```bash
   pip show ansible
   ```

---

## 2. 100 Days of Cloud (AWS) — Enable Stop Protection for EC2 Instance

### Scenario
As part of the migration, several components were added to the AWS account. The team created an EC2 instance and now needs to protect it from being accidentally stopped.

**Task Requirements:**
- **Instance name:** `datacenter-ec2`
- **Region:** `us-east-1`
- **Action:** Enable stop protection for this instance

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Navigate to **EC2** (in the `us-east-1` region).
3. Select the running `datacenter-ec2` instance.
4. Go to **Actions** → **Instance settings** → **Change stop protection**.
5. Select **Enable** and click **Save**.
