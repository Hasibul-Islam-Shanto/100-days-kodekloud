# Day 24 — KodeKloud 100 Days Challenge

This document covers Day 24 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Git Create Branches

### Scenario
**Nautilus** developers are actively working on the project repository `/usr/src/kodekloudrepos/apps` on the Storage Server (`ststor01`) in Stratos DC. To implement new features in a separate branch, they need a new branch created from `master` without making any code changes.

**Task Requirements:**
1. On the Storage Server (`ststor01`), create a new branch named `xfusioncorp_apps` from the `master` branch in `/usr/src/kodekloudrepos/apps`.
2. Do **not** make any changes to the code.

### Solution

1. **Log in to the Storage Server (`ststor01`):**
   ```bash
   ssh natasha@ststor01
   ```

2. **Navigate to the repository directory:**
   ```bash
   cd /usr/src/kodekloudrepos/apps
   ```

3. **Add the repository to Git's `safe.directory` configuration (if needed):**
   ```bash
   git config --global --add safe.directory /usr/src/kodekloudrepos/apps
   ```

4. **Switch to the `master` branch:**
   ```bash
   git checkout master
   ```

5. **Create and switch to the `xfusioncorp_apps` branch from `master`:**
   ```bash
   git checkout -b xfusioncorp_apps
   ```

---

## 2. 100 Days of Cloud (AWS) — Setting Up an Application Load Balancer for an EC2 Instance

### Scenario
The **Nautilus DevOps** team is setting up an Application Load Balancer (ALB) in front of an EC2 instance (`nautilus-ec2`) running an Nginx server in `us-east-1`.

**Task Requirements:**
1. Create a security group named `nautilus-sg` that opens port `80` to the public (`0.0.0.0/0`).
2. Create a target group named `nautilus-tg` (protocol `HTTP`, port `80`) and register the `nautilus-ec2` instance on port `80`.
3. Set up an internet-facing Application Load Balancer named `nautilus-alb` and attach the `nautilus-sg` security group to it.
4. Configure the ALB to route traffic on port `80` to `nautilus-tg`.
5. Update the default security group attached to `nautilus-ec2` so the instance accepts traffic on port `80` from the ALB (`nautilus-sg`).

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Using the AWS Management Console

1. **Create the `nautilus-sg` security group:**
   - Open **EC2** in **US East (N. Virginia) `us-east-1`**, go to **Network & Security** → **Security Groups**, and click **Create security group**.
   - **Security group name:** `nautilus-sg`
   - **Description:** `Security group for nautilus ALB`
   - **VPC:** Default VPC
   - **Inbound rules:** Add a rule with **Type:** `HTTP`, **Port range:** `80`, **Source:** `Anywhere-IPv4` (`0.0.0.0/0`).
   - Click **Create security group**.
   - **Verification:** `nautilus-sg` appears in the Security Groups table with an inbound rule allowing TCP port `80` from `0.0.0.0/0`.

2. **Create the target group (`nautilus-tg`) and register `nautilus-ec2`:**
   - In the left sidebar under **Load Balancing**, click **Target Groups** → **Create target group**.
   - **Target type:** `Instances`
   - **Target group name:** `nautilus-tg`
   - **Protocol / Port:** `HTTP` / `80`
   - **VPC:** Default VPC
   - Click **Next**. Select the checkbox next to `nautilus-ec2`, confirm **Ports for the selected instances** is `80`, click **Include as pending below**, and click **Create target group**.
   - **Verification:** `nautilus-tg` appears in the Target Groups list showing `nautilus-ec2` under the **Targets** tab.

3. **Create the Application Load Balancer (`nautilus-alb`):**
   - In the left sidebar under **Load Balancing**, click **Load Balancers** → **Create load balancer**, then click **Create** under **Application Load Balancer**.
   - **Load balancer name:** `nautilus-alb`
   - **Scheme:** `Internet-facing`
   - **Network mapping:** Select the default VPC and check at least two Availability Zones (subnets).
   - **Security groups:** Remove the default security group and select `nautilus-sg`.
   - **Listeners and routing:** Keep `HTTP` on port `80`, and under **Default action**, select `nautilus-tg`.
   - Click **Create load balancer**.
   - **Verification:** Wait until the **State** column changes from `Provisioning` to `Active`.

4. **Update the default security group attached to `nautilus-ec2`:**
   - Go to **Network & Security** → **Security Groups**, select the default security group attached to `nautilus-ec2`, open the **Inbound rules** tab, and click **Edit inbound rules**.
   - Click **Add rule** → **Type:** `HTTP`, **Port range:** `80`.
   - For **Source**, select **Custom**, type `nautilus-sg`, and choose the matching security group ID from the dropdown.
   - Click **Save rules**.
   - **Verification:** The **Inbound rules** tab lists TCP port `80` with `nautilus-sg`'s `sg-...` ID as the source.

5. **Verify health checks and access the Nginx page:**
   - Open **Target Groups** → `nautilus-tg` → **Targets** tab, and wait for the health status to update.
   - Open **Load Balancers** → `nautilus-alb`, copy its **DNS name**, and open `http://<DNS-name>` in your browser.
   - **Verification:** `nautilus-ec2` reports `Healthy`, and opening the ALB DNS name loads the Nginx sample page.
