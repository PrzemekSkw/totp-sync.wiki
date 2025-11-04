<html><head></head><body><h1>Configuration</h1>
<p>All configuration is done via environment variables in the <code>.env</code> file.</p>
<h2>Environment Variables</h2>
<h3>Database</h3>

Variable | Description | Default | Required
-- | -- | -- | --
DATABASE_TYPE | Database backend | postgresql | Yes
SQLITE_PATH | SQLite database file path | /data/totp-sync.db | If using SQLite
POSTGRES_DB | PostgreSQL database name | totp_sync | If using PostgreSQL
POSTGRES_USER | PostgreSQL user | totp_user | If using PostgreSQL
POSTGRES_PASSWORD | PostgreSQL password | - | If using PostgreSQL
DATABASE_URL | Full PostgreSQL connection string | - | If using PostgreSQL


<p><strong>Note:</strong> Frontend variables are set at build time, not runtime.</p>
<p>To change frontend API URL:</p>
<ol>
<li>Edit <code>web/.env</code> (not root <code>.env</code>)</li>
<li>Rebuild: <code>docker compose up -d --build web</code></li>
</ol>
<hr>
<h2>Security Best Practices</h2>
<h3>1. Strong Secrets</h3>
<p><strong>Generate secure secrets:</strong></p>
<pre><code class="language-bash"># JWT Secret (32+ characters)
openssl rand -base64 32

# Encryption Key (exactly 32 hex characters)
openssl rand -hex 16

# Database Password (24+ characters)
openssl rand -base64 24
</code></pre>
<p><strong>Example strong .env:</strong></p>
<pre><code class="language-env">POSTGRES_PASSWORD=$(openssl rand -base64 24)
JWT_SECRET=$(openssl rand -base64 32)
ENCRYPTION_KEY=$(openssl rand -hex 16)
</code></pre>
<h3>2. File Permissions</h3>
<pre><code class="language-bash"># Restrict .env access
chmod 600 .env

# Verify
ls -la .env
# Should show: -rw------- (owner read/write only)
</code></pre>
<h3>3. Firewall Rules</h3>
<p><strong>Local network only:</strong></p>
<pre><code class="language-bash">sudo ufw default deny incoming
sudo ufw allow from 192.168.1.0/24 to any port 5173
sudo ufw allow from 192.168.1.0/24 to any port 3000
sudo ufw enable
</code></pre>
<p><strong>Public with reverse proxy:</strong></p>
<pre><code class="language-bash">sudo ufw default deny incoming
sudo ufw allow 443/tcp  # HTTPS only
sudo ufw allow 22/tcp   # SSH (optional)
sudo ufw enable
</code></pre>
<h3>4. HTTPS Configuration</h3>
<p><strong>Always use HTTPS in production for:</strong></p>
<ul>
<li>Encrypted communication</li>
<li>WebAuthn compliance</li>
<li>Cookie security</li>
<li>General best practices</li>
</ul>
<p><strong>Nginx HTTPS example:</strong></p>
<pre><code class="language-nginx">server {
    listen 443 ssl http2;
    server_name totp.yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/totp.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/totp.yourdomain.com/privkey.pem;
    
    # Modern SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
}
</code></pre>
<h3>5. Backup .env Safely</h3>
<pre><code class="language-bash"># Backup secrets
cp .env .env.backup

# Encrypt backup
gpg --symmetric --cipher-algo AES256 .env.backup

# Store encrypted file safely (USB drive, password manager)
# Delete unencrypted backup
shred -u .env.backup
</code></pre>
<h3>6. Regular Updates</h3>
<pre><code class="language-bash"># Check for updates weekly
cd totp-sync
git fetch
git log HEAD..origin/main --oneline

# Update if available
git pull
docker compose down
docker compose up -d --build
</code></pre>
<h3>7. Monitor Logs</h3>
<pre><code class="language-bash"># Watch for errors
docker compose logs -f backend | grep -i error

# Watch for failed logins
docker compose logs -f backend | grep -i "invalid\|fail"

# Monitor WebAuthn usage
docker compose logs -f backend | grep "WebAuthn"
</code></pre>
<hr>
<h2>Advanced Configuration</h2>
<h3>Custom Ports</h3>
<p>Edit <code>docker-compose.yml</code>:</p>
<pre><code class="language-yaml">services:
  web:
    ports:
      - "8080:80"  # Change frontend port to 8080
  
  backend:
    ports:
      - "4000:3000"  # Change backend port to 4000
    environment:
      PORT: "4000"
</code></pre>
<p><strong>Don't forget to update:</strong></p>
<ul>
<li>Firewall rules</li>
<li>Reverse proxy config</li>
<li>WebAuthn ORIGIN if changed</li>
</ul>
<h3>External Database</h3>
<p>Remove <code>postgres</code> service from <code>docker-compose.yml</code> and configure:</p>
<pre><code class="language-env">DATABASE_TYPE=postgresql
DATABASE_URL=postgresql://user:pass@external-db.com:5432/totp_sync
</code></pre>
<p><strong>For external PostgreSQL:</strong></p>
<ol>
<li>Create database and user on external server</li>
<li>Grant permissions: <code>GRANT ALL PRIVILEGES ON DATABASE totp_sync TO totp_user;</code></li>
<li>Update DATABASE_URL</li>
<li>Remove <code>postgres</code> service from docker-compose.yml</li>
<li>Restart: <code>docker compose up -d</code></li>
</ol>
<h3>Multiple Instances</h3>
<p><strong>Same server, different ports:</strong></p>
<pre><code class="language-bash"># Instance 1
cd totp-sync-prod
cp .env.example .env
# Edit .env with unique ports and secrets
docker compose up -d

# Instance 2
cd totp-sync-dev
cp .env.example .env
# Edit .env with different ports and secrets
docker compose -f docker-compose.yml -p totp-dev up -d
</code></pre>
<p><strong>Different WebAuthn configs:</strong></p>
<pre><code class="language-env"># Production instance
RP_ID="totp.yourdomain.com"
ORIGIN="https://totp.yourdomain.com"

# Development instance  
RP_ID="dev.yourdomain.com"
ORIGIN="https://dev.yourdomain.com"
</code></pre>
<h3>Read-Only Deployment</h3>
<p>For extra security, make configuration read-only:</p>
<pre><code class="language-bash"># After configuration
chmod 400 .env
chmod 400 docker-compose.yml

# Verify
ls -la .env docker-compose.yml
# Should show: -r-------- (read-only)
</code></pre>
<p><strong>Note:</strong> You'll need to restore write permissions to edit:</p>
<pre><code class="language-bash">chmod 600 .env  # To edit
# Make changes
chmod 400 .env  # Back to read-only
</code></pre>
<hr>
<h2>Environment Variables Reference</h2>
<h3>Complete Example .env</h3>
<pre><code class="language-env"># Database Configuration
DATABASE_TYPE=postgresql
POSTGRES_DB=totp_sync
POSTGRES_USER=totp_user
POSTGRES_PASSWORD=your_secure_password_here
DATABASE_URL=postgresql://totp_user:your_secure_password_here@postgres:5432/totp_sync

# Or for SQLite:
# DATABASE_TYPE=sqlite
# SQLITE_PATH=/data/totp-sync.db

# Security
JWT_SECRET=your_jwt_secret_from_openssl_rand
ENCRYPTION_KEY=your_encryption_key_from_openssl_rand

# WebAuthn (v0.5.0+)
RP_NAME="TOTP Sync"
RP_ID="yourdomain.com"
ORIGIN="https://yourdomain.com"

# Authentication
REQUIRE_2FA_ON_REGISTER=true
ALLOW_REGISTRATION=false

# Application
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
</code></pre>
<hr>
<h2>Configuration Checklist</h2>
<p>Before deployment:</p>
<ul>
<li>[ ] Generated unique <code>JWT_SECRET</code></li>
<li>[ ] Generated unique <code>ENCRYPTION_KEY</code></li>
<li>[ ] Set strong <code>POSTGRES_PASSWORD</code></li>
<li>[ ] Configured WebAuthn (<code>RP_ID</code>, <code>ORIGIN</code>)</li>
<li>[ ] Decided on <code>ALLOW_REGISTRATION</code> setting</li>
<li>[ ] Decided on <code>REQUIRE_2FA_ON_REGISTER</code> setting</li>
<li>[ ] Set appropriate <code>DATABASE_TYPE</code></li>
<li>[ ] Backed up <code>.env</code> file securely</li>
<li>[ ] Set correct file permissions (<code>chmod 600 .env</code>)</li>
<li>[ ] Configured HTTPS (production)</li>
<li>[ ] Tested configuration with <code>docker compose config</code></li>
</ul>
<p>After deployment:</p>
<ul>
<li>[ ] Verified logs for errors</li>
<li>[ ] Tested login</li>
<li>[ ] Tested WebAuthn registration</li>
<li>[ ] Tested 2FA setup</li>
<li>[ ] Created backup of database</li>
<li>[ ] Documented credentials securely</li>
<li>[ ] Set up monitoring/alerts</li>
</ul>
<hr>
<h2>Troubleshooting Configuration</h2>
<h3>Check Configuration Syntax</h3>
<pre><code class="language-bash"># Validate docker-compose.yml
docker compose config

# Show resolved configuration
docker compose config --resolve-image-digests
</code></pre>
<h3>Verify Environment Variables</h3>
<pre><code class="language-bash"># Show all environment variables in backend
docker compose exec backend env | grep -E "JWT|ENCRYPTION|RP_"

# Check database configuration
docker compose exec backend env | grep -E "DATABASE|POSTGRES"
</code></pre>
<h3>Test Database Connection</h3>
<pre><code class="language-bash"># PostgreSQL
docker compose exec postgres psql -U totp_user -d totp_sync -c "SELECT version();"

# SQLite
docker compose exec backend ls -la /data/
</code></pre>
<h3>Debug WebAuthn Issues</h3>
<pre><code class="language-bash"># Check WebAuthn configuration
docker compose logs backend | grep -i "webauthn\|rp_id\|origin"

# Verify .well-known file
curl http://localhost:5173/.well-known/webauthn
</code></pre>
<hr>
<h2>See Also</h2>
<ul>
<li><a href="https://claude.ai/chat/INSTALLATION.md">Installation Guide</a> - Setup instructions</li>
<li><a href="https://claude.ai/chat/SECURITY.md">Security Guide</a> - Security best practices</li>
<li><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a> - Fix common issues</li>
<li><a href="https://claude.ai/chat/User-Guide">User Guide</a> - How to use TOTP Sync</li>
</ul></body></html># Configuration

All configuration is done via environment variables in the `.env` file.

## Environment Variables

### Database

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `DATABASE_TYPE` | Database backend | `postgresql` | Yes |
| `SQLITE_PATH` | SQLite database file path | `/data/totp-sync.db` | If using SQLite |
| `POSTGRES_DB` | PostgreSQL database name | `totp_sync` | If using PostgreSQL |
| `POSTGRES_USER` | PostgreSQL user | `totp_user` | If using PostgreSQL |
| `POSTGRES_PASSWORD` | PostgreSQL password | - | If using PostgreSQL |
| `DATABASE_URL` | Full PostgreSQL connection string | - | If using PostgreSQL |

Example:
```env
DATABASE_TYPE=postgresql
POSTGRES_DB=totp_sync
POSTGRES_USER=totp_user
POSTGRES_PASSWORD=my_secure_password
DATABASE_URL=postgresql://totp_user:my_secure_password@postgres:5432/totp_sync
```

## 🔄 Switching Between Databases

TOTP Sync supports two database backends (as of v0.4.0).

### PostgreSQL (Default - Recommended for Production)

**Best for:**
- Multi-user deployments
- High availability requirements
- Production environments
- Concurrent access

**Configuration:**
```env
DATABASE_TYPE=postgresql
POSTGRES_DB=totp_sync
POSTGRES_USER=totp_user
POSTGRES_PASSWORD=your_secure_password
DATABASE_URL=postgresql://totp_user:your_password@postgres:5432/totp_sync
```

### SQLite (Lightweight - Great for Personal Use)

**Best for:**
- Single-user setups
- Home labs and testing
- Low resource environments
- Simple deployments

**Configuration:**
```env
DATABASE_TYPE=sqlite
SQLITE_PATH=/data/totp-sync.db
```

### How to Switch

1. **Edit `.env` file:**
```bash
nano .env
```

2. **Change `DATABASE_TYPE`:**
```env
# For SQLite
DATABASE_TYPE=sqlite

# OR for PostgreSQL
DATABASE_TYPE=postgresql
```

3. **Restart backend:**
```bash
docker compose restart backend
```

4. **Verify in logs:**
```bash
docker compose logs backend | grep "Using"
```

You should see either:
- `📊 Using SQLITE database`
- `📊 Using POSTGRESQL database`

### ⚠️ Important Notes

- **Data is NOT migrated automatically** between databases
- Export your entries before switching databases
- Re-import after switching to new database
- Both databases use the same encryption (AES-256-GCM)

### When to Use Each

| Feature | SQLite | PostgreSQL |
|---------|--------|------------|
| Setup complexity | ⭐ Very easy | ⭐⭐⭐ Moderate |
| Performance (1 user) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Performance (10+ users) | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| Backup | ⭐⭐⭐⭐⭐ Copy file | ⭐⭐⭐ pg_dump |
| Concurrent access | ⭐⭐ Limited | ⭐⭐⭐⭐⭐ Full |
| Resource usage | ⭐⭐⭐⭐⭐ Minimal | ⭐⭐⭐ Moderate |
| Production ready | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

**Recommendation:**
- Personal use → SQLite
- Family/team use → PostgreSQL

---

### Backend Security

| Variable | Description | How to Generate | Required |
|----------|-------------|-----------------|----------|
| `JWT_SECRET` | JWT token signing key | `openssl rand -base64 32` | Yes |
| `ENCRYPTION_KEY` | TOTP secrets encryption | `openssl rand -hex 16` | Yes |

**⚠️ CRITICAL:** 
- Never reuse secrets across installations
- Changing `ENCRYPTION_KEY` breaks existing accounts
- Keep secrets secure and backed up

Example:
```env
JWT_SECRET=1NRBJQja1Q1qjOw7LRXu2hDvm74HA5GbRWJ3yaL9GqM=
ENCRYPTION_KEY=91797e61a84e73c9dd5f78161f568ae4
```

---

### WebAuthn Configuration (v0.5.0+)

**For passwordless authentication with security keys and biometrics.**

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `RP_NAME` | Relying Party name (your app name) | `"TOTP Sync"` | No |
| `RP_ID` | Relying Party ID (your domain, no protocol) | `"localhost"` | No |
| `ORIGIN` | Full origin URL (with protocol) | `"http://localhost:5173"` | No |

**Local Development:**
```env
RP_NAME="TOTP Sync"
RP_ID="localhost"
ORIGIN="http://localhost:5173"
```

**Production Deployment:**
```env
RP_NAME="TOTP Sync"
RP_ID="totp.yourdomain.com"
ORIGIN="https://totp.yourdomain.com"
```

**⚠️ CRITICAL WebAuthn Rules:**

1. **RP_ID must match your domain:**
   - ✅ Correct: `RP_ID="totp.yourdomain.com"`
   - ❌ Wrong: `RP_ID="https://totp.yourdomain.com"` (no protocol!)
   - ❌ Wrong: `RP_ID="totp.yourdomain.com:443"` (no port!)
   - ❌ Wrong: `RP_ID="yourdomain.com"` (must match exactly)

2. **ORIGIN must include protocol:**
   - ✅ Correct: `ORIGIN="https://totp.yourdomain.com"`
   - ❌ Wrong: `ORIGIN="totp.yourdomain.com"` (missing https://)

3. **HTTPS is required in production:**
   - ✅ Localhost: `http://localhost:5173` (HTTP allowed)
   - ✅ Production: `https://yourdomain.com` (HTTPS required)
   - ❌ Production with HTTP will NOT work

4. **Subdomain rules:**
   - If using subdomain: `RP_ID="totp.example.com"`
   - Cannot use parent domain credentials on subdomain
   - Each subdomain needs separate credentials

**Testing WebAuthn:**
```bash
# Check configuration
docker compose logs backend | grep "WebAuthn"

# Test registration
curl -X POST http://localhost:3000/api/auth/webauthn/register-options \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

**Common WebAuthn Scenarios:**

| Scenario | RP_ID | ORIGIN |
|----------|-------|--------|
| Localhost development | `localhost` | `http://localhost:5173` |
| Production (domain) | `example.com` | `https://example.com` |
| Production (subdomain) | `totp.example.com` | `https://totp.example.com` |
| Raspberry Pi (local network) | `192.168.1.100` | `http://192.168.1.100:5173` |

---

### Authentication & Authorization

| Variable | Description | Values | Default | Version |
|----------|-------------|--------|---------|---------|
| `REQUIRE_2FA_ON_REGISTER` | Force 2FA setup during registration | `true`/`false` | `true` | v0.3.0+ |
| `ALLOW_REGISTRATION` | Enable/disable new user signups | `true`/`false` | `true` | v0.5.0+ |

**Example configurations:**

**Open registration with mandatory 2FA:**
```env
ALLOW_REGISTRATION=true
REQUIRE_2FA_ON_REGISTER=true
```

**Closed deployment (invite-only):**
```env
ALLOW_REGISTRATION=false
REQUIRE_2FA_ON_REGISTER=true
```

**Open registration, optional 2FA:**
```env
ALLOW_REGISTRATION=true
REQUIRE_2FA_ON_REGISTER=false
```

**Use cases:**

| Scenario | ALLOW_REGISTRATION | REQUIRE_2FA_ON_REGISTER |
|----------|-------------------|------------------------|
| Personal use | `false` | `true` |
| Family deployment | `false` | `true` |
| Small team | `true` → `false` after setup | `true` |
| Public instance | `true` | `true` |
| Testing | `true` | `false` |

**Best practice:** 
- Set `ALLOW_REGISTRATION=false` after all authorized users are registered
- Always use `REQUIRE_2FA_ON_REGISTER=true` for better security

---

### Application Settings

| Variable | Description | Values | Default |
|----------|-------------|--------|---------|
| `NODE_ENV` | Environment mode | `production`/`development` | `production` |
| `PORT` | Backend port | any number | `3000` |
| `LOG_LEVEL` | Logging verbosity | `error`/`warn`/`info`/`debug` | `info` |

Example:
```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
```

---

### Frontend

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | API endpoint | `/api` |

**Note:** Frontend variables are set at build time, not runtime.

To change frontend API URL:
1. Edit `web/.env` (not root `.env`)
2. Rebuild: `docker compose up -d --build web`

---

## Security Best Practices

### 1. Strong Secrets

**Generate secure secrets:**
```bash
# JWT Secret (32+ characters)
openssl rand -base64 32

# Encryption Key (exactly 32 hex characters)
openssl rand -hex 16

# Database Password (24+ characters)
openssl rand -base64 24
```

**Example strong .env:**
```env
POSTGRES_PASSWORD=$(openssl rand -base64 24)
JWT_SECRET=$(openssl rand -base64 32)
ENCRYPTION_KEY=$(openssl rand -hex 16)
```

### 2. File Permissions

```bash
# Restrict .env access
chmod 600 .env

# Verify
ls -la .env
# Should show: -rw------- (owner read/write only)
```

### 3. Firewall Rules

**Local network only:**
```bash
sudo ufw default deny incoming
sudo ufw allow from 192.168.1.0/24 to any port 5173
sudo ufw allow from 192.168.1.0/24 to any port 3000
sudo ufw enable
```

**Public with reverse proxy:**
```bash
sudo ufw default deny incoming
sudo ufw allow 443/tcp  # HTTPS only
sudo ufw allow 22/tcp   # SSH (optional)
sudo ufw enable
```

### 4. HTTPS Configuration

**Always use HTTPS in production for:**
- Encrypted communication
- WebAuthn compliance
- Cookie security
- General best practices

**Nginx HTTPS example:**
```nginx
server {
    listen 443 ssl http2;
    server_name totp.yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/totp.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/totp.yourdomain.com/privkey.pem;
    
    # Modern SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
}
```

### 5. Backup .env Safely

```bash
# Backup secrets
cp .env .env.backup

# Encrypt backup
gpg --symmetric --cipher-algo AES256 .env.backup

# Store encrypted file safely (USB drive, password manager)
# Delete unencrypted backup
shred -u .env.backup
```

### 6. Regular Updates

```bash
# Check for updates weekly
cd totp-sync
git fetch
git log HEAD..origin/main --oneline

# Update if available
git pull
docker compose down
docker compose up -d --build
```

### 7. Monitor Logs

```bash
# Watch for errors
docker compose logs -f backend | grep -i error

# Watch for failed logins
docker compose logs -f backend | grep -i "invalid\|fail"

# Monitor WebAuthn usage
docker compose logs -f backend | grep "WebAuthn"
```

---

## Advanced Configuration

### Custom Ports

Edit `docker-compose.yml`:
```yaml
services:
  web:
    ports:
      - "8080:80"  # Change frontend port to 8080
  
  backend:
    ports:
      - "4000:3000"  # Change backend port to 4000
    environment:
      PORT: "4000"
```

**Don't forget to update:**
- Firewall rules
- Reverse proxy config
- WebAuthn ORIGIN if changed

### External Database

Remove `postgres` service from `docker-compose.yml` and configure:

```env
DATABASE_TYPE=postgresql
DATABASE_URL=postgresql://user:pass@external-db.com:5432/totp_sync
```

**For external PostgreSQL:**
1. Create database and user on external server
2. Grant permissions: `GRANT ALL PRIVILEGES ON DATABASE totp_sync TO totp_user;`
3. Update DATABASE_URL
4. Remove `postgres` service from docker-compose.yml
5. Restart: `docker compose up -d`

### Multiple Instances

**Same server, different ports:**
```bash
# Instance 1
cd totp-sync-prod
cp .env.example .env
# Edit .env with unique ports and secrets
docker compose up -d

# Instance 2
cd totp-sync-dev
cp .env.example .env
# Edit .env with different ports and secrets
docker compose -f docker-compose.yml -p totp-dev up -d
```

**Different WebAuthn configs:**
```env
# Production instance
RP_ID="totp.yourdomain.com"
ORIGIN="https://totp.yourdomain.com"

# Development instance  
RP_ID="dev.yourdomain.com"
ORIGIN="https://dev.yourdomain.com"
```

### Read-Only Deployment

For extra security, make configuration read-only:

```bash
# After configuration
chmod 400 .env
chmod 400 docker-compose.yml

# Verify
ls -la .env docker-compose.yml
# Should show: -r-------- (read-only)
```

**Note:** You'll need to restore write permissions to edit:
```bash
chmod 600 .env  # To edit
# Make changes
chmod 400 .env  # Back to read-only
```

---

## Environment Variables Reference

### Complete Example .env

```env
# Database Configuration
DATABASE_TYPE=postgresql
POSTGRES_DB=totp_sync
POSTGRES_USER=totp_user
POSTGRES_PASSWORD=your_secure_password_here
DATABASE_URL=postgresql://totp_user:your_secure_password_here@postgres:5432/totp_sync

# Or for SQLite:
# DATABASE_TYPE=sqlite
# SQLITE_PATH=/data/totp-sync.db

# Security
JWT_SECRET=your_jwt_secret_from_openssl_rand
ENCRYPTION_KEY=your_encryption_key_from_openssl_rand

# WebAuthn (v0.5.0+)
RP_NAME="TOTP Sync"
RP_ID="yourdomain.com"
ORIGIN="https://yourdomain.com"

# Authentication
REQUIRE_2FA_ON_REGISTER=true
ALLOW_REGISTRATION=false

# Application
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
```

---

## Configuration Checklist

Before deployment:
- [ ] Generated unique `JWT_SECRET`
- [ ] Generated unique `ENCRYPTION_KEY`
- [ ] Set strong `POSTGRES_PASSWORD`
- [ ] Configured WebAuthn (`RP_ID`, `ORIGIN`)
- [ ] Decided on `ALLOW_REGISTRATION` setting
- [ ] Decided on `REQUIRE_2FA_ON_REGISTER` setting
- [ ] Set appropriate `DATABASE_TYPE`
- [ ] Backed up `.env` file securely
- [ ] Set correct file permissions (`chmod 600 .env`)
- [ ] Configured HTTPS (production)
- [ ] Tested configuration with `docker compose config`

After deployment:
- [ ] Verified logs for errors
- [ ] Tested login
- [ ] Tested WebAuthn registration
- [ ] Tested 2FA setup
- [ ] Created backup of database
- [ ] Documented credentials securely
- [ ] Set up monitoring/alerts

---

## Troubleshooting Configuration

### Check Configuration Syntax
```bash
# Validate docker-compose.yml
docker compose config

# Show resolved configuration
docker compose config --resolve-image-digests
```

### Verify Environment Variables
```bash
# Show all environment variables in backend
docker compose exec backend env | grep -E "JWT|ENCRYPTION|RP_"

# Check database configuration
docker compose exec backend env | grep -E "DATABASE|POSTGRES"
```

### Test Database Connection
```bash
# PostgreSQL
docker compose exec postgres psql -U totp_user -d totp_sync -c "SELECT version();"

# SQLite
docker compose exec backend ls -la /data/
```

### Debug WebAuthn Issues
```bash
# Check WebAuthn configuration
docker compose logs backend | grep -i "webauthn\|rp_id\|origin"

# Verify .well-known file
curl http://localhost:5173/.well-known/webauthn
```

---

## See Also

- [[Installation Guide](https://claude.ai/chat/INSTALLATION.md)](INSTALLATION.md) - Setup instructions
- [[Security Guide](https://claude.ai/chat/SECURITY.md)](SECURITY.md) - Security best practices
- [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) - Fix common issues
- [[User Guide](https://claude.ai/chat/User-Guide)](User-Guide) - How to use TOTP Sync