# Day 16 — KodeKloud 100 Days Challenge

This document covers Day 16 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Install and Configure Nginx as an LBR

### Scenario
Traffic is increasing on one of the websites managed by the **Nautilus** production support team, causing performance degradation. To improve availability, the team is deploying the application on a high-availability stack in Stratos DC and needs the Load Balancer (LBR) server (`stlb01`) configured.

**Task Requirements:**
1. Install Nginx on the LBR server (`stlb01`) if it is not already installed.
2. Configure load balancing within the `http` context using all App Servers (`stapp01`, `stapp02`, `stapp03`). Update **only** the main Nginx configuration file at `/etc/nginx/nginx.conf`.
3. Do **not** change the Apache (`httpd`) port already defined on the app servers—discover that port and use it for the upstream backends, and make sure `httpd` is running on all app servers.
4. Verify the website is accessible via `curl http://stlb01:80`.

### Solution

1. **Check `httpd` status and its `Listen` port on all app servers (`stapp01`, `stapp02`, `stapp03`):**
   ```bash
   sudo grep -i "^Listen" /etc/httpd/conf/httpd.conf
   sudo systemctl status httpd
   ```
   If `httpd` is not running on any app server, enable and start it:
   ```bash
   sudo systemctl enable --now httpd
   ```

2. **Log in to the LBR server (`stlb01`) and install Nginx:**
   ```bash
   ssh loki@stlb01
   sudo yum install -y nginx
   ```

3. **Find the IP addresses of the app servers (if using IPs in the upstream block):**
   ```bash
   getent hosts stapp01 stapp02 stapp03
   ```

4. **Update `/etc/nginx/nginx.conf` with the `upstream` and `proxy_pass` configuration:**
   ```nginx
   http {
       upstream app_servers {
           server stapp01:<PORT>;
           server stapp02:<PORT>;
           server stapp03:<PORT>;
       }

       server {
           listen       80 default_server;
           listen       [::]:80 default_server;
           server_name  _;

           location / {
               proxy_pass http://app_servers;
           }
       }
   }
   ```
   *(Replace `stapp01`/`stapp02`/`stapp03` with their IP addresses if needed, and `<PORT>` with the Apache `Listen` port found in step 1.)*

5. **Restart and enable Nginx:**
   ```bash
   sudo systemctl restart nginx
   sudo systemctl enable nginx
   ```

6. **Test the load balancer:**
   ```bash
   curl http://stlb01:80
   ```

---

## 2. 100 Days of Cloud (AWS) — Create IAM User

### Scenario
When establishing infrastructure on the AWS cloud, **Identity and Access Management (IAM)** is one of the first and most critical services to configure. The **Nautilus DevOps** team needs a new IAM user created.

**Task Requirements:**
- **IAM user name:** `iamuser_siva`

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Open the **IAM** service.
3. Go to **Users** and click **Create user**.
4. Enter `iamuser_siva` as the **User name** and click **Next**.
5. On the permissions step, select **Attach policies directly** (no policies need to be selected for now) and click **Next**.
6. Review and click **Create user**.

#### Option 2: Using the AWS CLI

1. **Create the IAM user:**
   ```bash
   aws iam create-user --user-name iamuser_siva
   ```

2. **Verify the user was created:**
   ```bash
   aws iam list-users --query "Users[?UserName=='iamuser_siva']"
   ```
