# Configuration

All configuration is done via environment variables in the `.env` file.

## Environment Variables

### Database

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `DATABASE_TYPE` | Database backend | `sqlite` | Yes |
| `SQLITE_PATH` | SQLite database file path | `/data/totp-sync.db` | If using SQLite |
| `POSTGRES_DB` | PostgreSQL database name | `totp_sync` | If using PostgreSQL |
| `POSTGRES_USER` | PostgreSQL user | `totp_user` | If using PostgreSQL |
| `POSTGRES_PASSWORD` | PostgreSQL password | - | If using PostgreSQL |
| `DATABASE_URL` | Full PostgreSQL connection string | - | If using PostgreSQL |

Example:
```env
POSTGRES_DB=totp
POSTGRES_USER=totp
POSTGRES_PASSWORD=my_secure_password
DATABASE_URL=postgresql://totp:my_secure_password@postgres:5432/totp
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

### Backend Security

| Variable | Description | How to Generate | Required |
|----------|-------------|-----------------|----------|
| `JWT_SECRET` | JWT token signing key | `openssl rand -base64 32` | Yes |
| `ENCRYPTION_KEY` | TOTP secrets encryption | `openssl rand -hex 16` | Yes |

**⚠️ CRITICAL:** 
- Never reuse secrets across installations
- Changing `ENCRYPTION_KEY` breaks existing accounts
- Keep secrets secure and backed up

### Features

| Variable | Description | Values | Default |
|----------|-------------|--------|---------|
| `REQUIRE_2FA_ON_REGISTER` | Force 2FA during registration | `true`/`false` | `false` |
| `NODE_ENV` | Environment mode | `production`/`development` | `production` |
| `PORT` | Backend port | any | `3000` |

### Frontend

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | API endpoint | `/api` |

## Security Best Practices

### 1. Strong Passwords
```bash
# Generate secure password
openssl rand -base64 24
```

### 2. Firewall Rules
```bash
# Allow only local access
sudo ufw allow from 192.168.1.0/24 to any port 5173
sudo ufw allow from 192.168.1.0/24 to any port 3000
```

### 3. HTTPS

Always use HTTPS in production with reverse proxy.

### 4. Backup .env
```bash
# Backup secrets
cp .env .env.backup
# Store safely offline
```

### 5. Regular Updates
```bash
# Check for updates weekly
git fetch
git log HEAD..origin/main --oneline
```

## Advanced Configuration

### Custom Ports

Edit `docker-compose.yml`:
```yaml
web:
  ports:
    - "8080:80"  # Change 5173 to 8080

backend:
  ports:
    - "4000:3000"  # Change 3000 to 4000
  environment:
    PORT: "4000"
```

### External Database

Remove `postgres` service from `docker-compose.yml` and update:
```env
DATABASE_URL=postgresql://user:pass@external-db.com:5432/totp
```

## Troubleshooting

See [Troubleshooting](Troubleshooting) page.