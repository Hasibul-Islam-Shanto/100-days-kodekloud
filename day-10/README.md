# Day 10 — KodeKloud 100 Days Challenge

This document covers Day 10 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Linux Bash Scripts

### Scenario
The production support team of **xFusionCorp Industries** is developing bash scripts to automate day-to-day tasks. A static website is running on **App Server 2** (`stapp02`) in Stratos Datacenter, and they need a bash script named `/scripts/news_archive.sh` to archive and back up the website content files.

**Task Requirements:**
1. Create a zip archive named `xfusioncorp_news.zip` of `/var/www/html/news`.
2. Save the archive in `/archives/` on App Server 2 (temporary storage).
3. Copy the created archive to the Nautilus Storage Server (`ststor01`, user `natasha`) in `/archives/`.
4. Set up password-less SSH from the App Server 2 user (`steve`) to `natasha@ststor01` so the script runs without prompting for a password.
5. Do **not** use `sudo` inside the script.

> **Note:** The `zip` package must be installed manually outside the script before running it. The `/scripts` and `/archives` directories already exist, and any path layout inside the zip is fine as long as it contains the website files.

### Solution

1. **Log in to App Server 2 (`stapp02`):**
   ```bash
   ssh steve@stapp02
   ```

2. **Install `zip` and check directory permissions:**
   ```bash
   sudo yum install -y zip
   ls -ld /scripts /archives /var/www/html/news
   ```
   If `/scripts` or `/archives` is owned by `root` without write access for `steve`, update ownership so `steve` can create files there without `sudo`:
   ```bash
   sudo chown -R steve:steve /scripts /archives
   ```

3. **Set up password-less SSH from `steve` to `natasha@ststor01`:**
   ```bash
   ls -l ~/.ssh/id_rsa.pub 2>/dev/null || ssh-keygen -t rsa -b 4096 -N "" -f ~/.ssh/id_rsa
   ssh-copy-id natasha@ststor01
   ```
   Verify password-less SSH works:
   ```bash
   ssh -o BatchMode=yes natasha@ststor01 "hostname && ls -ld /archives"
   ```

4. **Create `/scripts/news_archive.sh`:**
   ```bash
   #!/bin/bash

   zip -r /archives/xfusioncorp_news.zip /var/www/html/news
   scp /archives/xfusioncorp_news.zip natasha@ststor01:/archives/
   ```

5. **Make the script executable and run it:**
   ```bash
   chmod +x /scripts/news_archive.sh
   /scripts/news_archive.sh
   ```

6. **Verify the archive on both servers:**
   ```bash
   ls -lh /archives/xfusioncorp_news.zip
   unzip -l /archives/xfusioncorp_news.zip
   ssh natasha@ststor01 "ls -lh /archives/xfusioncorp_news.zip"
   ```

---

## 2. 100 Days of Cloud (AWS) — Attach Elastic IP to EC2 Instance

### Scenario
The **Nautilus DevOps** team has been breaking down their AWS migration into smaller tasks for better control, risk mitigation, and resource optimization. They now need to attach an existing Elastic IP to an EC2 instance.

**Task Requirements:**
- **Instance name:** `devops-ec2`
- **Elastic IP name:** `devops-ec2-eip`
- **Region:** `us-east-1`
- **Action:** Attach `devops-ec2-eip` to `devops-ec2`

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Navigate to **EC2** and verify the `devops-ec2` instance is present.
3. In the left-side menu, go to **Elastic IPs** and locate `devops-ec2-eip`.
4. Select `devops-ec2-eip`, click **Actions** → **Associate Elastic IP address**, and select the `devops-ec2` instance.
5. Click **Associate** to attach it.

#### Option 2: Using the AWS CLI

1. **Get the EC2 instance ID:**
   ```bash
   aws ec2 describe-instances \
     --filters "Name=tag:Name,Values=devops-ec2" "Name=instance-state-name,Values=pending,running,stopping,stopped" \
     --region us-east-1 \
     --query "Reservations[0].Instances[0].InstanceId" \
     --output text
   ```

2. **Get the Elastic IP allocation ID:**
   ```bash
   aws ec2 describe-addresses \
     --filters "Name=tag:Name,Values=devops-ec2-eip" \
     --region us-east-1 \
     --query "Addresses[0].AllocationId" \
     --output text
   ```

3. **Associate the Elastic IP with the EC2 instance:**
   ```bash
   aws ec2 associate-address \
     --instance-id "$use_instance_id" \
     --allocation-id "$use_alloc_id" \
     --region us-east-1
   ```

4. **Verify the association:**
   ```bash
   aws ec2 describe-addresses \
     --allocation-ids "$ALLOC_ID" \
     --region us-east-1 \
     --query "Addresses[0].{PublicIp:PublicIp,AllocationId:AllocationId,InstanceId:InstanceId,AssociationId:AssociationId}"
   ```
