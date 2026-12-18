# Day 14 — KodeKloud 100 Days Challenge

This document covers Day 14 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Linux Process Troubleshooting

### Scenario
The production support team of **xFusionCorp Industries** deployed monitoring tools across the app servers in Stratos DC, and one of the monitoring systems reported that Apache (`httpd`) is unavailable on one of the app hosts.

**Task Requirements:**
1. Identify the faulty app host and fix the issue.
2. Ensure the Apache service is up and running on all app hosts.
3. Ensure Apache is running on port `3001` on all app servers.

### Solution

1. **Log in to the faulty app server (`stapp01`):**
   ```bash
   ssh tony@stapp01
   ```

2. **Check the `httpd` service status and configured listening port:**
   ```bash
   sudo systemctl status httpd
   sudo grep -i "^Listen" /etc/httpd/conf/httpd.conf
   ```

3. **Check whether port `3001` is already occupied by another service:**
   ```bash
   sudo ss -tlnp | grep 3001
   ```
   `sendmail` was found listening on port `3001`.

4. **Kill the conflicting process, then stop and disable `sendmail`:**
   ```bash
   sudo kill -9 <PID>
   sudo systemctl stop sendmail
   sudo systemctl disable sendmail
   ```

5. **Start and enable `httpd`, then verify its status and port:**
   ```bash
   sudo systemctl start httpd
   sudo systemctl enable httpd
   sudo systemctl status httpd
   sudo ss -tlnp | grep 3001
   ```

---

## 2. 100 Days of Cloud (AWS) — Terminate EC2 Instance

### Scenario
During the migration process, several resources were created under the AWS account. Some have become obsolete as alternative solutions were implemented, and an unused EC2 instance now needs to be deleted.

**Task Requirements:**
- **Instance name:** `datacenter-ec2`
- **Region:** `us-east-1`
- **Action:** Delete the EC2 instance and ensure it reaches the `terminated` state before submitting.

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Navigate to **EC2** → **Instances** (in `us-east-1`).
3. Select the running `datacenter-ec2` instance.
4. Click **Instance state** → **Terminate (delete) instance**.
5. Confirm the termination.
6. Wait and verify that the instance state changes to **Terminated**.

#### Option 2: Using the AWS CLI

1. **Get the EC2 instance ID:**
   ```bash
   INSTANCE_ID=$(aws ec2 describe-instances \
     --filters "Name=tag:Name,Values=datacenter-ec2" "Name=instance-state-name,Values=pending,running,stopping,stopped" \
     --region us-east-1 \
     --query "Reservations[0].Instances[0].InstanceId" \
     --output text)
   ```

2. **(If termination protection is enabled) Disable termination protection:**
   ```bash
   aws ec2 modify-instance-attribute \
     --instance-id "$INSTANCE_ID" \
     --no-disable-api-termination \
     --region us-east-1
   ```

3. **Terminate the instance:**
   ```bash
   aws ec2 terminate-instances \
     --instance-ids "$INSTANCE_ID" \
     --region us-east-1
   ```

4. **Wait for the instance to reach `terminated` state and verify:**
   ```bash
   aws ec2 wait instance-terminated \
     --instance-ids "$INSTANCE_ID" \
     --region us-east-1

   aws ec2 describe-instances \
     --instance-ids "$INSTANCE_ID" \
     --region us-east-1 \
     --query "Reservations[0].Instances[0].{InstanceId:InstanceId,State:State.Name,StateCode:State.Code}"
   ```