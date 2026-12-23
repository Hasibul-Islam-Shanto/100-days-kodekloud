# Day 19 — KodeKloud 100 Days Challenge

This document covers Day 19 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Install and Configure Web Application

### Scenario
**xFusionCorp Industries** is planning to host two static websites on their infrastructure in Stratos Datacenter. Although the sites are still in development, the server needs to be prepared on **App Server 2** (`stapp02`).

**Task Requirements:**
1. Install the `httpd` package and dependencies on App Server 2 (`stapp02`).
2. Configure Apache to serve on port `5000`.
3. Set up the two website backups (`/home/thor/news` and `/home/thor/apps` from `jump_host`) on Apache so they are served at `http://localhost:5000/news/` and `http://localhost:5000/apps/`.
4. Verify both URLs on App Server 2 using `curl`.

### Solution

1. **Copy the website folders from `jump_host` to App Server 2 (`stapp02`):**
   ```bash
   scp -r /home/thor/news /home/thor/apps steve@stapp02:/tmp/
   ```

2. **Log in to App Server 2 and install `httpd`:**
   ```bash
   ssh steve@stapp02
   sudo yum install -y httpd
   ```

3. **Move the website directories into Apache's document root and set permissions:**
   ```bash
   sudo mv /tmp/news /tmp/apps /var/www/html/
   sudo chown -R apache:apache /var/www/html/news /var/www/html/apps
   sudo chmod -R 755 /var/www/html/news /var/www/html/apps
   ```

4. **Update the listening port from `80` to `5000` in `/etc/httpd/conf/httpd.conf` and test the config:**

   - **Option A: Edit manually**
     ```bash
     sudo vi /etc/httpd/conf/httpd.conf
     ```
     Update `Listen 80` to `Listen 5000`.

   - **Option B: Update directly with `sed`**
     ```bash
     sudo sed -i 's/^Listen .*/Listen 5000/' /etc/httpd/conf/httpd.conf
     ```

   Validate the Apache configuration:
   ```bash
   sudo apachectl configtest
   ```

5. **Enable and start `httpd`:**
   ```bash
   sudo systemctl enable --now httpd
   ```

6. **Verify both websites with `curl`:**
   ```bash
   curl http://localhost:5000/news/
   curl http://localhost:5000/apps/
   ```

---

## 2. 100 Days of Cloud (AWS) — Attach IAM Policy to IAM User

### Scenario
The **Nautilus DevOps** team is breaking down their AWS migration into smaller tasks for better control, risk mitigation, and resource optimization. An IAM user and an IAM policy already exist and need to be linked together.

**Task Requirements:**
- **IAM user:** `iamuser_mariyam`
- **IAM policy:** `iampolicy_mariyam`
- **Action:** Attach `iampolicy_mariyam` to `iamuser_mariyam`

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Open the **IAM** service and go to **Users**.
3. Search for `iamuser_mariyam` and click on the user.
4. Click **Add permissions** → **Attach policies directly**.
5. Search for `iampolicy_mariyam`, select it, and attach it.
6. Verify the policy appears under the user's **Permissions**.

#### Option 2: Using the AWS CLI

1. **Retrieve the policy ARN:**
   ```bash
   POLICY_ARN=$(aws iam list-policies \
     --query "Policies[?PolicyName=='iampolicy_mariyam'].Arn" \
     --output text)
   echo "$POLICY_ARN"
   ```

2. **Attach the policy to the IAM user:**
   ```bash
   aws iam attach-user-policy \
     --user-name iamuser_mariyam \
     --policy-arn "$POLICY_ARN"
   ```

3. **Verify the attachment:**
   ```bash
   aws iam list-attached-user-policies --user-name iamuser_mariyam
   ```
