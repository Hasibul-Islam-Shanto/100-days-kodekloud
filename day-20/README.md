# Day 20 — KodeKloud 100 Days Challenge

This document covers Day 20 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Configure Nginx + PHP-FPM Using Unix Socket

### Scenario
The **Nautilus** application development team is launching a new PHP-based application on **App Server 1** (`stapp01`) in Stratos DC and needs Nginx configured with PHP-FPM 8.3 over a Unix socket.

**Task Requirements:**
1. Install Nginx on App Server 1 (`stapp01`), configure it to listen on port `8099`, and set its document root to `/var/www/html`.
2. Install `php-fpm` version `8.3` on App Server 1 (`info.php` must report PHP Version `8.3`) and configure it to use the Unix socket `/var/run/php-fpm/default.sock` (creating parent directories if needed).
3. Configure `php-fpm` and Nginx to work together.
4. Test from the jump host with `curl http://stapp01:8099/index.php`—it must print `Welcome to xFusionCorp Industries!`.

> **Note:** `index.php` and `info.php` are already placed under `/var/www/html`—do **not** modify these files.

### Solution

1. **Log in to App Server 1 (`stapp01`):**
   ```bash
   ssh tony@stapp01
   ```

2. **Install Nginx and PHP 8.3 (`php-fpm`):**
   ```bash
   sudo yum install -y nginx
   sudo yum install -y https://rpms.remirepo.net/enterprise/remi-release-$(rpm -E %rhel).rpm
   sudo yum module reset php -y
   sudo yum module enable php:remi-8.3 -y
   sudo yum install -y php-fpm
   ```

3. **Create the socket directory and set ownership:**
   ```bash
   sudo mkdir -p /var/run/php-fpm
   sudo chown nginx:nginx /var/run/php-fpm
   ```

4. **Update `/etc/php-fpm.d/www.conf` to run as `nginx` and listen on `/var/run/php-fpm/default.sock`:**
   ```bash
   sudo sed -i 's/^user = .*/user = nginx/' /etc/php-fpm.d/www.conf
   sudo sed -i 's/^group = .*/group = nginx/' /etc/php-fpm.d/www.conf
   sudo sed -i 's|^listen = .*|listen = /var/run/php-fpm/default.sock|' /etc/php-fpm.d/www.conf
   sudo sed -i 's/^;*listen.owner = .*/listen.owner = nginx/' /etc/php-fpm.d/www.conf
   sudo sed -i 's/^;*listen.group = .*/listen.group = nginx/' /etc/php-fpm.d/www.conf
   sudo sed -i 's/^;*listen.mode = .*/listen.mode = 0660/' /etc/php-fpm.d/www.conf
   ```

5. **Configure Nginx for port `8099` and PHP-FPM in `/etc/nginx/conf.d/php.conf`:**
   ```nginx
   server {
       listen 8099;
       server_name stapp01;
       root /var/www/html;
       index index.php index.html;

       location / {
           try_files $uri $uri/ =404;
       }

       location ~ \.php$ {
           include fastcgi_params;
           fastcgi_pass unix:/var/run/php-fpm/default.sock;
           fastcgi_index index.php;
           fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
       }
   }
   ```

6. **Enable and start both `php-fpm` and `nginx`:**
   ```bash
   sudo systemctl enable --now php-fpm nginx
   ```

7. **Test from the jump host:**
   ```bash
   curl http://stapp01:8099/index.php
   ```

---

## 2. 100 Days of Cloud (AWS) — Create IAM Role for EC2 with Policy Attachment

### Scenario
When establishing infrastructure on AWS, **Identity and Access Management (IAM)** is one of the most critical services to configure. The **Nautilus DevOps** team needs an IAM role for EC2 with an existing policy attached.

**Task Requirements:**
- **IAM role name:** `iamrole_kirsty`
- **Entity type / Use case:** `AWS Service` → `EC2`
- **Attached policy:** `iampolicy_kirsty`

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console
1. Log in to the AWS Console with the provided credentials.
2. Open the **IAM** service and go to **Roles**.
3. Click **Create role**.
4. Select **AWS service** as the trusted entity type and **EC2** as the use case, then click **Next**.
5. Search for and attach `iampolicy_kirsty`, then click **Next**.
6. Enter `iamrole_kirsty` as the role name and click **Create role**.

#### Option 2: Using the AWS CLI

1. **Create a trust policy file named `trust-policy.json`:**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {
           "Service": "ec2.amazonaws.com"
         },
         "Action": "sts:AssumeRole"
       }
     ]
   }
   ```

2. **Create the IAM role:**
   ```bash
   aws iam create-role \
     --role-name iamrole_kirsty \
     --assume-role-policy-document file://trust-policy.json
   ```

3. **Retrieve the ARN for `iampolicy_kirsty` and attach it to the role:**
   ```bash
   POLICY_ARN=$(aws iam list-policies \
     --query "Policies[?PolicyName=='iampolicy_kirsty'].Arn" \
     --output text)
   echo "$POLICY_ARN"

   aws iam attach-role-policy \
     --role-name iamrole_kirsty \
     --policy-arn "$POLICY_ARN"
   ```

4. **Verify the attached policy on the role:**
   ```bash
   aws iam list-attached-role-policies --role-name iamrole_kirsty
   ```
