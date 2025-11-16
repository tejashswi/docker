# 🚀 Deploying Docker on AWS EC2 + Domain Mapping + SSL Setup

This guide explains how to install Docker on an AWS EC2 Ubuntu instance, run an Nginx container, map a domain, and secure it using Let's Encrypt SSL.

---

## ✅ 1. Update Server

```bash
sudo apt update -y
sudo apt upgrade -y
```

---

## ✅ 2. Install Docker

```bash
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
docker --version
```

---

## ✅ 3. Run Nginx Container on Port 80

```bash
sudo docker run -d --name nginx-server -p 80:80 nginx
```

Check container:

```bash
sudo docker ps
```

---

## ✅ 4. Allow Ports in EC2 Security Group  
Go to **AWS → EC2 → Security Groups** and allow:

- **80** (HTTP)
- **443** (HTTPS)

---

## ✅ 5. Map Domain to EC2 Public IP

Go to your **Domain DNS Panel** and add record:

```
Type: A
Host: @
Value: YOUR_EC2_PUBLIC_IP
TTL: 1 min
```

Example:

```
Type: A
Host: @
Value: 13.233.100.77
```

---

## ✅ 6. Install Nginx (Reverse Proxy for SSL)

```bash
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

---

## ✅ 7. Remove Default Nginx Page

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo rm /etc/nginx/sites-available/default
```

---

## ✅ 8. Create Reverse Proxy for Docker

```bash
sudo nano /etc/nginx/sites-available/docker.conf
```

Paste:

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:80;
    }
}
```

Enable config:

```bash
sudo ln -s /etc/nginx/sites-available/docker.conf /etc/nginx/sites-enabled/
```

Test Nginx:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

## ✅ 9. Install Certbot (SSL Certificate)

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Issue SSL:

```bash
sudo certbot --nginx -d your-domain.com
```

Auto-renew test:

```bash
sudo certbot renew --dry-run
```

---

## 🎉 SSL + Domain + Docker Deployment Completed!

Your site is now live and secured.

---

# 📤 Upload Project to GitHub

## 1. Initialize Git

```bash
git init
```

## 2. Add all files

```bash
git add .
```

## 3. Commit

```bash
git commit -m "Initial commit"
```

## 4. Add GitHub Repository

```bash
git remote add origin https://github.com/<username>/<repo>.git
```

## 5. Push Code

```bash
git branch -M main
git push -u origin main
```

If prompted:

```
Username: your-github-username
Password: your-PAT
```

---

# ✨ Done!

The project is now deployed, secured with SSL, and uploaded to GitHub.

