# Day 27 — KodeKloud 100 Days Challenge

This document covers Day 27 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Git Revert Some Changes

### Scenario
The **Nautilus** application development team reported an issue with the latest commit pushed to `/usr/src/kodekloudrepos/beta` on the Storage Server (`ststor01`) in Stratos DC and needs it reverted.

**Task Requirements:**
1. In `/usr/src/kodekloudrepos/beta`, revert the latest commit (`HEAD`, with message `add data.txt file`) so the repository content returns to the state of the previous commit (`initial commit`).
2. Use `revert beta` (all lowercase) as the commit message for the new revert commit.

> **Note:** Perform this task on the Storage Server (`ststor01`) as user `natasha`. Since the repository is owned by `root`, run Git commands with `sudo` (e.g., `sudo git log`).

### Solution

1. **Log in to the Storage Server (`ststor01`):**
   ```bash
   ssh natasha@ststor01
   ```

2. **Navigate to the repository and confirm the latest commit:**
   ```bash
   cd /usr/src/kodekloudrepos/beta
   sudo git log --oneline
   ```

3. **Revert `HEAD` without auto-committing, then commit with the exact message `revert beta`:**
   ```bash
   sudo git revert --no-commit HEAD
   sudo git commit -m "revert beta"
   ```

---

## 2. 100 Days of Cloud (AWS) — Configuring a Public VPC with an EC2 Instance for Internet Access

### Scenario
The **Nautilus DevOps** team needs a new public VPC to host public-facing services accessible over the internet, along with an EC2 instance inside that VPC with SSH access enabled.

**Task Requirements:**
- **VPC name:** `xfusion-pub-vpc`
- **Subnet name:** `xfusion-pub-subnet` (enable auto-assign public IP for resources in this subnet)
- **EC2 instance:** `xfusion-pub-ec2` (`t2.micro`) launched inside `xfusion-pub-vpc`
- **Access:** SSH port `22` open and accessible over the internet

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Using the AWS Management Console

1. **Create the Public VPC (`xfusion-pub-vpc`):**
   - Open **VPC** in **US East (N. Virginia) `us-east-1`** and go to **Your VPCs** → **Create VPC**.
   - **Resources to create:** `VPC only`
   - **Name tag:** `xfusion-pub-vpc`
   - **IPv4 CIDR block:** `10.0.0.0/16`
   - Click **Create VPC**.

2. **Create `xfusion-pub-subnet` and Enable Auto-Assign Public IP:**
   - Go to **Subnets** → **Create subnet**.
   - **VPC ID:** Select `xfusion-pub-vpc`
   - **Subnet name:** `xfusion-pub-subnet`
   - **Availability Zone:** `us-east-1a`
   - **IPv4 subnet CIDR block:** `10.0.1.0/24`
   - Click **Create subnet**.
   - Select `xfusion-pub-subnet`, click **Actions** → **Edit subnet settings**, check **Enable auto-assign public IPv4 address**, and click **Save**.

3. **Attach an Internet Gateway and Configure Routing:**
   - Go to **Internet gateways** → **Create internet gateway**, name it `xfusion-pub-igw`, and click **Create internet gateway**.
   - Click **Actions** → **Attach to VPC**, select `xfusion-pub-vpc`, and click **Attach internet gateway**.
   - Go to **Route tables** → **Create route table**, name it `xfusion-pub-rtb`, select `xfusion-pub-vpc`, and click **Create route table**.
   - Under the **Routes** tab, click **Edit routes** → **Add route**, set **Destination** to `0.0.0.0/0` and **Target** to **Internet Gateway** → `xfusion-pub-igw`, and click **Save changes**.
   - Under the **Subnet associations** tab, click **Edit subnet associations**, select `xfusion-pub-subnet`, and click **Save associations**.

4. **Launch `xfusion-pub-ec2` (`t2.micro`) with SSH Open:**
   - Open **EC2** → **Instances** → **Launch instances**.
   - **Name:** `xfusion-pub-ec2`
   - **AMI:** Amazon Linux 2023 (or Ubuntu)
   - **Instance type:** `t2.micro`
   - **Network settings** → **Edit:**
     - **VPC:** `xfusion-pub-vpc`
     - **Subnet:** `xfusion-pub-subnet`
     - **Auto-assign public IP:** `Enable`
     - **Firewall (security groups):** Create a security group named `xfusion-pub-sg` and confirm the inbound rule allows **Type:** `SSH`, **Port:** `22`, **Source type:** `Anywhere` (`0.0.0.0/0`).
   - Click **Launch instance**.
