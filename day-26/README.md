# Day 26 — KodeKloud 100 Days Challenge

This document covers Day 26 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Git Manage Remotes

### Scenario
The **xFusionCorp** development team maintains a project under `/opt/blog.git`, cloned at `/usr/src/kodekloudrepos/blog` on the Storage Server (`ststor01`) in Stratos DC. A new Git remote has been added on the server, and the local repository needs to be updated and pushed to it.

**Task Requirements:**
1. In `/usr/src/kodekloudrepos/blog`, add a new remote named `dev_blog` pointing to `/opt/xfusioncorp_blog.git`.
2. Copy `/tmp/index.html` into the repository, then add and commit it to the `master` branch.
3. Push the `master` branch to the `dev_blog` remote.

### Solution

1. **Log in to the Storage Server (`ststor01`):**
   ```bash
   ssh natasha@ststor01
   ```

2. **Navigate to the repository and switch to `master`:**
   ```bash
   cd /usr/src/kodekloudrepos/blog
   git checkout master
   ```

3. **Check existing remotes:**
   ```bash
   git remote -v
   ```

4. **Add the new remote `dev_blog`:**
   ```bash
   git remote add dev_blog /opt/xfusioncorp_blog.git
   ```

5. **Copy `/tmp/index.html` into the repository, stage, and commit it:**
   ```bash
   cp /tmp/index.html .
   git add index.html
   git commit -m "Add index.html"
   ```

6. **Push `master` to `dev_blog`:**
   ```bash
   git push dev_blog master
   ```

---

## 2. 100 Days of Cloud (AWS) — Configuring an EC2 Instance as a Web Server with Nginx

### Scenario
The **Nautilus DevOps** team is setting up a new web server for a critical application. They need an Ubuntu EC2 instance configured with Nginx via a launch User Data script and reachable over HTTP from the internet.

**Task Requirements:**
- **Instance name:** `datacenter-ec2`
- **AMI:** Any available Ubuntu AMI
- **User Data Script:** Install `nginx` and start the `nginx` service
- **Security Group:** Allow HTTP traffic on port `80` from the internet

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Open the **EC2 Dashboard** and click **Launch instance**.
3. Configure the instance details:
   - **Name:** `datacenter-ec2`
   - **AMI:** Select an Ubuntu AMI
   - **Instance type:** Keep default (`t3.micro`)
   - **Storage:** Keep default
   - **Network settings:** Choose the default VPC and subnet, enable **Auto-assign public IP**, and create a new security group allowing **HTTP** (port `80`) and **SSH** (port `22`).
4. Under **Advanced details** → **User data**, paste the following script:
   ```bash
   #!/bin/bash
   apt update -y
   apt install nginx -y
   systemctl start nginx
   systemctl enable nginx
   ```
5. Review the configuration and click **Launch instance**.
6. Once the instance is running, copy its **Public IPv4 address** and open `http://<PUBLIC_IP>` in a browser to verify the Nginx welcome page.
