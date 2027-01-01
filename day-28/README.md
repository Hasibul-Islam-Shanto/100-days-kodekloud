# Day 28 — KodeKloud 100 Days Challenge

This document covers Day 28 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Git Cherry Pick

### Scenario
The **Nautilus** application development team is working on `/opt/blog.git`, cloned at `/usr/src/kodekloudrepos/blog` on the Storage Server (`ststor01`) in Stratos DC. A developer is actively working on the `feature` branch, and only one specific commit (`Update info.txt`) needs to be merged into `master`.

**Task Requirements:**
1. Cherry-pick the commit with the message `Update info.txt` from the `feature` branch into `master` in `/usr/src/kodekloudrepos/blog`.
2. Push the updated `master` branch to the remote repository (`origin`).

### Solution

1. **Log in to the Storage Server (`ststor01`):**
   ```bash
   ssh natasha@ststor01
   ```

2. **Navigate to the repository:**
   ```bash
   cd /usr/src/kodekloudrepos/blog
   ```

3. **Check the branches and commit history to find the commit hash for `Update info.txt`:**
   ```bash
   git branch
   git log --oneline
   ```
   Copy the commit ID of the `Update info.txt` commit.

4. **Switch to the `master` branch:**
   ```bash
   git checkout master
   ```

5. **Cherry-pick the commit onto `master`:**
   ```bash
   git cherry-pick <commit_hash>
   ```

6. **Push the changes to `origin`:**
   ```bash
   git push origin master
   ```

---

## 2. 100 Days of Cloud (AWS) — Creating a Private ECR Repository

### Scenario
The **Nautilus DevOps** team is setting up a containerized application and needs a private Amazon Elastic Container Registry (ECR) repository to store their Docker images, then build and push an image from `/root/pyapp` on `aws-client`.

**Task Requirements:**
1. Create a private ECR repository named `nautilus-ecr`.
2. Build a Docker image from the `Dockerfile` located in `/root/pyapp` on `aws-client`.
3. Push the image to `nautilus-ecr` with the `latest` tag.

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

1. **Create the private ECR repository:**
   - Log in to the AWS Console with the provided credentials.
   - Open **Amazon ECR** → **Repositories** → **Create repository**.
   - Keep visibility as **Private**, enter `nautilus-ecr` as the repository name, and click **Create**.

2. **Authenticate Docker to the ECR registry on `aws-client`:**
   ```bash
   aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
   ```

3. **Build, tag, and push the Docker image:**
   ```bash
   cd /root/pyapp
   docker build -t nautilus-ecr:latest .
   docker tag nautilus-ecr:latest <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/nautilus-ecr:latest
   docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/nautilus-ecr:latest
   ```
