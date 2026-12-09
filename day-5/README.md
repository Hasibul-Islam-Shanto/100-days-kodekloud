# Day 5 — KodeKloud 100 Days Challenge

This document covers Day 5 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — SELinux Installation and Configuration

### Scenario

Following a security audit, the **xFusionCorp Industries** security team has opted to enhance application and server security with SELinux. To initiate testing, requirements have been established for **App Server 3** in the Stratos Datacenter.

**Task Requirements:**

- Install the required SELinux packages.
- Permanently disable SELinux for the time being (it will be re-enabled after necessary configuration changes).
- Do **not** reboot the server, as a scheduled maintenance reboot is already planned for tonight.
- Disregard the current status of SELinux via the command line; the final status after the reboot should be `disabled`.

### Solution

1. **Install the required SELinux packages:**

   ```bash
   sudo yum install -y policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setools-console
   ```

2. **Permanently disable SELinux in `/etc/selinux/config`:**
   - **Option A: Edit the file manually**

     ```bash
     sudo vi /etc/selinux/config
     ```

     Change `SELINUX=enforcing` to:

     ```text
     SELINUX=disabled
     ```

   - **Option B: Update directly without opening the file**
     ```bash
     sudo sed -i -E 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
     ```

3. **Verify the configuration change:**
   ```bash
   grep -E '^SELINUX=' /etc/selinux/config
   ```

---

## 2. 100 Days of Cloud (AWS) — Create GP3 Volume

### Scenario

The **Nautilus DevOps** team is strategizing the migration of a portion of their infrastructure to the AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in incremental steps rather than as a single massive transition. To achieve this, they have segmented large tasks into smaller, more manageable units. This granular approach enables the team to execute the migration in gradual phases, ensuring smoother implementation and minimizing disruption to ongoing operations. By breaking down the migration into smaller tasks, the Nautilus DevOps team can systematically progress through each stage, allowing for better control, risk mitigation, and optimization of resources throughout the migration process.

**Task Requirements:**

- **Volume name:** `datacenter-volume`
- **Volume type:** `gp3`
- **Volume size:** `2 GiB`

### Solution

#### Option 1: Using the AWS Management Console

1. Open the **EC2 Console**.
2. In the left-side menu, click **Elastic Block Store** → **Volumes**.
3. Click **Create volume** and configure it with:
   - **Volume type:** `gp3` (General Purpose SSD)
   - **Size:** `2` GiB
   - **Tag (`Name`):** `datacenter-volume`
4. Create the volume.

#### Option 2: Using the AWS CLI

```bash
aws ec2 create-volume \
  --volume-type gp3 \
  --size 2 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=datacenter-volume}]' \
  --region us-east-1 \
  --query "VolumeId" \
  --output text
```
