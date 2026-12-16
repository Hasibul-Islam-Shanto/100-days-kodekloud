# Day 12 — KodeKloud 100 Days Challenge

This document covers Day 12 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Linux Network Services

### Scenario
Monitoring reported an issue in Stratos Datacenter: one of the app servers is unreachable on Apache port `5004`. The service itself could be down, a firewall rule could be blocking traffic, or another issue could be preventing connections.

**Task Requirements:**
1. Find the faulty app server and use tools like `telnet`, `ss`, `curl`, etc., to identify and fix the issue.
2. Ensure Apache is reachable from the jump host without compromising security (do **not** stop/disable the firewall or flush its rules—allow only port `5004`).
3. Verify from the jump host that Apache answers on port `5004` on `stapp01`, `stapp02`, and `stapp03`.

### Solution

1. **Test all app servers from the jump host:**
   ```bash
   for host in stapp01 stapp02 stapp03; do
     echo "=== Testing $host:5004 ==="
     curl -I -s --connect-timeout 3 http://$host:5004 || echo "$host FAILED"
   done
   ```
   `stapp02` and `stapp03` were reachable, while `stapp01` failed.

2. **Log in to `stapp01` and check Apache (`httpd`) status and configuration:**
   ```bash
   ssh tony@stapp01
   sudo systemctl status httpd --no-pager
   sudo httpd -t
   ```

3. **Check `httpd` logs to find why it failed to start:**
   ```bash
   sudo journalctl -u httpd -n 20 --no-pager
   ```
   The logs showed that port `5004` was already occupied by another service (`sendmail`).

4. **Check which running process and PID is using port `5004`:**
   ```bash
   sudo ss -tlnp | grep :5004
   ```
   This confirmed `sendmail` was listening on port `5004`.

5. **Test raw TCP connection reachability (optional):**
   ```bash
   telnet 127.0.0.1 5004
   telnet stapp01 5004
   ```

6. **Stop/disable `sendmail` and restart `httpd`:**
   ```bash
   sudo kill <PID>
   sudo systemctl disable --now sendmail
   sudo systemctl restart httpd
   ```

7. **Check and update the firewall rules:**
   ```bash
   sudo systemctl is-active firewalld && sudo firewall-cmd --zone=public --add-port=5004/tcp --permanent && sudo firewall-cmd --reload
   ```
   `firewalld` was inactive, and `iptables` was blocking external traffic to port `5004` at Rule 5 (`REJECT all ... reject-with icmp-host-prohibited`) because only SSH (`dpt:22`) was permitted on non-loopback interfaces.

   Insert an `iptables` rule above the `REJECT` rule to allow TCP port `5004` and persist it:
   ```bash
   sudo iptables -I INPUT 5 -p tcp --dport 5004 -j ACCEPT && sudo iptables-save | sudo tee /etc/sysconfig/iptables >/dev/null
   ```

8. **Verify from the jump host:**
   ```bash
   curl http://stapp01:5004
   curl http://stapp02:5004
   curl http://stapp03:5004
   ```

---

## 2. 100 Days of Cloud (AWS) — Attach Volume to EC2 Instance

### Scenario
The **Nautilus DevOps** team is continuing their AWS migration in smaller tasks and needs to attach an existing EBS volume to an existing EC2 instance in `us-east-1`.

**Task Requirements:**
- **Instance name:** `xfusion-ec2`
- **Volume name:** `xfusion-volume`
- **Region:** `us-east-1`
- **Device name:** `/dev/sdb`

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Navigate to **EC2** → **Volumes** (in the left sidebar).
3. Select `xfusion-volume` and click **Actions** → **Attach volume**.
4. Choose the `xfusion-ec2` instance, set the device name to `/dev/sdb`, and click **Attach**.
5. Go to **EC2** → **Instances** → `xfusion-ec2` → **Storage** tab to confirm the volume is attached as `/dev/sdb`.

#### Option 2: Using the AWS CLI

1. **Get the EC2 instance ID:**
   ```bash
   INSTANCE_ID=$(aws ec2 describe-instances \
     --filters "Name=tag:Name,Values=xfusion-ec2" "Name=instance-state-name,Values=pending,running,stopping,stopped" \
     --region us-east-1 \
     --query "Reservations[0].Instances[0].InstanceId" \
     --output text)
   ```

2. **Attach the EBS volume (using your `VOLUME_ID`):**
   ```bash
   aws ec2 attach-volume \
     --volume-id "$VOLUME_ID" \
     --instance-id "$INSTANCE_ID" \
     --device /dev/sdb \
     --region us-east-1
   ```
