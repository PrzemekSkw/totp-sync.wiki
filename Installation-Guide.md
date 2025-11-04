# Installation Guide

> **Current Version:** v0.5.0-beta  
> **Previous Version:** v0.4.0-beta (compatible, no migration needed)

---

## Prerequisites

- Docker & Docker Compose
- Git
- 2GB RAM minimum
- 10GB disk space
- **For WebAuthn:** HTTPS (production) or localhost (testing)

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

**Required variables:**
```env
# Database Configuration
POSTGRES_PASSWORD=your_secure_password_here
DATABASE_URL=postgresql://totp_user:your_secure_password_here@postgres:5432/totp_sync

# Security Keys
JWT_SECRET=paste_jwt_secret_from_step3
ENCRYPTION_KEY=paste_encryption_key_from_step3

# Database Type (choose one)
DATABASE_TYPE=postgresql  # or sqlite
```

**Optional variables (new in v0.5.0):**
```env
# WebAuthn Configuration (for passwordless login)
RP_NAME="TOTP Sync"                    # Your app name
RP_ID="localhost"                       # Your domain (no protocol/port)
ORIGIN="http://localhost:5173"         # Full URL with protocol

# For production with your domain:
# RP_ID="totp.yourdomain.com"
# ORIGIN="https://totp.yourdomain.com"

# 2FA Behavior
REQUIRE_2FA_ON_REGISTER=true           # Force 2FA during registration

# Registration Control (new in v0.5.0)
ALLOW_REGISTRATION=true                # Enable/disable new user signups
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
✅ Database tables initialized
🚀 TOTP Sync Backend running on port 3000
```

Press `Ctrl+C` to exit logs.

### Step 7: Access Application

Open http://localhost:5173

**First-time setup:**
1. Click "Sign Up"
2. Enter email and password
3. Set up 2FA (scan QR code with authenticator app)
4. Save backup codes securely
5. Login and start using TOTP Sync!

**Optional: Add WebAuthn/Passkey:**
1. After login, go to Settings
2. Click "Security Keys" tab
3. Click "Add Key"
4. Follow browser prompts (Touch ID, YubiKey, etc.)
5. Now you can login passwordless! 🎉

---

## Method 2: Raspberry Pi

Same as Method 1, but building takes longer (~10-15 minutes).

**Additional notes:**
- Use ethernet connection for better performance
- Raspberry Pi 4 (4GB RAM) recommended
- WebAuthn works great on RPi!

**Installation:**
```bash
# Same steps as Method 1
git clone https://github.com/PrzemekSkw/totp-sync.git
cd totp-sync
cp .env.example .env
nano .env  # Configure as above
docker compose up -d

# Monitor first build (takes longer)
docker compose logs -f
```

---

## Method 3: Behind Reverse Proxy (Production)

**⚠️ Important:** WebAuthn requires HTTPS in production!

### Nginx Example

**Complete configuration:**
```nginx
server {
    listen 80;
    server_name totp.yourdomain.com;
    
    # Redirect HTTP to HTTPS (required for WebAuthn)
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name totp.yourdomain.com;

    # SSL Configuration
    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;
    
    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # WebAuthn .well-known endpoint (required!)
    location /.well-known/webauthn {
        proxy_pass http://localhost:5173;
        default_type application/json;
        add_header Content-Type application/json;
        add_header Access-Control-Allow-Origin * always;
    }

    # Frontend
    location / {
        proxy_pass http://localhost:5173;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Backend API
    location /api {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Update .env for production:**
```env
RP_ID="totp.yourdomain.com"
ORIGIN="https://totp.yourdomain.com"
```

**Restart after .env changes:**
```bash
docker compose restart backend
```

### Caddy Example

**Caddyfile:**
```
totp.yourdomain.com {
    # Caddy handles HTTPS automatically! 🎉
    
    # Backend API
    handle /api/* {
        reverse_proxy localhost:3000
    }
    
    # Frontend (including .well-known)
    handle {
        reverse_proxy localhost:5173
    }
}
```

**Update .env:**
```env
RP_ID="totp.yourdomain.com"
ORIGIN="https://totp.yourdomain.com"
```

### Traefik Example

**docker-compose.yml additions:**
```yaml
services:
  web:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.totp-web.rule=Host(`totp.yourdomain.com`)"
      - "traefik.http.routers.totp-web.entrypoints=websecure"
      - "traefik.http.routers.totp-web.tls.certresolver=letsencrypt"
      - "traefik.http.services.totp-web.loadbalancer.server.port=80"

  backend:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.totp-api.rule=Host(`totp.yourdomain.com`) && PathPrefix(`/api`)"
      - "traefik.http.routers.totp-api.entrypoints=websecure"
      - "traefik.http.routers.totp-api.tls.certresolver=letsencrypt"
      - "traefik.http.services.totp-api.loadbalancer.server.port=3000"
```

**Update .env:**
```env
RP_ID="totp.yourdomain.com"
ORIGIN="https://totp.yourdomain.com"
```

---

## Database Options

### PostgreSQL (Default - Recommended for Production)

Already configured in `docker-compose.yml`.

**Advantages:**
- Multi-user support
- Better performance
- Production-ready
- ACID compliance

**Configuration:**
```env
DATABASE_TYPE=postgresql
POSTGRES_DB=totp_sync
POSTGRES_USER=totp_user
POSTGRES_PASSWORD=your_secure_password
DATABASE_URL=postgresql://totp_user:your_password@postgres:5432/totp_sync
```

### SQLite (Alternative - Personal Use)

**Advantages:**
- Zero configuration
- Single file database
- Easy backups
- Perfect for home labs

**To switch to SQLite:**

1. Edit `.env`:
```env
DATABASE_TYPE=sqlite
SQLITE_PATH=/data/totp-sync.db
```

2. Restart:
```bash
docker compose down
docker compose up -d
```

**Note:** Export your data before switching databases!

---

## Post-Installation Security

### 1. Secure Your .env File
```bash
chmod 600 .env
```

### 2. Backup Your Configuration
```bash
cp .env .env.backup
# Store .env.backup in a secure location (encrypted USB, password manager)
```

### 3. Disable Registration (After Initial Setup)

Once all authorized users are registered:
```env
ALLOW_REGISTRATION=false
```

Restart:
```bash
docker compose restart backend
```

### 4. Enable WebAuthn/Passkeys

For best security, add multiple authenticators:
- **Primary:** YubiKey or hardware key (most secure)
- **Backup:** Touch ID / Face ID / Windows Hello (convenient)
- **Backup:** Phone with biometrics (cross-device)

### 5. Setup Regular Backups

**PostgreSQL backup script:**
```bash
#!/bin/bash
# backup.sh
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/path/to/backups"

docker exec totp-sync-db pg_dump -U totp_user totp_sync | \
  gzip > "$BACKUP_DIR/totp-sync-$DATE.sql.gz"

# Keep last 7 backups
find "$BACKUP_DIR" -name "totp-sync-*.sql.gz" -mtime +7 -delete
```

Make executable and add to cron:
```bash
chmod +x backup.sh
crontab -e
# Add: 0 2 * * * /path/to/backup.sh
```

**SQLite backup script:**
```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
docker cp totp-sync-backend:/data/totp-sync.db "/path/to/backups/totp-sync-$DATE.db"
```

---

## Updating

### From v0.4.0 to v0.5.0

**No migration needed! WebAuthn is backward compatible.**

```bash
cd totp-sync
git pull
docker compose down
docker compose up -d --build
```

**Optional: Add WebAuthn configuration to .env:**
```env
RP_NAME="TOTP Sync"
RP_ID="yourdomain.com"
ORIGIN="https://yourdomain.com"
ALLOW_REGISTRATION=true
```

Your existing passwords and 2FA continue to work!

### General Update Process
```bash
# 1. Backup first!
docker exec totp-sync-db pg_dump -U totp_user totp_sync > backup.sql

# 2. Pull latest code
cd totp-sync
git pull

# 3. Rebuild and restart
docker compose down
docker compose up -d --build

# 4. Verify
docker compose logs -f
```

**Your `.env` file is preserved during updates.**

---

## Uninstalling

### Remove Application (Keep Data)
```bash
docker compose down
cd ..
rm -rf totp-sync
```

Database volumes remain. To reinstall, just clone and run `docker compose up -d`.

### Complete Removal (Delete Everything)
```bash
# ⚠️ WARNING: This deletes ALL data permanently!
docker compose down -v
cd ..
rm -rf totp-sync
```

---

## Troubleshooting

### Application Won't Start

Check logs:
```bash
docker compose logs -f
```

Common issues:
- Port 5173 or 3000 already in use
- Invalid `.env` configuration
- Docker daemon not running

### WebAuthn Not Working

1. **Check HTTPS:** WebAuthn requires HTTPS (except localhost)
   ```bash
   # Verify your .env
   grep -E "RP_ID|ORIGIN" .env
   ```

2. **Verify domain matches:**
   - `RP_ID` should be your domain without protocol
   - `ORIGIN` should include `https://`

3. **Check browser support:**
   - Chrome, Firefox, Safari, Edge (latest versions)

4. **Clear browser data:**
   ```
   Settings → Privacy → Clear browsing data → Cached images and files
   ```

### Database Connection Failed

**PostgreSQL:**
```bash
# Check if database is healthy
docker compose ps

# Restart database
docker compose restart postgres

# Check credentials match
grep -E "POSTGRES_PASSWORD|DATABASE_URL" .env
```

**SQLite:**
```bash
# Check file permissions
docker exec totp-sync-backend ls -la /data/

# Ensure volume is mounted
docker compose down -v
docker compose up -d
```

### Can't Login After Enabling 2FA

Use one of your backup codes instead of the TOTP code.

**If you lost backup codes:**
```bash
# Reset database (⚠️ deletes all data)
docker compose down -v
docker compose up -d
```

### Performance Issues

**Raspberry Pi:**
- Use ethernet instead of WiFi
- Ensure adequate cooling
- Use SD card with good write speeds

**General:**
```bash
# Check resource usage
docker stats

# Restart if needed
docker compose restart
```

---

## Next Steps

- 📚 [[Configuration Guide](https://claude.ai/chat/Configuration)](Configuration) - Advanced settings
- 👤 [[User Guide](https://claude.ai/chat/User-Guide)](User-Guide) - How to use TOTP Sync
- 🔒 [[Security Guide](https://claude.ai/chat/SECURITY)](SECURITY) - Best practices
- 🐛 [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) - Fix common issues
- 💬 [[GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)](https://github.com/PrzemekSkw/totp-sync/discussions) - Ask questions

---

## Support

Need help?

- 📖 Check the [[documentation](https://github.com/PrzemekSkw/totp-sync)](https://github.com/PrzemekSkw/totp-sync)
- 💬 Ask in [[GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)](https://github.com/PrzemekSkw/totp-sync/discussions)
- 🐛 Report bugs in [[GitHub Issues](https://github.com/PrzemekSkw/totp-sync/issues)](https://github.com/PrzemekSkw/totp-sync/issues)
- ⭐ Star the project if you find it useful!

---

**Happy TOTPing!** 🔐