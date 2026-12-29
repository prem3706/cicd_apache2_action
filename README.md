# 🚀 Static Website Deployment on AWS EC2 with Apache2

[![Deploy](https://github.com/prem3706/cicd_apache2_action/actions/workflows/github-actions-ec2.yml/badge.svg)](https://github.com/prem3706/cicd_apache2_action/actions/workflows/github-actions-ec2.yml)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?logo=ubuntu&logoColor=white)
![Apache2](https://img.shields.io/badge/Web_Server-Apache2-D22128)

A CI/CD pipeline that automatically deploys a static resume website to an AWS EC2 instance running **Apache2**, using **GitHub Actions**. Every push to `main` updates the live site.

## 📐 Architecture

```mermaid
flowchart LR
    A[Developer] -->|git push| B[GitHub Repository]
    B --> C[GitHub Actions Runner]
    C -->|rsync over SSH| D["EC2: /home/ubuntu/website"]
    D -->|copy| E["/var/www/html"]
    E --> F[Apache2]
    F -->|HTTP :80| G[Visitors]
```

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Cloud | AWS EC2 (t2.micro) |
| Operating system | Ubuntu Server 24.04 LTS |
| Web server | Apache2 |
| CI/CD | GitHub Actions |
| Website | HTML, CSS |

## 📁 Project Structure

```text
aws-cicd-demo/
├── .github/
│   └── workflows/
│       └── github-actions-ec2.yml
├── index.html
├── style.css
└── README.md
```

## ⚙️ Setup

### 1. Launch the EC2 instance

Use Ubuntu Server 24.04 LTS, type `t2.micro`, with a new key pair. Add these Security Group rules:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | `0.0.0.0/0` (practice only) |
| HTTP | 80 | `0.0.0.0/0` |

### 2. Prepare the server

```bash
chmod 400 website-key.pem
ssh -i website-key.pem ubuntu@YOUR_PUBLIC_IP

sudo apt update && sudo apt install apache2 -y
sudo systemctl enable --now apache2
mkdir -p /home/ubuntu/website
```

### 3. Add GitHub Secrets

Go to **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
|---|---|
| `EC2_SSH_KEY` | Full contents of the `.pem` file |
| `HOST_DNS` | EC2 public IP or public DNS |
| `USERNAME` | `ubuntu` |
| `TARGET_DIR` | `/home/ubuntu/website` |

### 4. Deploy

```bash
git add .
git commit -m "Update website"
git push origin main
```

Check the **Actions** tab for a green tick, then open `http://YOUR_PUBLIC_IP`.

## 🔄 Pipeline Steps

1. **Checkout** the repository.
2. **Upload** the files to EC2 over SSH.
3. **Publish** them to `/var/www/html`.
4. **Restart** Apache2.

The full definition is in [`github-actions-ec2.yml`](.github/workflows/github-actions-ec2.yml).

## 🧯 Troubleshooting

| Problem | Fix |
|---|---|
| Connection timed out in Actions | Check that port 22 is open and `HOST_DNS` is correct |
| SSH authentication failed | Re-paste the full key and confirm `USERNAME` is `ubuntu` |
| Upload step fails | Run `mkdir -p /home/ubuntu/website` on EC2 |
| Default Apache2 page appears | Check the workflow succeeded and `/var/www/html` has your files |
| Site not opening | Use `http://`, open port 80, run `sudo systemctl status apache2` |
| IP changed after a restart | Update `HOST_DNS` or use an Elastic IP |

## 🔐 Security Notes

- The private key is stored in GitHub Secrets. Never commit the `.pem` file.
- SSH is open to all IPs because GitHub-hosted runner addresses change. This is for practice, not production.
- Terminate the instance after practice to avoid charges.

## 🌱 Future Improvements

- HTTPS with a domain name and Let's Encrypt
- Deployment without public SSH (AWS Systems Manager)
- A dedicated deployment user with limited permissions
