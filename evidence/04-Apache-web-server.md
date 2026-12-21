# Apache Web Server Setup

## 1. Objective
To understand how to install and configure the Apache Web Server on Ubuntu Linux.

## 2. Introduction
Apache is an open-source web server used to host and deliver web pages over HTTP.

## 3. Installation Commands

Update package lists:

```bash
sudo apt update
```

Install Apache:

```bash
sudo apt install apache2 -y
```

## 4. Start Apache Service

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

## 5. Verify Apache Status

```bash
sudo systemctl status apache2
```

## 6. Create a Sample Website

```bash
echo "<h1>Welcome to Codomax AWS Project</h1>" | sudo tee /var/www/html/index.html
```

## 7. Website Testing

Open the EC2 public IPv4 address in a browser:

```text
http://YOUR_PUBLIC_IP
```

## 8. Evidence Status

Apache installation and configuration commands documented.

Actual command execution and live EC2 deployment: Pending.

## 9. Conclusion

Apache Web Server can host HTML websites on an Ubuntu EC2 instance and make them accessible through a web browser.
