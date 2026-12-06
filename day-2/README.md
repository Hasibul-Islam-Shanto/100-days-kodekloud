# Day 2 — KodeKloud 100 Days Challenge

This document covers Day 2 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Temporary User Setup with Expiry

### Scenario

As part of the temporary assignment to the **Nautilus** project, a developer requires access for a limited duration. To ensure smooth access management, a temporary user account with an expiry date is needed.

**Task:**  
Create a user named `yousuf` on App Server 3 (`stapp03`) in Stratos Datacenter. Set the expiry date to `2026-12-07`, ensuring the user is created in lowercase as per standard protocol.

> **Note:** The commands below use `yousuf` and `2027-01-28` as an example—replace them with the username and expiry date assigned in your lab (e.g., `yousuf` and `2026-12-07`).

### Solution

1. **SSH into App Server 3 (`stapp03`):**

   ```bash
   ssh banner@stapp03
   ```

2. **Create the user with an expiry date:**
   ```bash
   sudo useradd -e 2027-01-28 yousuf
   ```

#### Command Breakdown

- `-e` (`--expiredate`): Sets the account expiration date in `YYYY-MM-DD` format (here, creating user `yousuf` with expiry date `2027-01-28`).

3. **Verify the user and expiry date:**

   ```bash
   getent passwd yousuf
   sudo chage -l yousuf
   ```

   - `chage -l`: Displays the account aging information, including when the account expires.

---

## 2. 100 Days of Cloud (AWS) — Create Security Group

### Scenario

The **Nautilus DevOps** team is strategizing the migration of a portion of their infrastructure to the AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in incremental steps rather than as a single massive transition. To achieve this, they have segmented large tasks into smaller, more manageable units. This granular approach enables the team to execute the migration in gradual phases, ensuring smoother implementation and minimizing disruption to ongoing operations. By breaking down the migration into smaller tasks, the Nautilus DevOps team can systematically progress through each stage, allowing for better control, risk mitigation, and optimization of resources throughout the migration process.

**Task Requirements (under the default VPC):**

- **Security group name:** `xfusion-sg`
- **Description:** `Security group for Nautilus App Servers`
- **Inbound rule 1:** Type `HTTP`, Port range `80`, Source CIDR `0.0.0.0/0`
- **Inbound rule 2:** Type `SSH`, Port range `22`, Source CIDR `0.0.0.0/0`

### Solution

#### Option 1: Using the AWS Management Console

1. Log in to the AWS Console with the given credentials.
2. Navigate to **EC2** and select **Security Groups** from the left-side menu.
3. Click **Create security group** and configure it with:
   - **Security group name:** `xfusion-sg`
   - **Description:** `Security group for Nautilus App Servers`
   - **Inbound rules:**
     - **Type:** `HTTP` | **Port:** `80` | **Source:** `0.0.0.0/0`
     - **Type:** `SSH` | **Port:** `22` | **Source:** `0.0.0.0/0`
4. Create the security group.

#### Option 2: Using the AWS CLI

1. **Get the default VPC ID:**

   ```bash
   aws ec2 describe-vpcs \
     --filters "Name=is-default,Values=true" \
     --region us-east-1 \
     --query "Vpcs[0].VpcId" \
     --output text
   ```

2. **Create the security group in the default VPC:**

   ```bash
   aws ec2 create-security-group \
     --group-name xfusion-sg \
     --description "Security group for Nautilus App Servers" \
     --vpc-id "$vpc_id_from_above_command" \
     --region us-east-1 \
     --query "GroupId" \
     --output text
   ```

3. **Add the inbound rules for HTTP (port 80) and SSH (port 22):**
   ```bash
   aws ec2 authorize-security-group-ingress \
     --group-id "$sg_id_from_above_command" \
     --ip-permissions \
       IpProtocol=tcp,FromPort=80,ToPort=80,IpRanges='[{CidrIp=0.0.0.0/0}]' \
       IpProtocol=tcp,FromPort=22,ToPort=22,IpRanges='[{CidrIp=0.0.0.0/0}]' \
     --region us-east-1
   ```
