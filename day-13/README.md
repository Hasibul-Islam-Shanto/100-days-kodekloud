# Day 13 — KodeKloud 100 Days Challenge

This document covers Day 13 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — IPtables Installation and Configuration

### Scenario
A website is running on the **Nautilus** infrastructure in Stratos DC, and Apache's port `5003` is currently open to everyone because no firewall is installed on the app servers. The security team requires a firewall layer to restrict access.

**Task Requirements (on `stapp01`, `stapp02`, and `stapp03`):**
1. Install `iptables` and all its dependencies (including `iptables-services`) on each app server (`stapp01`, `stapp02`, and `stapp03`). `iptables-services` alone does not provide the `iptables` command, so install both packages before enabling the service.
2. Block incoming port `5003` on all app servers for everyone except the LBR (load balancer) host `stlb01` (`DROP` or `REJECT`).
3. Save the rules to `/etc/sysconfig/iptables` and enable the `iptables` service so they persist across reboots. Do **not** reboot the servers.

### Solution

1. **Get the IP address of `stlb01`:**
   ```bash
   getent hosts stlb01
   ```

2. **Log in to each app server (`stapp01`, `stapp02`, `stapp03`), install `iptables` and `iptables-services`, and start/enable the service:**
   ```bash
   sudo yum install -y iptables iptables-services
   sudo systemctl start iptables
   sudo systemctl enable iptables
   ```

3. **Allow port `5003` from `stlb01` (`<LBR_IP>`) and drop it from everyone else:**
   ```bash
   sudo iptables -I INPUT -p tcp --dport 5003 -j DROP
   sudo iptables -I INPUT -p tcp -s <LBR_IP> --dport 5003 -j ACCEPT
   ```
   > **Note:** Running `-I INPUT` inserts each rule at the top of the `INPUT` chain, so inserting `ACCEPT` second places it above `DROP`.

4. **Save the current firewall rules to `/etc/sysconfig/iptables` so they load on boot:**
   ```bash
   sudo iptables-save | sudo tee /etc/sysconfig/iptables > /dev/null
   ```

5. **Verify the rules were saved:**
   ```bash
   sudo grep 5003 /etc/sysconfig/iptables
   ```

---

## 2. 100 Days of Cloud (AWS) — Create AMI from EC2 Instance

### Scenario
The **Nautilus DevOps** team is strategizing the migration of a portion of their infrastructure to the AWS cloud in incremental steps. For this task, they need to create an Amazon Machine Image (AMI) from an existing EC2 instance.

**Task Requirements:**
- **Source instance name:** `datacenter-ec2`
- **AMI name:** `datacenter-ec2-ami`
- **Status:** Wait until the AMI is in the `available` state

### Solution

#### Option 1: Using the AWS Management Console
1. Open the **EC2 Dashboard**.
2. Click **Instances** and select `datacenter-ec2`.
3. Go to **Actions** → **Image and templates** → **Create image**.
4. Enter `datacenter-ec2-ami` as the **Image name**.
5. Click **Create image**.
6. Wait for the AMI status to become **Available**.

#### Option 2: Using the AWS CLI

1. **Retrieve the EC2 instance ID:**
   ```bash
   INSTANCE_ID=$(aws ec2 describe-instances \
     --filters "Name=tag:Name,Values=datacenter-ec2" "Name=instance-state-name,Values=pending,running,stopping,stopped" \
     --region us-east-1 \
     --query "Reservations[0].Instances[0].InstanceId" \
     --output text)
   ```

2. **Create the AMI:**
   ```bash
   AMI_ID=$(aws ec2 create-image \
     --instance-id "$INSTANCE_ID" \
     --name "datacenter-ec2-ami" \
     --description "AMI created from datacenter-ec2" \
     --region us-east-1 \
     --query "ImageId" \
     --output text)
   ```

3. **Wait for the AMI to become `available` and verify:**
   ```bash
   aws ec2 wait image-available \
     --image-ids "$AMI_ID" \
     --region us-east-1

   aws ec2 describe-images \
     --image-ids "$AMI_ID" \
     --region us-east-1 \
     --query "Images[0].{ImageId:ImageId,Name:Name,State:State,Description:Description}"
   ```
