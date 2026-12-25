# Day 21 — KodeKloud 100 Days Challenge

This document covers Day 21 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Set Up Git Repository on Storage Server

### Scenario
The **Nautilus** development team has requested a new Git repository on the Storage Server (`ststor01`) in Stratos DC for a new application development project.

**Task Requirements:**
1. Use `yum` to install the `git` package on the Storage Server (`ststor01`).
2. Create a bare repository named `/opt/cluster.git` (any owner is fine: `root` via `sudo` or `natasha`).

### Solution

1. **Log in to the Storage Server (`ststor01`):**
   ```bash
   ssh natasha@ststor01
   ```

2. **Install `git`:**
   ```bash
   sudo yum install -y git
   ```

3. **Create the bare repository:**
   ```bash
   sudo git init --bare /opt/cluster.git
   ```

---

## 2. 100 Days of Cloud (AWS) — Setting Up an EC2 Instance with an Elastic IP for Application Hosting

### Scenario
The **Nautilus DevOps** team needs to set up a new EC2 instance to host an application that requires a stable, consistent public IP address. To achieve this, an Elastic IP address will be allocated and associated with the instance.

**Task Requirements:**
- **Instance name:** `nautilus-ec2`
- **AMI:** Any Linux AMI (such as Ubuntu or Amazon Linux)
- **Instance type:** `t3.micro`
- **Elastic IP name (`Name` tag):** `nautilus-eip`
- **Action:** Associate the Elastic IP address with `nautilus-ec2`

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Navigate to **EC2** and launch a new instance named `nautilus-ec2` using a Linux AMI and instance type `t3.micro`.
3. Wait for the instance to reach the **Running** state.
4. Go to **Elastic IPs**, allocate a new Elastic IP address, and add a `Name` tag with value `nautilus-eip`.
5. Select `nautilus-eip`, click **Actions** → **Associate Elastic IP address**, and attach it to `nautilus-ec2`.

#### Option 2: Using the AWS CLI

1. **Fetch the latest Amazon Linux AMI ID** (you can also use Ubuntu or any other Linux distribution):
   ```bash
   AMI_ID=$(aws ssm get-parameters \
     --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --region us-east-1 \
     --query 'Parameters[0].Value' \
     --output text)
   echo "$AMI_ID"
   ```

2. **Launch the EC2 instance and wait until it is running:**
   ```bash
   INSTANCE_ID=$(aws ec2 run-instances \
     --image-id "$AMI_ID" \
     --instance-type t3.micro \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=nautilus-ec2}]' \
     --region us-east-1 \
     --query "Instances[0].InstanceId" \
     --output text)
   echo "$INSTANCE_ID"

   aws ec2 wait instance-running \
     --instance-ids "$INSTANCE_ID" \
     --region us-east-1
   ```

3. **Allocate and tag the Elastic IP:**
   ```bash
   ALLOC_ID=$(aws ec2 allocate-address \
     --domain vpc \
     --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=nautilus-eip}]' \
     --region us-east-1 \
     --query "AllocationId" \
     --output text)
   echo "$ALLOC_ID"
   ```

4. **Associate the Elastic IP with the instance:**
   ```bash
   aws ec2 associate-address \
     --instance-id "$INSTANCE_ID" \
     --allocation-id "$ALLOC_ID" \
     --region us-east-1
   ```

5. **Verify the association:**
   ```bash
   aws ec2 describe-addresses \
     --allocation-ids "$ALLOC_ID" \
     --region us-east-1 \
     --query "Addresses[0].{PublicIp:PublicIp,AllocationId:AllocationId,InstanceId:InstanceId,Tags:Tags}"
   ```
