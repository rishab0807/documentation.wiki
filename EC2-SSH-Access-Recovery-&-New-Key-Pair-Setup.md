# EC2 SSH Access Recovery & New Key Pair Setup  
### (Ubuntu EC2 – WSL + Windows PowerShell)

This document explains how to regain SSH access to an existing **Ubuntu EC2 instance** when the original PEM file is lost **without stopping the instance**, using **AWS Systems Manager (SSM)** and a **new key pair**.

---

## Prerequisites

- EC2 instance is **running**
- Instance OS: **Ubuntu**
- AWS Console access
- Ability to attach an **IAM role** to the instance
- Local machine with:
  - **WSL (Linux)**
  - **Windows PowerShell**

---

## High-Level Flow

1. Create a **new EC2 key pair**
2. Extract the **public SSH key**
3. Access instance via **SSM Session Manager**
4. Add public key to Ubuntu user
5. Verify SSH from **WSL**
6. Verify SSH from **Windows PowerShell**
7. (Optional) Connect using **PuTTY**

---

## Step 1: Create a New Key Pair (AWS)

1. AWS Console → **EC2 → Key Pairs**
2. Click **Create key pair**
3. Settings:
   - Name: `recovery-key-tyloones-main`
   - Type: **RSA**
   - Format: **PEM**
4. Download the file:
```

recovery-key-tyloones-main.pem

````

---

## Step 2: Prepare Key in WSL

```bash
mkdir -p ~/.ssh
cp /mnt/c/Users/HP/Downloads/recovery-key-tyloones-main.pem ~/.ssh/
chmod 600 ~/.ssh/recovery-key-tyloones-main.pem
````

---

## Step 3: Extract Public SSH Key (WSL)

```bash
ssh-keygen -y -f ~/.ssh/recovery-key-tyloones-main.pem
```

Example output:

```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQ...
```

➡ Copy the **entire line** (this is the public SSH key).

---

## Step 4: Access EC2 Using AWS Session Manager

### Attach IAM Role (if not present)

Attach a role with the following policy:

```
AmazonSSMManagedInstanceCore
```

Path:

```
EC2 → Instance → Actions → Security → Modify IAM role
```

Wait **2–3 minutes** after attaching the role.

---

### Start Session

```
AWS Console → Systems Manager → Session Manager → Start session
```

---

## Step 5: Add Public Key on Ubuntu EC2

### Switch to ubuntu user

```bash
sudo su - ubuntu
```

### Add public key

```bash
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste the copied **public SSH key** on a new line.

---

### Fix Permissions (CRITICAL)

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chown -R ubuntu:ubuntu ~/.ssh
```

---

## Step 6: Test SSH from WSL (Validation)

```bash
ssh -i ~/.ssh/recovery-key-tyloones-main.pem ubuntu@35.154.249.196
```

**Expected Result:**

* SSH login succeeds
* No password prompt
* User logged in as `ubuntu`

---

## Step 7: Test SSH from Windows PowerShell (Validation)

### Copy key to Windows

```bash
cp ~/.ssh/recovery-key-tyloones-main.pem /mnt/c/Users/HP/.ssh/
```

---

### Fix Windows File Permissions

(Open **PowerShell as Administrator**)

```powershell
icacls C:\Users\HP\.ssh\recovery-key-tyloones-main.pem /inheritance:r
icacls C:\Users\HP\.ssh\recovery-key-tyloones-main.pem /grant:r HP:F
```

---

### Connect via PowerShell

```powershell
ssh -i C:\Users\HP\.ssh\recovery-key-tyloones-main.pem ubuntu@35.154.249.196
```

**Expected Result:**

* SSH login succeeds
* No password prompt
* User logged in as `ubuntu`

---

## Optional: Connect Using PuTTY

### Convert PEM → PPK

1. Open **PuTTYgen**
2. Load `recovery-key-tyloones-main.pem`
3. Click **Save private key**
4. Save as:

   ```
   recovery-key-tyloones-main.ppk
   ```

---

### PuTTY Configuration

* Host:

  ```
  ubuntu@35.154.249.196
  ```
* Port: `22`
* Connection → SSH → Auth → select `.ppk`
* Click **Open**

---

## Verification Commands (Run on EC2)

```bash
whoami
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Expected output:

* User: `ubuntu`
* `.ssh` permission: `700`
* `authorized_keys` permission: `600`

---

## Security Best Practices

* Rotate SSH keys periodically
* Remove unused keys from `authorized_keys`
* Prefer **SSM Session Manager** over SSH
* Disable password authentication

```bash
sudo nano /etc/ssh/sshd_config
```

Set:

```
PasswordAuthentication no
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

---

## Summary

| Access Method          | Status |
| ---------------------- | ------ |
| WSL SSH                | ✅      |
| Windows PowerShell SSH | ✅      |
| PuTTY                  | ✅      |
| No downtime            | ✅      |
| No instance stop       | ✅      |

---

**Document Owner:** DevOps / Cloud Team
**OS Covered:** Ubuntu EC2
**Platforms:** WSL, Windows PowerShell, PuTTY

```