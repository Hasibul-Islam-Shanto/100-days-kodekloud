# Day 25 — KodeKloud 100 Days Challenge

This document covers Day 25 tasks and solutions for both the **100 Days of DevOps** and **100 Days of Cloud (AWS)** tracks on KodeKloud.

---

## 1. 100 Days of DevOps — Git Merge Branches

### Scenario
The **Nautilus** application development team is working on `/opt/media.git`, which is cloned at `/usr/src/kodekloudrepos/media` on the Storage Server (`ststor01`) in Stratos DC. They need a new feature branch created, updated with a file, merged back into `master`, and pushed to `origin`.

**Task Requirements:**
1. Create a new branch named `xfusion` in `/usr/src/kodekloudrepos/media` from `master`.
2. Copy `/tmp/index.html` into the repository, then stage and commit it on `xfusion`.
3. Merge `xfusion` back into `master`.
4. Push both `xfusion` and `master` to `origin`.

### Solution

1. **Log in to the Storage Server (`ststor01`):**
   ```bash
   ssh natasha@ststor01
   ```

2. **Navigate to the repository and confirm you are on `master`:**
   ```bash
   cd /usr/src/kodekloudrepos/media
   git checkout master
   git pull origin master
   ```

3. **Create and switch to the `xfusion` branch from `master`:**
   ```bash
   git checkout -b xfusion
   ```

4. **Copy `/tmp/index.html` into the repository, stage, and commit it:**
   ```bash
   cp /tmp/index.html .
   git add index.html
   git commit -m "Add index.html"
   ```

5. **Switch back to `master` and merge `xfusion`:**
   ```bash
   git checkout master
   git merge xfusion
   ```

6. **Push both branches to `origin`:**
   ```bash
   git push origin xfusion
   git push origin master
   ```

---

## 2. 100 Days of Cloud (AWS) — Setting Up an EC2 Instance and CloudWatch Alarm

### Scenario
The **Nautilus DevOps** team needs an Ubuntu EC2 instance for their application along with a CloudWatch alarm that monitors CPU utilization and sends notifications to an existing SNS topic (`nautilus-sns-topic`) if CPU utilization reaches or exceeds `90%` for one consecutive 5-minute period.

**Task Requirements:**
1. **Launch EC2 Instance:** Create an EC2 instance named `nautilus-ec2` using an Ubuntu AMI.
2. **Create CloudWatch Alarm (`nautilus-alarm`):**
   - **Statistic:** `Average`
   - **Metric:** `CPUUtilization`
   - **Threshold:** `>= 90%` for `1` consecutive 5-minute period
   - **Alarm Actions:** Send a notification to `nautilus-sns-topic`

> **Note:** You can run the `showcreds` command on the `aws-client` host to retrieve the AWS credentials.

### Solution

#### Option 1: Using the AWS Management Console

1. **Launch `nautilus-ec2` (Ubuntu):**
   - Open **EC2** in **US East (N. Virginia) `us-east-1`** and go to **Instances** → **Launch instances**.
   - **Name:** `nautilus-ec2`
   - **Application and OS Images (AMI):** Select **Ubuntu** (e.g., Ubuntu Server 24.04 LTS or 22.04 LTS).
   - **Instance type:** Select `t3.micro` (or any permitted free-tier instance type).
   - Click **Launch instance**.
   - **Verification:** Wait until **Instance state** shows `Running` and note the Instance ID (`i-...`).

2. **Open CloudWatch Alarms:**
   - Search for **CloudWatch** in the top bar (confirming region `us-east-1`), go to **Alarms** → **All alarms**, and click **Create alarm**.

3. **Select Metric and Configure Conditions:**
   - Click **Select metric** → **EC2** → **Per-Instance Metrics** → search for your `nautilus-ec2` Instance ID → check `CPUUtilization` → click **Select metric**.
   - **Statistic:** `Average`
   - **Period:** `5 minutes`
   - **Threshold type:** `Static`
   - **Whenever CPUUtilization is...:** `Greater/Equal (>=)` `90`
   - Expand **Additional configuration** and set **Datapoints to alarm** to `1 out of 1`.
   - Click **Next**.
   - **Verification:** The graph preview displays a horizontal threshold line at `90`.

4. **Configure Notification Action:**
   - Under **Notification**, keep **Alarm state trigger** set to `In alarm`.
   - Choose **Select an existing SNS topic** and select `nautilus-sns-topic`.
   - Click **Next**.

5. **Name and Create the Alarm:**
   - **Alarm name:** `nautilus-alarm`
   - Click **Next**, review the summary, and click **Create alarm**.
   - **Verification:** `nautilus-alarm` appears in **All alarms** with `CPUUtilization >= 90` and `nautilus-sns-topic` attached under **Actions** (the initial state is usually `Insufficient data` for a few minutes until the first 5-minute metric arrives).

#### Option 2: Using the AWS CLI

1. **Fetch the latest Ubuntu AMI ID and the SNS topic ARN:**
   ```bash
   REGION="us-east-1"

   AMI_ID=$(aws ssm get-parameters \
     --names /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
     --region "$REGION" \
     --query "Parameters[0].Value" \
     --output text)

   SNS_TOPIC_ARN=$(aws sns list-topics \
     --region "$REGION" \
     --query "Topics[?ends_with(TopicArn, ':nautilus-sns-topic')].TopicArn" \
     --output text)

   echo "AMI: $AMI_ID | SNS: $SNS_TOPIC_ARN"
   ```

2. **Launch `nautilus-ec2` and wait until it is running:**
   ```bash
   INSTANCE_ID=$(aws ec2 run-instances \
     --image-id "$AMI_ID" \
     --instance-type t3.micro \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=nautilus-ec2}]' \
     --region "$REGION" \
     --query "Instances[0].InstanceId" \
     --output text)
   echo "Instance ID: $INSTANCE_ID"

   aws ec2 wait instance-running \
     --instance-ids "$INSTANCE_ID" \
     --region "$REGION"
   ```

3. **Create the CloudWatch alarm (`nautilus-alarm`):**
   ```bash
   aws cloudwatch put-metric-alarm \
     --alarm-name nautilus-alarm \
     --alarm-description "Alarm when CPU exceeds 90% for 5 minutes on nautilus-ec2" \
     --namespace AWS/EC2 \
     --metric-name CPUUtilization \
     --dimensions Name=InstanceId,Value="$INSTANCE_ID" \
     --statistic Average \
     --period 300 \
     --evaluation-periods 1 \
     --threshold 90 \
     --comparison-operator GreaterThanOrEqualToThreshold \
     --alarm-actions "$SNS_TOPIC_ARN" \
     --region "$REGION"
   ```

4. **Verify the alarm configuration:**
   ```bash
   aws cloudwatch describe-alarms \
     --alarm-names nautilus-alarm \
     --region "$REGION" \
     --query "MetricAlarms[0].{Name:AlarmName,Metric:MetricName,Namespace:Namespace,Statistic:Statistic,Period:Period,EvalPeriods:EvaluationPeriods,Threshold:Threshold,Comparison:ComparisonOperator,Dimensions:Dimensions,AlarmActions:AlarmActions,State:StateValue}"
   ```
