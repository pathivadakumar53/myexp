# myexp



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

