# Hướng dẫn deploy project lên Linux bằng Docker + CI/CD (GitHub Actions)

> **Tài liệu công khai** — áp dụng cho backend Java (Spring Boot), Go, Python, Node… miễn là project có `Dockerfile` và `docker-compose.yml`.  
> Hệ điều hành ví dụ: **Rocky Linux / AlmaLinux / CentOS Stream** (RHEL-based). Ubuntu/Debian có ghi chú riêng ở cuối.

---

## Mục lục

1. [Luồng hoạt động](#1-luồng-hoạt-động)
2. [Yêu cầu](#2-yêu-cầu)
3. [Chuẩn bị server Linux](#3-chuẩn-bị-server-linux)
4. [Cài Docker & Docker Compose](#4-cài-docker--docker-compose)
5. [Cấu trúc project khuyến nghị](#5-cấu-trúc-project-khuyến-nghị)
6. [Viết Dockerfile & docker-compose](#6-viết-dockerfile--docker-compose)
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
    H[deploy.sh]
    I[docker compose build]
    J[docker compose up -d]
    K[Container đang chạy]
  end

  A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K
```

**Tóm tắt:** Mỗi lần push code lên nhánh deploy (`dev`, `main`…), GitHub kích hoạt workflow → Runner trên server pull code mới → build image → restart container. Không cần SSH thủ công mỗi lần release.

---

## 2. Yêu cầu

### Phần cứng server (tối thiểu)

| Mục | Khuyến nghị |
|-----|-------------|
| CPU | 2 vCPU |
| RAM | 4 GB (build Docker cần RAM; 2 GB có thể chật) |
| Disk | 20 GB+ SSD |
| OS | Rocky Linux 8/9, AlmaLinux, Ubuntu 22.04+ |

### Phần mềm

| Công cụ | Mục đích |
|---------|----------|
| Git | Clone / checkout code |
| Docker Engine | Chạy container |
| Docker Compose plugin | Orchestrate multi-service |
| curl | Healthcheck, tải runner |
| GitHub account | Repo + Actions |

### Kiến thức cơ bản

- Biết SSH vào server
- Biết `git clone`, `git push`
- Hiểu file `.env` chứa secret, **không commit lên Git**

---

## 3. Chuẩn bị server Linux

### 3.1. SSH vào server

```bash
ssh deploy@<IP_SERVER>
```

Khuyến nghị tạo user riêng (không dùng root cho app):

```bash
# Chạy bằng root hoặc sudo
sudo useradd -m -s /bin/bash deploy
sudo passwd deploy
sudo usermod -aG wheel deploy   # Rocky: quyền sudo
```

### 3.2. Cập nhật hệ thống

**Rocky / Alma / CentOS:**

```bash
sudo dnf update -y
sudo dnf install -y git curl tar vim policycoreutils-python-utils
```

### 3.3. Cấu hình firewall

**firewalld (Rocky mặc định):**

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --permanent --add-port=8080/tcp   # đổi theo app
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 3.4. Tạo thư mục ứng dụng & secrets

```bash
sudo mkdir -p /opt/my-app
sudo mkdir -p /opt/my-app-secrets
sudo chown -R deploy:deploy /opt/my-app /opt/my-app-secrets
```

File `.env` production nên đặt tại `/opt/my-app-secrets/.env` (ngoài repo).

### 3.5. Swap (nếu RAM thấp)

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

## 4. Cài Docker & Docker Compose

### Rocky Linux / AlmaLinux

```bash
sudo dnf remove -y docker docker-client docker-common docker-latest \
  docker-latest-logrotate docker-logrotate docker-engine podman runc 2>/dev/null || true

sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker
docker --version
docker compose version
```

### Cho user deploy chạy Docker không cần sudo

```bash
sudo usermod -aG docker deploy
```

**Đăng xuất SSH và đăng nhập lại**, rồi kiểm tra:

```bash
docker run --rm hello-world
```

---

## 5. Cấu trúc project khuyến nghị

```
my-backend/
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD
├── deploy/
│   └── deploy.sh               # Script deploy chính
├── docker/
│   └── docker-entrypoint.sh    # (tùy chọn)
├── src/                        # Source code
├── Dockerfile
├── docker-compose.yml
├── .env.example                # Mẫu biến môi trường — commit được
├── .gitignore                  # Phải có .env
└── README.md
```

**Quy tắc vàng:**

- `.env.example` → commit (không có secret thật)
- `.env` → **không bao giờ commit**
- Secret trên server → `/opt/my-app-secrets/.env`

---

## 6. Viết Dockerfile & docker-compose

### 6.1. Dockerfile mẫu (Spring Boot / Java)

```dockerfile
# syntax=docker/dockerfile:1

FROM maven:3.9-eclipse-temurin-17-alpine AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -q -DskipTests package

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN apk add --no-cache tzdata curl
COPY --from=builder /build/target/*.jar app.jar
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD curl -sf http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 6.2. Dockerfile mẫu (Node — nếu build trong Docker)

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

### 6.3. docker-compose.yml mẫu

```yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    image: my-app-api:latest
    container_name: my-app-api
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "${APP_HTTP_PORT:-8080}:8080"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "5"
```

`extra_hosts` giúp container gọi service trên host (MySQL, Redis, RabbitMQ chạy localhost).

### 6.4. .env.example mẫu

```env
APP_HTTP_PORT=8080
DB_HOST=host.docker.internal
DB_PORT=3306
DB_USERNAME=app_user
DB_PASSWORD=change_me
DB_DATABASE=my_app
REDIS_URL=redis://host.docker.internal:6379
```

---

## 7. Script deploy thủ công

Tạo `deploy/deploy.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/.." && pwd)"
cd "$ROOT_DIR"

echo "==> Deploy: $ROOT_DIR"

if [[ ! -f .env ]]; then
  echo "ERROR: Thiếu file .env"
  exit 1
fi

echo "==> Build image..."
docker compose build

echo "==> Start container..."
docker compose up -d --remove-orphans

echo "==> Đợi healthcheck..."
for i in $(seq 1 24); do
  if curl -sf "http://localhost:${APP_HTTP_PORT:-8080}/actuator/health" &>/dev/null \
     || curl -sf "http://localhost:${APP_HTTP_PORT:-8080}/health" &>/dev/null; then
    echo "==> OK"
    docker compose ps
    exit 0
  fi
  sleep 5
done

echo "WARN: Healthcheck chưa pass"
docker compose logs --tail=80
exit 1
```

```bash
chmod +x deploy/deploy.sh
```

---

## 8. Deploy tay lần đầu (bắt buộc test trước CI/CD)

**Luôn deploy thủ công thành công trước khi bật CI/CD.**

```bash
cd ~
git clone git@github.com:<ORG>/<REPO>.git my-app
cd my-app
git checkout dev

cp /opt/my-app-secrets/.env .env
chmod 600 .env

chmod +x deploy/deploy.sh
./deploy/deploy.sh
```

Kiểm tra:

```bash
docker ps
curl http://localhost:8080/actuator/health
```

---

## 9. Cài GitHub Self-hosted Runner

### 9.1. Tạo runner trên GitHub

1. Vào repo → **Settings → Actions → Runners**
2. **New self-hosted runner**
3. Chọn **Linux / x64**
4. Copy các lệnh hiển thị (có token một lần, hết hạn ~1 giờ)

### 9.2. Cài trên server

```bash
mkdir -p ~/actions-runner && cd ~/actions-runner

# Tải runner — LUÔN lấy version mới nhất từ trang GitHub
curl -o actions-runner-linux-x64.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.327.1/actions-runner-linux-x64-2.327.1.tar.gz

tar xzf actions-runner-linux-x64.tar.gz

./config.sh --url https://github.com/<ORG>/<REPO> --token <TOKEN>
```

Khi được hỏi: tên runner → Enter; labels → Enter hoặc `linux,docker`.

### 9.3. Chạy runner như systemd (không tắt khi đóng SSH)

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

Trên GitHub, runner hiển thị **Idle** (xanh) = thành công.

### 9.4. User runner phải dùng được Docker

Runner thường chạy dưới user đã cài (ví dụ `deploy`). User đó phải thuộc nhóm `docker` (xem mục 4).

---

## 10. Thiết lập CI/CD với GitHub Actions

Tạo `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Linux (Docker)

on:
  push:
    branches:
      - dev
  workflow_dispatch:

env:
  ENV_FILE: /opt/my-app-secrets/.env

jobs:
  deploy:
    runs-on: self-hosted

    steps:
      - name: Checkout
        uses: actions/checkout@v4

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
          chmod +x deploy/deploy.sh
          ./deploy/deploy.sh
```

### Trigger deploy

```bash
git add .
git commit -m "feat: setup docker deploy pipeline"
git push origin dev
```

Vào **GitHub → Actions** xem log từng bước.

### Workflow nâng cao (tùy chọn)

| Tính năng | Cách làm |
|-----------|----------|
| Deploy nhánh `main` production | Thêm branch + `ENV_FILE` khác |
| Build với `--no-cache` | Tham số trong `deploy.sh` |
| Chạy test trước deploy | Thêm job `test` chạy trên `ubuntu-latest`, job `deploy` `needs: test` |
| Thông báo Slack/Telegram | Step cuối gọi webhook |

---

## 11. Nginx reverse proxy (tùy chọn)

Khi muốn domain `api.example.com` → container port 8080:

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
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo nginx -t
sudo systemctl reload nginx
```

SSL: dùng **Certbot** hoặc certificate từ cloud provider.

---

## 12. Kiểm tra & giám sát

```bash
# Container
docker ps
docker compose logs -f --tail=100

# Health
curl -s http://localhost:8080/actuator/health

# Tài nguyên
docker stats --no-stream
df -h
free -h
```

**Log rotation:** đã cấu hình trong `docker-compose.yml` (`max-size`, `max-file`).

**Backup:** backup định kỳ `/opt/my-app-secrets/.env` và database — không chỉ backup code.

---

## 13. Xử lý lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|------------|
| `permission denied` docker | User chưa trong nhóm docker | `sudo usermod -aG docker $USER`, login lại |
| Build fail OOM | Hết RAM | Tăng RAM hoặc bật swap |
| `port is already allocated` | Port bị chiếm | `sudo ss -tlnp \| grep 8080`, dừng process cũ |
| Container restart loop | Sai DB/Redis URL | `docker logs <container>` |
| Runner offline | Service tắt | `sudo ./svc.sh start` |
| Workflow OK nhưng app cũ | Cache image | `./deploy.sh` với `--no-cache` hoặc `docker compose build --no-cache` |
| Không kết nối DB từ container | `localhost` trong .env | Dùng `host.docker.internal` hoặc IP host |

---

## 14. Checklist bảo mật

- [ ] Không commit `.env`, API key, private key
- [ ] `chmod 600` file `.env` trên server
- [ ] SSH key thay vì password; tắt root login (tùy policy)
- [ ] Firewall chỉ mở port cần thiết
- [ ] User chạy app/runner không phải root
- [ ] Cập nhật OS và Docker định kỳ
- [ ] Branch protection cho `main` / `production`
- [ ] Rotate secret khi có người rời team

---

## 15. Phụ lục: Ubuntu/Debian

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl tar

# Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER

# Firewall (ufw)
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Phần còn lại (Dockerfile, compose, runner, workflow) **giống hệt** Rocky Linux.

---

## Tóm tắt một trang

```bash
# Server
sudo dnf install -y docker-ce docker-compose-plugin git
sudo usermod -aG docker deploy
nano /opt/my-app-secrets/.env

# Deploy tay
git clone ... && cd my-app && cp /opt/my-app-secrets/.env .env && ./deploy/deploy.sh

# Runner
cd ~/actions-runner && ./config.sh ... && sudo ./svc.sh install && sudo ./svc.sh start

# CI/CD
git push origin dev   # → GitHub Actions → docker compose up -d
```

---

*Tài liệu này có thể copy, chia sẻ và chỉnh sửa cho project của bạn. Thay `<ORG>`, `<REPO>`, port và đường dẫn `.env` cho phù hợp.*
