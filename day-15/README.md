# Day 15 — KodeKloud 100 Days Challenge

This document covers Day 15 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Setup SSL for Nginx

### Scenario
The system admins team of **xFusionCorp Industries** needs to prepare **App Server 2** (`stapp02`) in Stratos Datacenter for a new application deployment by configuring Nginx with SSL.

**Task Requirements:**
1. Install and configure Nginx on App Server 2 (`stapp02`).
2. Move the self-signed SSL certificate (`/tmp/nautilus.crt`) and key (`/tmp/nautilus.key`) to an appropriate location and configure them in Nginx.
3. Create an `index.html` file with the content `Welcome!` under Nginx's document root.
4. Test accessing App Server 2 from the jump host using `curl -Ik https://stapp02/`.

### Solution

1. **Log in to App Server 2 (`stapp02`):**
   ```bash
   ssh steve@stapp02
   ```

2. **Install Nginx:**
   ```bash
   sudo yum install -y nginx
   ```
   > **Note:** If you run into a missing package issue, install `epel-release` first:
   > ```bash
   > sudo yum install -y epel-release
   > ```
   > `epel-release` enables the EPEL (Extra Packages for Enterprise Linux) repository on RHEL-based systems (CentOS, AlmaLinux, Rocky Linux).

3. **Move the SSL certificate and key to standard TLS locations and set permissions:**
   ```bash
   sudo mv /tmp/nautilus.crt /etc/pki/tls/certs/nautilus.crt
   sudo mv /tmp/nautilus.key /etc/pki/tls/private/nautilus.key
   sudo chmod 644 /etc/pki/tls/certs/nautilus.crt
   sudo chmod 600 /etc/pki/tls/private/nautilus.key
   ```

4. **Configure SSL in Nginx and test the configuration:**
   ```bash
   sudo tee /etc/nginx/conf.d/ssl.conf > /dev/null <<'EOF'
   server {
       listen 443 ssl;
       server_name stapp02;

       ssl_certificate /etc/pki/tls/certs/nautilus.crt;
       ssl_certificate_key /etc/pki/tls/private/nautilus.key;

       root /usr/share/nginx/html;
       index index.html;

       location / {
           try_files $uri $uri/ =404;
       }
   }
   EOF

   sudo nginx -t
   ```

5. **Create `index.html` under Nginx's document root:**
   ```bash
   echo "Welcome!" | sudo tee /usr/share/nginx/html/index.html > /dev/null
   ```

6. **Enable and start Nginx:**
   ```bash
   sudo systemctl enable --now nginx
   ```

7. **Test HTTPS from the jump host:**
   ```bash
   curl -Ik https://stapp02/
   ```

---

## 2. 100 Days of Cloud (AWS) — Create Volume Snapshot

### Scenario
The **Nautilus DevOps** team has EBS volumes across different regions and plans to set up regular automated backups. For now, they need to create a snapshot of an existing volume.

**Task Requirements:**
- **Source volume:** `nautilus-vol` (`us-east-1`)
- **Snapshot name:** `nautilus-vol-ss` (tag `Key=Name`, `Value=nautilus-vol-ss`)
- **Description:** `nautilus Snapshot`
- **Status:** Wait until the snapshot status is `completed` before submitting.

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Navigate to **EC2** → **Elastic Block Store** → **Volumes**.
3. Select `nautilus-vol`.
4. Click **Actions** → **Create snapshot**.
5. Set the **Name** tag to `nautilus-vol-ss` and **Description** to `nautilus Snapshot`.
6. Click **Create snapshot**.
7. Wait for the snapshot status to become **Completed** and verify it.

#### Option 2: Using the AWS CLI

1. **Retrieve the volume ID:**
   ```bash
   VOLUME_ID=$(aws ec2 describe-volumes \
     --filters "Name=tag:Name,Values=nautilus-vol" \
     --region us-east-1 \
     --query "Volumes[0].VolumeId" \
     --output text)
   echo "$VOLUME_ID"
   ```

2. **Create and tag the snapshot:**
   ```bash
   SNAPSHOT_ID=$(aws ec2 create-snapshot \
     --volume-id "$VOLUME_ID" \
     --description "nautilus Snapshot" \
     --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=nautilus-vol-ss}]' \
     --region us-east-1 \
     --query "SnapshotId" \
     --output text)
   echo "$SNAPSHOT_ID"
   ```

3. **Wait for the snapshot to complete and verify:**
   ```bash
   aws ec2 wait snapshot-completed \
     --snapshot-ids "$SNAPSHOT_ID" \
     --region us-east-1

   aws ec2 describe-snapshots \
     --snapshot-ids "$SNAPSHOT_ID" \
     --region us-east-1 \
     --query "Snapshots[0].{SnapshotId:SnapshotId,VolumeId:VolumeId,State:State,Description:Description,Tags:Tags}"
   ```
