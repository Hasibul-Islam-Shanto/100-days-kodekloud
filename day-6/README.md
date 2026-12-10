# Day 6 — KodeKloud 100 Days Challenge

This document covers Day 6 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Create a Cron Job

### Scenario
The **Nautilus** system admins team has prepared scripts to automate several day-to-day tasks. They want them to be deployed on all app servers in Stratos DC on a set schedule. Before that, they need to test similar functionality with a sample cron job.

**Task Requirements (on all Nautilus app servers):**
1. Install the `cronie` package and start the `crond` service.
2. Add the cron job `*/5 * * * * echo hello > /tmp/cron_text` for the `root` user.

### Solution

1. **Log in to the first app server (`stapp01`):**
   ```bash
   ssh tony@stapp01
   ```

2. **Install the `cronie` package:**
   ```bash
   sudo yum install -y cronie
   ```

3. **Enable and start the `crond` service, then check its status:**
   ```bash
   sudo systemctl enable --now crond
   sudo systemctl status crond
   ```

4. **Add the cron entry to `root`'s crontab:**
   ```bash
   echo '*/5 * * * * echo hello > /tmp/cron_text' | sudo crontab -
   ```
   > **Note:** If `root` already has (or later has) other cron jobs you want to keep, append instead of overwriting:
   > ```bash
   > (sudo crontab -l 2>/dev/null; echo '*/5 * * * * echo hello > /tmp/cron_text') | sudo crontab -
   > ```

5. **Verify the cron job:**
   ```bash
   sudo crontab -l
   ```

6. **Repeat the same steps on the remaining app servers.**

---

## 2. 100 Days of Cloud (AWS) — Launch EC2 Instance

### Scenario
The **Nautilus DevOps** team is strategizing the migration of a portion of their infrastructure to the AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in incremental steps rather than as a single massive transition. To achieve this, they have segmented large tasks into smaller, more manageable units.

**Task Requirements:**
- **Instance name:** `nautilus-ec2`
- **AMI:** Amazon Linux
- **Instance type:** `t3.micro`
- **Key pair:** New RSA key pair named `nautilus-kp`
- **Security group:** Default (available by default)

### Solution

#### Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Navigate to **EC2** and click **Launch instance**.
3. Configure the instance with the following settings:
   - **Name:** `nautilus-ec2`
   - **AMI:** Amazon Linux
   - **Instance type:** `t3.micro`
   - **Key pair:** Create a new RSA key pair named `nautilus-kp`
   - **Security group:** Select the `default` security group
4. Launch the instance and wait until its status is **Running** and all status checks pass.
