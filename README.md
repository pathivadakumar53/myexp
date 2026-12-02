# myexp


# Experiment 3: Creating a Cloud Web Server (GitHub Codespaces Edition)

**Original Aim:** Create an Amazon EC2 Instance and Host a Web Server.

**Adapted Aim:** Provision a free cloud-based Linux environment, install and configure a web server, and expose it via a public URL using GitHub Codespaces as a free, no-billing alternative to AWS EC2.

---

## Why This Substitution Is Valid

AWS EC2 requires an AWS Academy Learner Lab or a billing-enabled account. GitHub Codespaces provides a genuine cloud-hosted Linux container with root access, a terminal, and public port-forwarding — enough to demonstrate every core concept the original experiment tests: provisioning a machine, installing server software, configuring it to auto-start, opening network access, and viewing the result via a public address.

| AWS EC2 Concept | Codespaces Equivalent |
|---|---|
| EC2 Instance | GitHub Codespace (cloud Linux container) |
| AMI (Amazon Linux 2023) | Codespaces default Ubuntu image |
| t2.micro instance type | Default Codespaces machine (2-core) |
| User Data script (auto-run at boot) | Manually run equivalent commands in terminal |
| Security Group — allow HTTP (port 80) | Port Visibility set to Public |
| Public IPv4 Address | Forwarded Codespaces URL |
| Result: "Hello From Your Web Server!" | Same result, displayed at a `github.dev` URL |

---

## Requirements

- A free **GitHub account** (no credit card needed)
- A web browser
- Internet connection

---

## Step-by-Step Procedure

### Step 1: Create a GitHub Account

(Skip if you already have one)

1. Go to https://github.com
2. Click **Sign up**.
3. Enter email, password, and username.
4. Verify your email.

### Step 2: Create a Repository

1. Once logged in, click the **+** icon (top right).
2. Select **New repository**.
3. Name it (e.g., `web-serives` or `web-server-lab`).
4. Check **Add a README file**.
5. Click **Create repository**.

### Step 3: Launch a Codespace

1. On your repository's main page, click **Create a codespace**.
2. Or select **Code → Codespaces → Create codespace on main**.
3. Wait approximately 30–60 seconds while it provisions a container and opens a full VS Code environment in your browser.

### Step 4: Open the Terminal

- Use the menu: **☰ → Terminal → New Terminal**
- Or press **Ctrl + `** (backtick key).

### Step 5: Update Packages and Install Apache

```bash
sudo apt update
sudo apt install -y apache2
```

### Step 6: Start the Web Server

**Note:** Codespaces containers don't run `systemd`, so `systemctl` won't work here. Use the `service` command instead.

```bash
sudo service apache2 start
sudo service apache2 status
```

**Expected Output:**

```text
* apache2 is running
```

### Step 7: Create the Web Page

```bash
echo '<html><h1>Hello From Your Web Server!</h1></html>' | sudo tee /var/www/html/index.html
```

### Step 8: Verify Locally

```bash
curl http://localhost:80
```

**Expected Output:**

```html
<html><h1>Hello From Your Web Server!</h1></html>
```

### Step 9: Forward Port 80 (Public Access)

1. Click the **PORTS** tab in the bottom panel (next to Terminal).
2. If port 80 isn't already listed, click **Add Port**.
3. Type `80` and press Enter.
4. Right-click the port 80 row.
5. Select **Port Visibility → Public**.
6. Click the link under **Forwarded Address** to open it in a new tab.

### Step 10: View the Result

The public URL (example):

```text
https://musical-acorn-5gwgxx4pq5ph74wx-80.app.github.dev
```

The browser displays:

**Hello From Your Web Server!**

---

## Full Command Reference

```bash
sudo apt update

sudo apt install -y apache2

sudo service apache2 start

sudo service apache2 status

echo '<html><h1>Hello From Your Web Server!</h1></html>' | sudo tee /var/www/html/index.html

curl http://localhost:80
```

