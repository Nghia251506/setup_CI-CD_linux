# Hướng dẫn deploy project Node.js lên Linux bằng PM2 + CI/CD (GitHub Actions)

> **Tài liệu công khai** — áp dụng cho **Node.js / NestJS / Express / Fastify** chạy trực tiếp trên server (không Docker).  
> Hệ điều hành ví dụ: **Rocky Linux / AlmaLinux / CentOS Stream**. Ubuntu/Debian có ghi chú ở cuối.

---

## Mục lục

1. [Luồng hoạt động](#1-luồng-hoạt-động)
2. [Yêu cầu](#2-yêu-cầu)
3. [Chuẩn bị server Linux](#3-chuẩn-bị-server-linux)
4. [Cài Node.js (nvm) & PM2](#4-cài-nodejs-nvm--pm2)
5. [Cấu trúc project khuyến nghị](#5-cấu-trúc-project-khuyến-nghị)
6. [Cấu hình PM2 (ecosystem.config.js)](#6-cấu-hình-pm2-ecosystemconfigjs)
7. [Script deploy thủ công](#7-script-deploy-thủ-công)
8. [Deploy tay lần đầu (bắt buộc test trước CI/CD)](#8-deploy-tay-lần-đầu-bắt-buộc-test-trước-cicd)
9. [Cài GitHub Self-hosted Runner](#9-cài-github-self-hosted-runner)
10. [Thiết lập CI/CD với GitHub Actions](#10-thiết-lập-cicd-với-github-actions)
11. [Nginx reverse proxy (tùy chọn)](#11-nginx-reverse-proxy-tùy-chọn)
12. [Kiểm tra & giám sát](#12-kiểm-tra--giám-sát)
13. [Xử lý lỗi thường gặp](#13-xử-lý-lỗi-thường-gặp)
14. [Checklist bảo mật](#14-checklist-bảo-mật)
15. [Phụ lục: Ubuntu/Debian](#15-phụ-lục-ubuntudebian)

---

## 1. Luồng hoạt động

```mermaid
flowchart TB
  subgraph local [Máy Developer]
    A[Code + commit]
    B[git push branch dev/main]
  end

  subgraph github [GitHub]
    C[Repository]
    D[GitHub Actions Workflow]
  end

  subgraph server [Server Linux]
    E[Self-hosted Runner]
    F[Checkout code]
    G[Copy .env]
    H[npm ci]
    I[npm run build]
    J[pm2 reload / start]
    K[App chạy nền port 3000]
  end

  A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K
```

**Tóm tắt:** Push code → GitHub Actions → Runner trên server cài dependency, build, restart PM2. App chạy nền, tự khởi động lại khi server reboot (nếu đã `pm2 startup`).

---

## 2. Yêu cầu

### Phần cứng server (tối thiểu)

| Mục | Khuyến nghị |
|-----|-------------|
| CPU | 2 vCPU |
| RAM | 2–4 GB |
| Disk | 20 GB+ SSD |
| OS | Rocky Linux 8/9, AlmaLinux, Ubuntu 22.04+ |

### Phần mềm

| Công cụ | Mục đích |
|---------|----------|
| Git | Clone / checkout code |
| Node.js 18+ hoặc 20 LTS | Runtime |
| npm hoặc yarn / pnpm | Package manager |
| PM2 | Process manager |
| GitHub account | Repo + Actions |

### Kiến thức cơ bản

- SSH, `git`, `npm`
- File `.env` không commit lên Git
- Hiểu `package.json` scripts (`build`, `start:prod`…)

---

## 3. Chuẩn bị server Linux

### 3.1. SSH và tạo user deploy

```bash
ssh root@<IP_SERVER>

sudo useradd -m -s /bin/bash deploy
sudo passwd deploy
sudo usermod -aG wheel deploy
```

### 3.2. Cập nhật hệ thống

**Rocky / Alma:**

```bash
sudo dnf update -y
sudo dnf install -y git curl tar gcc-c++ make
```

`gcc-c++` và `make` cần khi một số npm package phải build native addon.

### 3.3. Firewall

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --permanent --add-port=3000/tcp   # hoặc chỉ mở 80/443 nếu dùng Nginx
sudo firewall-cmd --reload
```

### 3.4. Thư mục app & secrets

```bash
sudo mkdir -p /opt/my-node-app
sudo mkdir -p /opt/my-node-app-secrets
sudo chown -R deploy:deploy /opt/my-node-app /opt/my-node-app-secrets
```

File `.env` production: `/opt/my-node-app-secrets/.env`

---

## 4. Cài Node.js (nvm) & PM2

Khuyến nghị **nvm** để chọn đúng phiên bản Node theo project.

### 4.1. Cài nvm (user `deploy`)

```bash
su - deploy
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash

# Load nvm (hoặc logout/login)
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

nvm install 20
nvm use 20
nvm alias default 20
node -v
npm -v
```

Thêm vào `~/.bashrc` (nvm installer thường đã thêm):

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

### 4.2. Cài PM2 global

```bash
npm install -g pm2
pm2 -v
```

### 4.3. PM2 tự chạy khi server reboot

```bash
pm2 startup
# Copy và chạy lệnh sudo mà PM2 in ra (dạng: sudo env PATH=... pm2 startup systemd -u deploy --hp /home/deploy)

pm2 save
```

Sau mỗi lần `pm2 start` app mới, chạy `pm2 save` để lưu danh sách process.

---

## 5. Cấu trúc project khuyến nghị

```
my-api/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── deploy/
│   └── deploy.sh
├── src/
├── dist/                    # Output sau build (NestJS)
├── ecosystem.config.js      # Cấu hình PM2
├── package.json
├── package-lock.json        # Nên commit lockfile
├── .env.example
├── .gitignore               # Phải có .env, node_modules
└── README.md
```

**package.json** scripts ví dụ (NestJS):

```json
{
  "scripts": {
    "build": "nest build",
    "start:prod": "node dist/main.js"
  },
  "engines": {
    "node": ">=18"
  }
}
```

---

## 6. Cấu hình PM2 (ecosystem.config.js)

Tạo file ở root project:

```javascript
module.exports = {
  apps: [
    {
      name: 'my-api',
      script: 'dist/main.js',
      cwd: __dirname,
      instances: 1,
      exec_mode: 'fork',
      autorestart: true,
      watch: false,
      max_memory_restart: '1G',
      env: {
        NODE_ENV: 'production',
        PORT: 3000,
      },
    },
  ],
};
```

| Tuỳ chọn | Ý nghĩa |
|----------|---------|
| `name` | Tên app trong `pm2 list` |
| `script` | Entry point sau build |
| `instances` | Số process (cluster mode nếu `exec_mode: 'cluster'`) |
| `max_memory_restart` | Restart nếu leak RAM |

**Biến môi trường:** PM2 đọc từ shell hoặc dùng `dotenv` trong app. Trên server, copy `.env` vào thư mục project trước khi start (xem deploy script).

---

## 7. Script deploy thủ công

Tạo `deploy/deploy.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/.." && pwd)"
cd "$ROOT_DIR"
APP_NAME="my-api"

echo "==> Deploy Node: $ROOT_DIR"

# Load nvm (runner / SSH non-login shell)
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

if [[ ! -f .env ]]; then
  echo "ERROR: Thiếu file .env"
  exit 1
fi

echo "==> Install dependencies..."
npm ci

echo "==> Build..."
npm run build

echo "==> Restart PM2..."
if pm2 describe "$APP_NAME" &>/dev/null; then
  pm2 reload ecosystem.config.js --update-env
else
  pm2 start ecosystem.config.js
fi

pm2 save

echo "==> Status:"
pm2 status
```

```bash
chmod +x deploy/deploy.sh
```

**Lưu ý:** Dùng `npm ci` thay vì `npm install` trên server/CI — reproducible, nhanh hơn khi có `package-lock.json`.

---

## 8. Deploy tay lần đầu (bắt buộc test trước CI/CD)

```bash
su - deploy
cd ~
git clone git@github.com:<ORG>/<REPO>.git my-api
cd my-api
git checkout dev

cp /opt/my-node-app-secrets/.env .env
chmod 600 .env

chmod +x deploy/deploy.sh
./deploy/deploy.sh
```

Kiểm tra:

```bash
pm2 status
pm2 logs my-api --lines 50
curl http://localhost:3000/health
# hoặc endpoint health của app bạn
```

---

## 9. Cài GitHub Self-hosted Runner

### 9.1. Tạo runner trên GitHub

1. Repo → **Settings → Actions → Runners**
2. **New self-hosted runner** → Linux / x64
3. Copy lệnh `config.sh` (token dùng một lần)

### 9.2. Cài trên server (user `deploy`)

```bash
mkdir -p ~/actions-runner && cd ~/actions-runner

curl -o actions-runner-linux-x64.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.327.1/actions-runner-linux-x64-2.327.1.tar.gz

tar xzf actions-runner-linux-x64.tar.gz

./config.sh --url https://github.com/<ORG>/<REPO> --token <TOKEN>
```

### 9.3. Systemd service (chạy nền)

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

Runner **Idle** trên GitHub = OK.

### 9.4. Runner cần thấy Node & PM2

Runner chạy shell non-interactive — workflow phải **load nvm** (xem mục 10). Hoặc cài Node system-wide nếu không dùng nvm.

---

## 10. Thiết lập CI/CD với GitHub Actions

Tạo `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Linux (Node + PM2)

on:
  push:
    branches:
      - dev
  workflow_dispatch:

env:
  ENV_FILE: /opt/my-node-app-secrets/.env
  NODE_VERSION: '20'

jobs:
  deploy:
    runs-on: self-hosted

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        run: |
          export NVM_DIR="$HOME/.nvm"
          [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
          nvm install ${{ env.NODE_VERSION }}
          nvm use ${{ env.NODE_VERSION }}
          node -v
          npm -v

      - name: Copy .env
        run: |
          if [[ ! -f "${{ env.ENV_FILE }}" ]]; then
            echo "::error::Missing ${{ env.ENV_FILE }}"
            exit 1
          fi
          cp "${{ env.ENV_FILE }}" .env
          chmod 600 .env

      - name: Deploy
        run: |
          export NVM_DIR="$HOME/.nvm"
          [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
          nvm use ${{ env.NODE_VERSION }}
          chmod +x deploy/deploy.sh
          ./deploy/deploy.sh
```

### Workflow đơn giản hơn (không script riêng)

Chỉ dùng khi project nhỏ; production nên dùng `deploy/deploy.sh`:

```yaml
      - name: Install, build, PM2
        run: |
          export NVM_DIR="$HOME/.nvm"
          [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
          nvm use 20
          cp /opt/my-node-app-secrets/.env .env
          npm ci
          npm run build
          pm2 reload ecosystem.config.js --update-env || pm2 start ecosystem.config.js
          pm2 save
```

### Trigger

```bash
git add .
git commit -m "feat: setup PM2 deploy pipeline"
git push origin dev
```

Theo dõi tại **GitHub → Actions**.

### Không nên làm trong workflow production

| Việc | Lý do |
|------|-------|
| `pm2 delete all` mỗi lần deploy | Mất process khác, downtime không cần thiết |
| `killall -9 node` | Giết cả runner/helper Node của GitHub Actions |
| `rm -rf node_modules` trước mỗi build | Chậm; `npm ci` đã đủ sạch |
| Commit `.env` | Lộ secret |

Dùng `pm2 reload` (zero-downtime với cluster) hoặc `pm2 restart` cho single instance.

---

## 11. Nginx reverse proxy (tùy chọn)

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
```

`/etc/nginx/conf.d/api.conf`:

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

WebSocket (Socket.IO): các header `Upgrade` / `Connection` như trên.

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## 12. Kiểm tra & giám sát

```bash
pm2 status
pm2 logs my-api
pm2 monit

# Health HTTP
curl -s http://localhost:3000/health

# Log rotate PM2
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 50M
pm2 set pm2-logrotate:retain 7
```

| Lệnh PM2 | Mô tả |
|----------|--------|
| `pm2 restart my-api` | Restart cứng |
| `pm2 reload my-api` | Reload zero-downtime (cluster) |
| `pm2 stop my-api` | Dừng |
| `pm2 delete my-api` | Xóa khỏi PM2 |
| `pm2 save` | Lưu list process cho `pm2 resurrect` |

---

## 13. Xử lý lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|------------|
| `node: command not found` trong Actions | Runner không load nvm | Thêm `source ~/.nvm/nvm.sh` trong workflow |
| `npm ci` fail | Thiếu lockfile hoặc lệch package.json | Commit `package-lock.json`, sync local |
| Build fail native module | Thiếu gcc | `sudo dnf install gcc-c++ make` |
| Port 3000 in use | App cũ chưa tắt | `pm2 list`, `ss -tlnp \| grep 3000` |
| App không lên sau reboot | Chưa `pm2 startup` | Chạy lại `pm2 startup` + `pm2 save` |
| `EACCES` npm global | Quyền thư mục | Dùng nvm, không `sudo npm install -g` |
| Workflow treo / runner chết | `killall node` | **Không dùng** killall trong workflow |
| `.env` không load | App không dùng dotenv | Nest: `@nestjs/config`; Express: `dotenv` |

### Zero-downtime với NestJS single instance

`pm2 reload` với `exec_mode: 'fork'` vẫn có vài giây downtime. Cần HA thật: `instances: 2`, `exec_mode: 'cluster'` (chỉ khi app stateless).

---

## 14. Checklist bảo mật

- [ ] Không commit `.env`, JWT secret, DB password
- [ ] `chmod 600` file `.env`
- [ ] SSH key, tắt password login (nếu được)
- [ ] Chỉ mở port 80/443 ra internet; app bind `127.0.0.1` + Nginx
- [ ] `npm audit` định kỳ; cập nhật dependency
- [ ] User `deploy` không phải root
- [ ] Branch protection nhánh production
- [ ] Giới hạn ai push được nhánh deploy

---

## 15. Phụ lục: Ubuntu/Debian

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential

# nvm + Node (user deploy)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
nvm install 20 && nvm use 20
npm install -g pm2

# ufw
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Runner, workflow, PM2 — **giống Rocky Linux**.

---

## So sánh nhanh: PM2 vs Docker

| | PM2 (tài liệu này) | Docker |
|--|-------------------|--------|
| Độ phức tạp ban đầu | Thấp hơn | Cao hơn (image, compose) |
| Cô lập môi trường | Chạy trực tiếp trên OS | Container tách biệt |
| RAM | Thường nhẹ hơn | Overhead Docker |
| Phù hợp | Node API truyền thống | Polyglot, nhiều service, CI giống prod |

---

## Tóm tắt một trang

```bash
# Server
sudo dnf install -y git gcc-c++ make
# nvm install 20, npm i -g pm2, pm2 startup
nano /opt/my-node-app-secrets/.env

# Deploy tay
git clone ... && cd my-api && cp /opt/my-node-app-secrets/.env .env && ./deploy/deploy.sh

# Runner
cd ~/actions-runner && ./config.sh ... && sudo ./svc.sh install && sudo ./svc.sh start

# CI/CD
git push origin dev   # → npm ci → build → pm2 reload
```

---

*Tài liệu này có thể copy, chia sẻ và chỉnh sửa cho project Node của bạn. Thay tên app, port, đường dẫn `.env` và `ecosystem.config.js` cho khớp codebase.*
