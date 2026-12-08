# Day 4 — KodeKloud 100 Days Challenge

This document covers Day 4 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Script Execution Permissions

### Scenario
In a bid to automate backup processes, the **xFusionCorp Industries** sysadmin team has developed a new bash script named `xfusioncorp.sh`. While the script has been distributed to all necessary servers, it lacks executable permissions on **App Server 2** within the Stratos Datacenter.

**Task:**  
Grant executable permissions to the `/tmp/xfusioncorp.sh` script on App Server 2, and ensure that all users have the capability to execute it directly (for example, `/tmp/xfusioncorp.sh`).

### Solution

1. **Log in to App Server 2** and check the current permissions:
   ```bash
   ls -l /tmp/xfusioncorp.sh
   ```

2. **Grant read and execute permissions to all users:**
   ```bash
   sudo chmod a+rx /tmp/xfusioncorp.sh
   ```

3. **Verify the permissions and run the script:**
   ```bash
   ls -l /tmp/xfusioncorp.sh
   /tmp/xfusioncorp.sh
   ```

> **Why both `r` and `x`?** A shell script requires both read (`r`) and execute (`x`) permissions for non-root users to run it directly, because the interpreter must read the file after the kernel invokes its shebang.

---

## 2. 100 Days of Cloud (AWS) — Enable Versioning for S3 Bucket

### Scenario
Data protection and recovery are fundamental aspects of data management. It is essential to have systems in place to ensure that data can be recovered in case of accidental deletion or corruption. The DevOps team has received a requirement to implement such measures for one of the S3 buckets they are managing.

**Task Requirements:**
- **S3 bucket name:** `xfusion-s3-261529548-630396`
- **Action:** Enable versioning for this bucket

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Open **S3** and select the bucket (`xfusion-s3-261529548-630396`).
3. Navigate to the **Properties** tab.
4. Under **Bucket Versioning**, click **Edit** and enable versioning.

#### Option 2: Using the AWS CLI

1. **Enable versioning on the S3 bucket:**
   ```bash
   aws s3api put-bucket-versioning \
     --bucket xfusion-s3-261529548-630396 \
     --versioning-configuration Status=Enabled \
     --region us-east-1
   ```

2. **Verify the versioning status:**
   ```bash
   aws s3api get-bucket-versioning \
     --bucket xfusion-s3-261529548-630396 \
     --region us-east-1
   ```
