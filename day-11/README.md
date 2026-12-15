# Day 11 — KodeKloud 100 Days Challenge

This document covers Day 11 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Install and Configure Tomcat Server

### Scenario
The **Nautilus** application development team recently finished the beta version of one of their Java-based applications and decided to deploy it using the **Tomcat** application server on **App Server 1** (`stapp01`) in Stratos DC.

**Task Requirements:**
1. Install Tomcat server on App Server 1 (`stapp01`).
2. Configure Tomcat to run on port `8083`.
3. Deploy `/tmp/ROOT.war` (located on the Jump host) to the Tomcat server and ensure the webpage works directly on the base URL (`curl http://stapp01:8083`).

### Solution

1. **Copy `ROOT.war` from the Jump host to App Server 1 (`stapp01`):**
   ```bash
   scp /tmp/ROOT.war tony@stapp01:/tmp/
   ```

2. **Log in to App Server 1 and install Tomcat:**
   ```bash
   ssh tony@stapp01
   sudo yum install -y tomcat
   ```

3. **Change the Tomcat port from `8080` to `8083` in `/etc/tomcat/server.xml`** (or edit the file manually):
   ```bash
   sudo sed -i 's/Connector port="8080"/Connector port="8083"/' /etc/tomcat/server.xml
   ```

4. **Deploy `ROOT.war` in Tomcat's `webapps` directory:**
   ```bash
   sudo rm -rf /var/lib/tomcat/webapps/ROOT /var/lib/tomcat/webapps/ROOT.war
   sudo mv /tmp/ROOT.war /var/lib/tomcat/webapps/ROOT.war
   sudo chown tomcat:tomcat /var/lib/tomcat/webapps/ROOT.war
   ```

5. **Enable and restart Tomcat (and open port `8083/tcp` if `firewalld` is active):**
   ```bash
   sudo systemctl enable --now tomcat
   sudo systemctl restart tomcat
   sudo systemctl is-active firewalld && sudo firewall-cmd --zone=public --add-port=8083/tcp --permanent && sudo firewall-cmd --reload
   ```

6. **Verify the deployment:**
   ```bash
   curl -i http://stapp01:8083
   ```

---

## 2. 100 Days of Cloud (AWS) — Attach Elastic Network Interface to EC2 Instance

### Scenario
The **Nautilus DevOps** team has been breaking down their AWS migration into smaller tasks for better control, risk mitigation, and resource optimization. An EC2 instance and an Elastic Network Interface (ENI) already exist in `us-east-1`, and they need to be attached.

**Task Requirements:**
- **Instance name:** `datacenter-ec2`
- **ENI name:** `datacenter-eni`
- **Region:** `us-east-1`
- **Action:** Attach `datacenter-eni` to `datacenter-ec2`, verify the status is `attached`, and ensure instance initialization is completed before submitting.

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Open the **EC2 Dashboard**.
3. In the left-side menu, go to **Network & Security** → **Network Interfaces**.
4. Select `datacenter-eni`.
5. Click **Actions** → **Attach** (Attach Network Interface).
6. Select `datacenter-ec2` and click **Attach**.

#### Option 2: Using the AWS CLI

1. **Get the EC2 instance ID:**
   ```bash
   aws ec2 describe-instances \
     --filters "Name=tag:Name,Values=datacenter-ec2" "Name=instance-state-name,Values=pending,running,stopping,stopped" \
     --region us-east-1 \
     --query "Reservations[0].Instances[0].InstanceId" \
     --output text
   ```

2. **Get the Elastic Network Interface (ENI) ID:**
   ```bash
   aws ec2 describe-network-interfaces \
     --filters "Name=tag:Name,Values=datacenter-eni" \
     --region us-east-1 \
     --query "NetworkInterfaces[0].NetworkInterfaceId" \
     --output text
   ```

3. **Attach the ENI to the EC2 instance:**
   ```bash
   aws ec2 attach-network-interface \
     --network-interface-id "$ENI_ID" \
     --instance-id "$INSTANCE_ID" \
     --device-index 1 \
     --region us-east-1
   ```

4. **Verify attachment status and instance initialization:**
   ```bash
   aws ec2 describe-network-interfaces \
     --network-interface-ids "$ENI_ID" \
     --region us-east-1 \
     --query "NetworkInterfaces[0].Attachment.{AttachmentId:AttachmentId,InstanceId:InstanceId,DeviceIndex:DeviceIndex,Status:Status}"

   aws ec2 describe-instance-status \
     --instance-ids "$INSTANCE_ID" \
     --include-all-instances \
     --region us-east-1 \
     --query "InstanceStatuses[0].{InstanceState:InstanceState.Name,SystemStatus:SystemStatus.Status,InstanceStatus:InstanceStatus.Status}"
   ```
