# Day 17 — KodeKloud 100 Days Challenge

This document covers Day 17 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Install and Configure PostgreSQL

### Scenario
The **Nautilus** application development team is preparing to deploy a newly developed application in Stratos DC that uses **PostgreSQL**. PostgreSQL is already installed on the Nautilus database server, and the database user and database need to be configured.

**Task Requirements:**
1. Create a database user `kodekloud_rin` and set its password to `8FmzjvFU6S`.
2. Create a database `kodekloud_db3` and grant full permissions on it to `kodekloud_rin`.

### Solution

1. **Check that the PostgreSQL service is running:**
   ```bash
   sudo systemctl status postgresql
   ```

2. **Open the PostgreSQL prompt as the `postgres` user:**
   ```bash
   sudo -u postgres psql
   ```

3. **Create the user, create the database, and grant privileges:**
   ```sql
   CREATE USER kodekloud_rin WITH PASSWORD '8FmzjvFU6S';
   CREATE DATABASE kodekloud_db3;
   GRANT ALL PRIVILEGES ON DATABASE kodekloud_db3 TO kodekloud_rin;
   ```

4. **Verify the database list and connect to `kodekloud_db3` inside `psql`:**
   ```sql
   \l
   \c kodekloud_db3
   ```

5. **Test logging in as `kodekloud_rin`:**
   ```bash
   psql -U kodekloud_rin -d kodekloud_db3 -h 127.0.0.1
   ```

---

## 2. 100 Days of Cloud (AWS) — Create IAM Group

### Scenario
The **Nautilus DevOps** team is breaking down their AWS migration into smaller tasks for better control, risk mitigation, and resource optimization. For this task, they need a new IAM group created.

**Task Requirements:**
- **IAM group name:** `iamgroup_mariyam`

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Open the **IAM** service.
3. Go to **User groups** (Groups) and click **Create group**.
4. Enter `iamgroup_mariyam` as the group name (no policies need to be attached for now).
5. Click **Create group**.

#### Option 2: Using the AWS CLI

1. **Create the IAM group:**
   ```bash
   aws iam create-group --group-name iamgroup_mariyam
   ```

2. **Verify the group was created:**
   ```bash
   aws iam list-groups --query "Groups[?GroupName=='iamgroup_mariyam']"
   ```
