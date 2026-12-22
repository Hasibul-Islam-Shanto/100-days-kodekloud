# Day 18 — KodeKloud 100 Days Challenge

This document covers Day 18 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Install and Configure DB Server

### Scenario
A database server needs to be set up on the **Nautilus DB Server** (`stdb01`) in Stratos Datacenter.

**Task Requirements:**
1. Install and configure MariaDB server.
2. Create a database named `kodekloud_db4`.
3. Create a user called `kodekloud_aim` and set its password to `dCV3szSGNA`.
4. Grant full permissions to `kodekloud_aim` on `kodekloud_db4`.

### Solution

1. **Log in to the database server (`stdb01`):**
   ```bash
   ssh peter@stdb01
   ```

2. **Install, enable, and start MariaDB, then check its status:**
   ```bash
   sudo yum install -y mariadb-server
   sudo systemctl enable --now mariadb
   sudo systemctl status mariadb
   ```

3. **Open the MariaDB prompt:**
   ```bash
   sudo mysql
   ```

4. **Create the database, user, and grant privileges:**
   ```sql
   CREATE DATABASE kodekloud_db4;
   CREATE USER 'kodekloud_aim'@'%' IDENTIFIED BY 'dCV3szSGNA';
   GRANT ALL PRIVILEGES ON kodekloud_db4.* TO 'kodekloud_aim'@'%';
   FLUSH PRIVILEGES;
   EXIT;
   ```

5. **Verify the user and database access:**
   ```bash
   mysql -u kodekloud_aim -p'dCV3szSGNA' -e "SHOW DATABASES;"
   ```

---

## 2. 100 Days of Cloud (AWS) — Create Read-Only IAM Policy for EC2 Console Access

### Scenario
When establishing infrastructure on AWS, **Identity and Access Management (IAM)** is one of the most critical services to configure. The **Nautilus DevOps** team needs a custom IAM policy that grants read-only access to the EC2 console.

**Task Requirements:**
- **Policy name:** `iampolicy_yousuf`
- **Region:** `us-east-1`
- **Permissions:** Allow read-only access to the EC2 console (view all instances, AMIs, and snapshots)

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Go to **IAM** → **Policies** → **Create policy**.
3. Switch to the **JSON** editor and paste the following policy:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "ec2:Describe*",
         "Resource": "*"
       }
     ]
   }
   ```
4. Click **Next**.
5. Enter `iampolicy_yousuf` as the policy name and click **Create policy**.

#### Option 2: Using the AWS CLI

1. **Create a local file named `policy_yousuf.json`:**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "ec2:Describe*",
         "Resource": "*"
       }
     ]
   }
   ```

2. **Create the IAM policy:**
   ```bash
   aws iam create-policy \
     --policy-name iampolicy_yousuf \
     --policy-document file://policy_yousuf.json
   ```

3. **Verify the policy was created:**
   ```bash
   aws iam list-policies \
     --scope Local \
     --query "Policies[?PolicyName=='iampolicy_yousuf'].{PolicyName:PolicyName,Arn:Arn}"
   ```
