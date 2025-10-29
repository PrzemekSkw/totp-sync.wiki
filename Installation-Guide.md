# Installation Guide

> **Current Version:** v0.4.0-beta  
> **Breaking Change:** Not compatible with data from v0.3.0 or older. [Migration Guide →](Migration-Guide)

---

## Prerequisites

- Docker & Docker Compose
- Git
- 2GB RAM minimum
- 10GB disk space

## Method 1: Docker Compose (Recommended)

### Step 1: Clone Repository
```bash
git clone https://github.com/PrzemekSkw/totp-sync.git
cd totp-sync
```

### Step 2: Create Environment File
```bash
cp .env.example .env
```

### Step 3: Generate Secrets
```bash
# Generate JWT Secret
openssl rand -base64 32

# Generate Encryption Key
openssl rand -hex 16
```

### Step 4: Edit .env File
```bash
nano .env
```

Update these values:
```env
POSTGRES_PASSWORD=your_secure_password_here
JWT_SECRET=paste_jwt_secret_from_step3
ENCRYPTION_KEY=paste_encryption_key_from_step3
DATABASE_URL=postgresql://totp:your_secure_password_here@postgres:5432/totp
```

### Step 5: Start Application
```bash
docker compose up -d
```

### Step 6: Verify Installation

Check logs:
```bash
docker compose logs -f
```

Wait for:
```
✅ Database connected
🚀 TOTP Sync Backend running on port 3000
```

Open http://localhost:5173

## Method 2: Raspberry Pi

Same as Method 1, but building takes longer (~10-15 minutes).

**Note:** Use ethernet connection for better performance.

## Method 3: Behind Reverse Proxy

### Nginx Example
```nginx
server {
    listen 443 ssl http2;
    server_name totp.yourdomain.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://localhost:5173;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location /api {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy Example
```
totp.yourdomain.com {
    reverse_proxy localhost:5173
    reverse_proxy /api/* localhost:3000
}
```

## Updating
```bash
cd totp-sync
git pull
docker compose down
docker compose up -d --build
```

Your `.env` file is preserved.

## Uninstalling
```bash
docker compose down -v  # ⚠️ This deletes all data!
cd ..
rm -rf totp-sync
```

## Next Steps

- [User Guide](User-Guide) - Learn how to use TOTP Sync
- [Configuration](Configuration) - Advanced settings
- [Troubleshooting](Troubleshooting) - Fix common issues