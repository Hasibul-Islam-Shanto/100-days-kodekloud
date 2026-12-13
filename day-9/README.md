# Day 9 — KodeKloud 100 Days Challenge

This document covers Day 9 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — MariaDB Troubleshooting

### Scenario
There is a critical issue with the **Nautilus** application in Stratos DC. The production support team identified that the application is unable to connect to the database because the `mariadb` service is down on the database server (`stdb01`).

**Task:**  
Investigate the `mariadb` service failure and fix the issue so the database is up and running.

### Solution

1. **Check the status of the `mariadb` service:**
   ```bash
   systemctl status mariadb
   ```
   Output showed the service was `inactive (dead)`:
   ```text
   ○ mariadb.service - MariaDB 10.5 database server
      Loaded: loaded (/usr/lib/systemd/system/mariadb.service; disabled; preset: ...)
      Active: inactive (dead)
        Docs: man:mariadbd(8)
              https://mariadb.com/kb/en/library/systemd/
   ```

2. **Try starting/restarting the service and check logs for errors:**
   Starting the service failed with:
   ```text
   Job for mariadb.service failed because the control process exited with error code.
   See "systemctl status mariadb.service" and "journalctl -xeu mariadb.service" for details.
   ```
   Debug with `journalctl`:
   ```bash
   journalctl -xeu mariadb.service
   ```
   ```text
   Dec 13 04:55:20 stdb01 systemd[1]: mariadb.service: Failed with result 'exit-code'.
   Dec 13 04:55:20 stdb01 systemd[1]: Failed to start MariaDB 10.5 database server.
   ```

3. **Inspect the data and runtime directories:**
   ```bash
   ls -la /var/lib/
   ls -la /run/
   ```
   - `/var/lib/mysql` was missing; instead, `/var/lib/mysqld` existed.
   - `/var/lib/mariadb` and `/run/mariadb` existed, and directory ownership was already correct.

4. **Rename `/var/lib/mysqld` back to `/var/lib/mysql`:**
   ```bash
   sudo mv /var/lib/mysqld /var/lib/mysql
   ```

5. **Start and enable the `mariadb` service:**
   ```bash
   sudo systemctl start mariadb && sudo systemctl enable mariadb
   ```

---

## 2. 100 Days of Cloud (AWS) — Enable Termination Protection for EC2 Instance

### Scenario
As part of the migration, the **Nautilus DevOps** team created an EC2 instance in the AWS account but forgot to enable termination protection, which is required for this instance.

**Task Requirements:**
- **Instance name:** `xfusion-ec2`
- **Region:** `us-east-1`
- **Action:** Enable termination protection for this instance

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Navigate to **EC2** (in the `us-east-1` region).
3. Select the running `xfusion-ec2` instance.
4. Go to **Actions** → **Instance settings** → **Change termination protection**.
5. Select **Enable** and click **Save**.

#### Option 2: Using the AWS CLI

1. **Get the instance ID:**
   ```bash
   aws ec2 describe-instances \
     --filters "Name=tag:Name,Values=xfusion-ec2" "Name=instance-state-name,Values=pending,running,stopping,stopped" \
     --region us-east-1 \
     --query "Reservations[0].Instances[0].InstanceId" \
     --output text
   ```

2. **Enable termination protection:**
   ```bash
   aws ec2 modify-instance-attribute \
     --instance-id "$use_previous_instance_id" \
     --disable-api-termination "{\"Value\":true}" \
     --region us-east-1
   ```

3. **Verify termination protection is enabled:**
   ```bash
   aws ec2 describe-instance-attribute \
     --instance-id "$use_previous_instance_id" \
     --attribute disableApiTermination \
     --region us-east-1
   ```
