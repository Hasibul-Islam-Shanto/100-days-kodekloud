# Day 1 — KodeKloud 100 Days Challenge

This document covers Day 1 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Create a User with a Non-Interactive Shell

### Scenario

To accommodate the backup agent tool's specifications, the system admin team at **xFusionCorp Industries** requires the creation of a user with a non-interactive shell.

**Task:**  
Create a user named `james` with a non-interactive shell on App Server 1 (hostname: `stapp01`).

### Solution

1. **Log in to App Server 1 (`stapp01`):**

   ```bash
   ssh tony@stapp01
   ```

   Enter the password when prompted.

2. **Create the user `james` with a non-interactive shell:**
   ```bash
   sudo useradd -r -s /usr/sbin/nologin james
   ```

#### Command Breakdown

- `-s /usr/sbin/nologin`: Sets the user's login shell to `nologin`, which immediately closes any interactive SSH or `su` login attempt with a `"This account is currently not available"` message.
- `-r`: Creates a system user (no home directory by default, and usually no password needed unless explicitly set).

---

## 2. 100 Days of Cloud (AWS) — Create an EC2 Key Pair

### Scenario

The **Nautilus DevOps** team is strategizing the migration of a portion of their infrastructure to the AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in incremental steps rather than as a single massive transition. To achieve this, they have segmented large tasks into smaller, more manageable units. This granular approach enables the team to execute the migration in gradual phases, ensuring smoother implementation and minimizing disruption to ongoing operations. By breaking down the migration into smaller tasks, the Nautilus DevOps team can systematically progress through each stage, allowing for better control, risk mitigation, and optimization of resources throughout the migration process.

**Task Requirements:**

- **Key pair name:** `xfusion-kp`
- **Key pair type:** `rsa`

### Solution

#### Option 1: Using the AWS Management Console

1. Log in to the AWS Console with the given credentials.
2. Navigate to **EC2** and select **Key Pairs** from the sidebar.
3. Click **Create key pair** and configure it with:
   - **Name:** `xfusion-kp`
   - **Key pair type:** `RSA`
4. Create and download the key pair.

#### Option 2: Using the AWS CLI

```bash
aws ec2 create-key-pair \
  --key-name xfusion-kp \
  --key-type rsa \
  --region us-east-1 \
  --query 'KeyMaterial' \
  --output text > xfusion-kp.pem
```
