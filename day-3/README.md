# Day 3 — KodeKloud 100 Days Challenge

This document covers Day 3 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Secure Root SSH Access

### Scenario
Following security audits, the **xFusionCorp Industries** security team has rolled out new protocols, including the restriction of direct root SSH login.

**Task:**  
Disable direct SSH root login on all app servers (`stapp01`, `stapp02`, and `stapp03`) within the Stratos Datacenter. Make sure the change is applied to the running SSH service on each server.

### Solution

1. **Log in to the app server (for example, `stapp01`):**
   ```bash
   ssh steve@stapp01
   ```

2. **Edit the SSH daemon configuration file:**
   ```bash
   sudo vim /etc/ssh/sshd_config
   ```

3. **Update `PermitRootLogin` from `yes` to `no`:**
   ```text
   PermitRootLogin no
   ```
   Save the file and exit.

4. **Restart the SSH service to apply the change:**
   ```bash
   sudo systemctl restart sshd
   ```

5. **Repeat the same process on `stapp02` and `stapp03`.**

---

## 2. 100 Days of Cloud (AWS) — Create Subnet

### Scenario
The **Nautilus DevOps** team is strategizing the migration of a portion of their infrastructure to the AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in incremental steps rather than as a single massive transition.

**Task Requirements:**
- **Subnet name:** `nautilus-subnet`
- **VPC:** Default VPC
- **Region:** `us-east-1`
- **IPv4 CIDR block:** `172.31.100.0/24`

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Search for **VPC** in the search bar and open it.
3. Select **Subnets** from the menu and click **Create subnet**.
4. Configure the subnet with:
   - **VPC ID:** Select the **default VPC**
   - **Subnet name:** `nautilus-subnet`
   - **IPv4 CIDR block:** `172.31.100.0/24`
5. Click **Create subnet**.

#### Option 2: Using the AWS CLI

1. **Get the default VPC ID:**
   ```bash
   aws ec2 describe-vpcs \
     --filters "Name=is-default,Values=true" \
     --region us-east-1 \
     --query "Vpcs[0].VpcId" \
     --output text
   ```

2. **Create the subnet:**
   ```bash
   aws ec2 create-subnet \
     --vpc-id "vpc_id_from_previous_command" \
     --cidr-block 172.31.100.0/24 \
     --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=nautilus-subnet}]' \
     --region us-east-1 \
     --query "Subnet.SubnetId" \
     --output text
   ```

3. **Verify the subnet:**
   ```bash
   aws ec2 describe-subnets \
     --subnet-ids "subnet_id_from_previous_command" \
     --region us-east-1
   ```
