# Day 23 — KodeKloud 100 Days Challenge

This document covers Day 23 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Fork a Git Repository

### Scenario
The **Nautilus** project teams use a Gitea server for source control. A new developer named `jon` joined the team and needs to fork an existing repository to start working on a project.

**Task Requirements:**
1. Click on the **Gitea UI** button on the top bar to access the Gitea page.
2. Log in to the Gitea server using username `jon` and password `Jon_pass123`.
3. Locate the Git repository named `sarah/story-blog` and fork it under the `jon` user.

### Solution

1. Open the **Gitea UI** from the top bar.
2. Log in with username `jon` and password `Jon_pass123`.
3. Navigate to (or search for) the `sarah/story-blog` repository.
4. Click **Fork**, verify the destination owner is `jon`, and confirm to create the forked repository (`jon/story-blog`).

---

## 2. 100 Days of Cloud (AWS) — Data Migration Between S3 Buckets Using AWS CLI

### Scenario
As part of a data migration project, the **Nautilus DevOps** team needs to create a new private S3 bucket and migrate all data from an existing S3 bucket using the AWS CLI while ensuring data consistency.

**Task Requirements:**
1. **Create a new private S3 bucket:** `devops-sync-211381448`
2. **Data migration:** Migrate all data from `devops-s3-211381448` to `devops-sync-211381448`
3. **Ensure data consistency:** Verify both buckets contain the same data
4. **Use AWS CLI** for creation and migration

### Solution

1. **Create the new private S3 bucket and enable Block Public Access:**
   ```bash
   aws s3api create-bucket \
     --bucket devops-sync-211381448 \
     --region us-east-1

   aws s3api put-public-access-block \
     --bucket devops-sync-211381448 \
     --public-access-block-configuration \
       "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" \
     --region us-east-1
   ```

2. **Migrate all data from the source bucket to the destination bucket:**
   ```bash
   aws s3 sync \
     s3://devops-s3-211381448 \
     s3://devops-sync-211381448 \
     --region us-east-1
   ```
