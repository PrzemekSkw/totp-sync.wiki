# Frequently Asked Questions (FAQ)

## General

### What is TOTP Sync?

TOTP Sync is a self-hosted two-factor authentication (2FA) application. It generates time-based one-time passwords (TOTP) for securing your online accounts, similar to Google Authenticator or Authy, but you host it yourself.

### Why self-host instead of using Google Authenticator?

**Advantages:**
- ✅ Sync across devices (web + mobile planned)
- ✅ No vendor lock-in
- ✅ Full control of your data
- ✅ Easy backup and restore
- ✅ Import/Export capabilities

### Is it safe?

Yes, when properly configured:
- All TOTP secrets are encrypted in database
- Uses industry-standard encryption (AES-256)
- No data sent to third parties
- Runs entirely on your infrastructure

**Important:** Use HTTPS in production and keep `.env` secrets secure!

### Is there a mobile app?

Not yet. Mobile apps for Android and iOS are planned for future releases.

Currently, you can access via mobile browser and add to home screen.

### Can I use it offline?

No. TOTP Sync requires internet connection to sync with the backend server. However, the codes work offline once loaded.

## Installation & Setup

### What are the system requirements?

**Minimum:**
- 2GB RAM
- 10GB disk space
- Docker & Docker Compose
- Linux/macOS/Windows with WSL2

**Recommended:**
- 4GB RAM
- Raspberry Pi 4 or better
- SSD storage

### Can I run it on Raspberry Pi?

Yes! Works great on Raspberry Pi 3B+ or newer.

Note: Initial build takes ~10-15 minutes.

### Do I need a domain name?

No. You can access via:
- `http://localhost:5173` (local)
- `http://192.168.1.X:5173` (LAN)

Domain only needed for internet access with HTTPS.

### How do I access from internet?

Use a reverse proxy with HTTPS:
1. Setup Nginx/Caddy with SSL
2. Point domain to your server
3. Configure firewall

See [Configuration](Configuration#behind-reverse-proxy).

### Can I change the port?

Yes. Edit `docker-compose.yml`:
```yaml
web:
  ports:
    - "8080:80"  # Change 5173 to 8080
```

## Usage

### Why can't I enable 2FA in Settings?

2FA login is currently broken in alpha version. Do NOT enable it!

This will be fixed in future releases.

### How do I backup my data?

**Method 1: Export (Recommended)**
```
Settings → Import/Export → Export JSON
```
Save file securely offline.

**Method 2: Database Backup**
```bash
docker exec totp-sync-db pg_dump -U totp totp > backup.sql
```

**Method 3: Backup .env + Volume**
```bash
# Backup secrets
cp .env .env.backup

# Backup database volume
docker run --rm -v totp-sync_postgres_data:/data -v $(pwd):/backup alpine tar czf /backup/db-backup.tar.gz /data
```

### How do I restore from backup?

**From JSON:**
```
Settings → Import/Export → Import JSON
```

**From database backup:**
```bash
cat backup.sql | docker exec -i totp-sync-db psql -U totp totp
```

### Codes don't match the website?

**Check time synchronization:**
```bash
timedatectl status
```

Time must be accurate. If off:
```bash
sudo timedatectl set-ntp true
```

**Verify secret is correct:**
- Re-scan QR code
- Check for typos in manual entry

### Can I use the same account on multiple devices?

Not yet. Cross-device sync is planned but not implemented.

Workaround: Access same server from different devices via browser.

## Security

### What happens if I lose my encryption key?

**All TOTP secrets are permanently lost.** 

The `ENCRYPTION_KEY` cannot be recovered. Always backup your `.env` file!

### Can someone steal my TOTP secrets from the database?

No, if properly configured:
- Secrets are encrypted with `ENCRYPTION_KEY`
- Even with database access, secrets are unreadable without key
- Passwords are hashed (bcrypt)

### Should I expose this to the internet?

Only with:
- ✅ HTTPS (reverse proxy with SSL)
- ✅ Strong passwords
- ✅ Firewall configured
- ✅ Regular updates

Never expose without HTTPS!

### What if my server gets hacked?

Attacker would need:
1. Database access
2. Your `ENCRYPTION_KEY` from `.env`
3. Your password hash

Use defense in depth:
- Strong passwords
- Firewall rules
- Regular security updates
- Monitor access logs

## Technical

### What database does it use?

PostgreSQL 15 (Alpine Linux).

### Can I use MySQL instead?

Not currently. PostgreSQL is required.

### What encryption is used?

- **TOTP Secrets:** AES-256-CBC
- **Passwords:** bcrypt (cost factor 12)
- **JWT Tokens:** HS256

### How are secrets stored?
```
plaintext secret → AES-256 encrypt → base64 → PostgreSQL
```

Encryption key from `ENCRYPTION_KEY` in `.env`.

### Can I migrate to a different server?

Yes:
1. Export JSON from old server
2. Backup `.env` file (important!)
3. Setup new server with **same** secrets
4. Import JSON

**Critical:** Use same `ENCRYPTION_KEY` or secrets won't decrypt!

### What ports does it use?

- `5173` - Web interface (frontend)
- `3000` - Backend API
- `5432` - PostgreSQL (internal only)

### Can I run multiple instances?

Not recommended. Database would conflict.

Use one instance with multiple user accounts instead.

## Troubleshooting

### White screen after login

Check browser console (F12):
```javascript
localStorage.clear()
```

Then refresh.

### "Registration failed" error

See [Troubleshooting](Troubleshooting#registration-issues).

### Can't access from other devices

**Check firewall:**
```bash
sudo ufw allow 5173
```

**Check binding:**
Ensure `0.0.0.0` in `vite.config.js` (already set).

### Database connection failed

**Check logs:**
```bash
docker compose logs postgres
```

**Recreate database:**
```bash
docker compose down -v
docker compose up -d
```
⚠️ This deletes all data!

## Contributing

### How can I contribute?

- 🐛 Report bugs on [GitHub Issues](https://github.com/PrzemekSkw/totp-sync/issues)
- 💡 Suggest features
- 🔧 Submit pull requests
- 📖 Improve documentation
- ⭐ Star the project!

### Can I donate?

Yes! Support via:
- [GitHub Sponsors](https://github.com/sponsors/PrzemekSkw)
- [Buy Me a Coffee](https://buymeacoffee.com/przemekskw)

### Roadmap?

See [Roadmap](Roadmap) page.

## More Questions?

- 📚 [User Guide](User-Guide)
- 🔧 [Troubleshooting](Troubleshooting)
- 💬 [GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)