# AWS Multiple Account Profile Setup on Windows with WSL

This document explains how to configure **multiple AWS accounts/profiles** on a **Windows machine with WSL (Linux)**.

It is divided into:

* **First-time setup** (includes symlink creation)
* **Next-time setup** (no symlink required)

---

## Prerequisites

* Windows 10/11
* WSL installed (Ubuntu recommended)
* AWS accounts with **different root emails**
* IAM users created for CLI access (do **not** use root credentials)

---

# PART 1: FIRST-TIME SETUP (ONE-TIME ONLY)

## 1. Install AWS CLI on Windows

1. Download AWS CLI v2:
   [https://aws.amazon.com/cli/](https://aws.amazon.com/cli/)
2. Install `AWSCLIV2.msi`
3. Restart PowerShell / CMD

Verify:

```powershell
aws --version
```

---

## 2. Install AWS CLI v2 in WSL (Ubuntu)

Run in WSL terminal:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
sudo apt install unzip -y
unzip awscliv2.zip
sudo ./aws/install
```

Verify:

```bash
aws --version
```

---

## 3. Create IAM Users (Per AWS Account)

For **each AWS account**:

1. Login to AWS Console using **root email**
2. Open **IAM → Users → Create user**
3. Username example:

   ```
   cli-user
   ```
4. Attach policy (initially):

   ```
   AdministratorAccess
   ```
5. Create **Access Key** → Use case: **CLI**
6. Save:

   * Access Key ID
   * Secret Access Key

---

## 4. Configure Multiple Profiles on Windows

Open PowerShell / CMD:

```powershell
aws configure --profile rishab
aws configure --profile prashant
```

Example input:

```text
AWS Access Key ID:     <ACCESS_KEY>
AWS Secret Access Key: <SECRET_KEY>
Default region name:  ap-south-1
Default output format: json
```

Profiles are stored at:

```
C:\Users\<USERNAME>\.aws\
```

---

## 5. Create Symlink for WSL (ONE TIME ONLY)

This step makes WSL and Windows share the same AWS profiles.

Run in WSL:

```bash
rm -rf ~/.aws
ln -s /mnt/c/Users/<USERNAME>/.aws ~/.aws
```

> ⚠️ This step is required **only once**.

---

## 6. Verify Profiles

```bash
aws configure list-profiles
aws sts get-caller-identity --profile rishab
```

---

# PART 2: NEXT-TIME SETUP (NO SYMLINK REQUIRED)

If the symlink already exists, **skip Part 1 – Step 5**.

Only follow the steps below.

---

## 1. Create IAM User in New AWS Account

* Login as root (console only)
* Create IAM user
* Generate CLI access keys

---

## 2. Add New Profile (Windows OR WSL)

```bash
aws configure --profile newprofile
```

Because of the symlink, this profile is automatically available in:

* Windows
* WSL

---

## 3. Use Profiles

### List profiles

```bash
aws configure list-profiles
```

### Use a specific profile

```bash
aws s3 ls --profile rishab
```

### Set default profile (temporary)

**Windows (PowerShell):**

```powershell
$env:AWS_PROFILE="rishab"
```

**WSL (Linux):**

```bash
export AWS_PROFILE=rishab
```

---

## 4. Delete an AWS Profile

Profiles must be removed manually.

### Edit credentials:

```bash
nano ~/.aws/credentials
```

Delete the profile block.

### Edit config:

```bash
nano ~/.aws/config
```

Delete the matching `[profile name]` block.

Verify:

```bash
aws configure list-profiles
```

---

# Best Practices

* ❌ Never use root access keys
* ✅ One IAM user per AWS account
* ✅ Enable MFA on IAM users
* ✅ Rotate access keys regularly
* ✅ Use simple profile names (e.g., `dev`, `prod`)

---

## Final Result

* Multiple AWS accounts
* Clean named profiles
* Single shared config between Windows & WSL
* Secure and scalable setup

---

**End of Document**
