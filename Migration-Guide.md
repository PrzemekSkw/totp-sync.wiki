# Migration Guide

Guide for migrating between versions of TOTP Sync.

---

## 📋 Migration Paths

### v0.4.0 → v0.5.0 (Current)

✅ **No data migration required!**

v0.5.0 is fully backward compatible with v0.4.0. Simply update and restart.

**What's new:**
- WebAuthn/Passkey support (new feature, optional)
- Registration control (`ALLOW_REGISTRATION`)
- No encryption changes
- No database schema breaking changes

**Migration time:** 2-5 minutes  
**Difficulty:** Easy  
**Data loss risk:** None

[Skip to v0.4.0 → v0.5.0 steps →](#migrating-from-v040-to-v050)

---

### v0.3.0 or older → v0.4.0+ (Breaking Changes)

⚠️ **Data migration required!**

Version v0.4.0 introduces breaking changes in encryption. You must export and re-import your data.

**Migration time:** 5-10 minutes  
**Difficulty:** Easy (if you follow steps)  
**Data loss risk:** None (if you export first)

[Skip to v0.3.0 → v0.4.0+ steps →](#migrating-from-v030-or-older-to-v040)

---

## Migrating from v0.4.0 to v0.5.0

**Good news:** This is a simple update with no breaking changes!

### Step 1: Backup (Recommended)

Always backup before updates:

```bash
# Backup .env file
cp .env .env.backup

# Backup database (PostgreSQL)
docker exec totp-sync-db pg_dump -U totp_user totp_sync > backup-pre-v0.5.0.sql

# Or backup SQLite
docker cp totp-sync-backend:/data/totp-sync.db backup-pre-v0.5.0.db
```

### Step 2: Update Application

```bash
cd ~/totp-sync

# Pull latest code
git pull origin main

# Stop containers
docker compose down

# Rebuild and start
docker compose up -d --build
```

### Step 3: Verify Update

```bash
# Check logs
docker compose logs backend | tail -20
```

You should see:
```
✅ Database connected
✅ Database tables initialized (webauthn_credentials added)
🚀 TOTP Sync Backend running on port 3000
```

### Step 4: Optional - Configure WebAuthn

If you want passwordless login, add to `.env`:

```env
# WebAuthn Configuration (new in v0.5.0)
RP_NAME="TOTP Sync"
RP_ID="yourdomain.com"              # or "localhost" for testing
ORIGIN="https://yourdomain.com"     # or "http://localhost:5173"

# Registration Control (new in v0.5.0)
ALLOW_REGISTRATION=true             # or false to disable signups
```

Restart backend:
```bash
docker compose restart backend
```

**Note:** WebAuthn requires HTTPS in production!

### Step 5: Test WebAuthn (Optional)

If you configured WebAuthn:

1. Login with email + password
2. Go to Settings → Security Keys
3. Click "Add Key"
4. Follow prompts (Touch ID, YubiKey, etc.)
5. Try "Sign in with Security Key"

### Step 6: Cleanup

After verifying everything works:

```bash
# Remove old backups (after 1-2 weeks)
rm .env.backup
rm backup-pre-v0.5.0.*
```

### ✅ That's it!

Your existing:
- ✅ Passwords work
- ✅ 2FA works
- ✅ TOTP entries work
- ✅ All data preserved

New features:
- ✨ WebAuthn/Passkeys available
- ✨ Registration control available

---

## Migrating from v0.3.0 or older to v0.4.0+

### ⚠️ Important Notice

Version v0.4.0 introduces breaking changes in encryption. TOTP secrets encrypted with v0.3.0 or older cannot be decrypted in v0.4.0+ due to:

- Migration from CryptoJS to native Node.js crypto
- Change from AES-256-CBC to AES-256-GCM
- Different encryption format (added IV and authentication tags)

**You must export and re-import your data to complete the migration.**

### 📋 Migration Steps

#### Step 1: Export Your Data (Old Version)

Before updating, export all your TOTP entries:

1. Login to your current installation (v0.3.0 or older)
2. Go to Settings (⚙️ icon in top right)
3. Click "Export Entries"
4. Choose "JSON Format" (recommended)
5. Save the file to a safe location

Alternative: Use URI format if you prefer. This format is compatible with other 2FA apps, but produces larger file sizes.

Example filename: `totp-export-2024-10-29.json`

#### Step 2: Backup Your Environment

Backup your configuration before updating:

```bash
# Backup .env file
cp .env .env.backup

# Backup database (if using PostgreSQL)
docker exec totp-sync-db pg_dump -U totp_user totp_sync > backup-pre-v0.4.0.sql

# Or backup SQLite file (if using SQLite)
docker cp totp-sync-backend:/data/totp-sync.db backup-pre-v0.4.0.db
```

Store these backups in a safe location.

#### Step 3: Update Application

Pull the latest version and rebuild:

```bash
cd ~/totp-sync

# Pull latest code
git pull origin main

# Check current version
git describe --tags

# Stop containers
docker compose down

# Optional: Clean old data (⚠️ DELETES EVERYTHING)
docker compose down -v

# Rebuild with new version
docker compose build --no-cache

# Start updated application
docker compose up -d
```

#### Step 4: Generate New Secrets

v0.4.0+ requires different secret generation:

```bash
# Generate JWT Secret (same as before)
JWT_SECRET=$(openssl rand -base64 32)
echo "JWT_SECRET=$JWT_SECRET"

# Generate Encryption Key (NEW FORMAT - must be hex!)
ENCRYPTION_KEY=$(openssl rand -hex 16)
echo "ENCRYPTION_KEY=$ENCRYPTION_KEY"
```

Important notes:

- `ENCRYPTION_KEY` is now hex format (not base64)
- Must be exactly 32 characters (16 bytes in hex)
- Old base64 keys will NOT work

#### Step 5: Update .env File

Edit your `.env` file:

```bash
nano .env
```

Required changes:

```env
# Update these values
JWT_SECRET=your_new_jwt_secret_from_step4
ENCRYPTION_KEY=your_new_encryption_key_from_step4

# Choose database type (new in v0.4.0)
DATABASE_TYPE=postgresql  # or sqlite

# For PostgreSQL (default)
POSTGRES_DB=totp_sync
POSTGRES_USER=totp_user
POSTGRES_PASSWORD=your_secure_password
DATABASE_URL=postgresql://totp_user:your_password@postgres:5432/totp_sync

# For SQLite (alternative)
# DATABASE_TYPE=sqlite
# SQLITE_PATH=/data/totp-sync.db

# Optional: WebAuthn (new in v0.5.0)
RP_NAME="TOTP Sync"
RP_ID="localhost"
ORIGIN="http://localhost:5173"

# Optional: Registration control (new in v0.5.0)
ALLOW_REGISTRATION=true
```

Save and exit (Ctrl+X, Y, Enter).

#### Step 6: Restart Application

```bash
# Restart to load new configuration
docker compose restart backend

# Verify it's running
docker compose logs backend | tail -20
```

You should see:

```
✅ Database connected (PostgreSQL or SQLite)
✅ Database tables initialized
🚀 TOTP Sync Backend running on port 3000
```

#### Step 7: Register New Account

You must create a new account because encryption changed:

1. Open http://localhost:5173
2. Click "Sign Up"
3. Enter email and password
4. Set up 2FA (if enabled)
5. Save backup codes (important!)

#### Step 8: Import Your Data

Now import your exported entries:

1. Login to your new account
2. Go to Settings → Import
3. Choose your export file from Step 1
4. Select import mode:
   - **Merge:** Add to existing entries (recommended for first import)
   - **Replace:** Delete all and import
5. Click "Import"

Wait for confirmation: `✅ Successfully imported X entries`

#### Step 9: Verify Everything Works

Test your TOTP codes:

1. Open an entry
2. Check the 6-digit code
3. Verify it matches your authenticator app (optional)
4. Test code refresh (wait 30 seconds)

Test 2FA login:

1. Logout
2. Login with email, password, and 2FA code
3. Verify you can access dashboard

#### Step 10: Optional - Setup WebAuthn

New in v0.5.0, you can add passwordless login:

1. Go to Settings → Security Keys
2. Click "Add Key"
3. Follow prompts (Touch ID, YubiKey, etc.)
4. Test "Sign in with Security Key"

#### Step 11: Cleanup (Optional)

After verifying everything works:

```bash
# Remove old backups (after 1-2 weeks of testing)
rm .env.backup
rm backup-pre-v0.4.0.*

# Encrypt export file for safekeeping
gpg --symmetric --cipher-algo AES256 totp-export-2024-10-29.json

# Delete original unencrypted file
rm totp-export-2024-10-29.json
```

---

## 🆘 Troubleshooting

### Problem: "ENCRYPTION_KEY must be exactly 32 characters"

**Cause:** Wrong key format (base64 instead of hex)

**Solution:**

```bash
# Generate correct hex key (32 chars)
openssl rand -hex 16

# Update .env with new key
nano .env
```

### Problem: "Failed to decrypt secret"

**Cause:** Trying to use old encrypted data with new encryption

**Solution:**

1. Export data from old version (Step 1)
2. Delete old database: `docker compose down -v`
3. Restart with new version
4. Re-import data (Step 8)

### Problem: Import fails with "Invalid format"

**Cause:** Corrupted export file or wrong format

**Solution:**

1. Check export file is valid JSON
2. Try exporting again from old version
3. Use URI format instead of JSON

### Problem: Can't login to old version to export

**Cause:** Already updated to v0.4.0+

**Solution:**

If you have database backup:

1. Rollback to v0.3.0:

```bash
git checkout v0.3.0-beta
docker compose down
docker compose up -d
```

2. Restore old database
3. Export entries
4. Update to latest version again

If no backup, data is lost and you must start fresh.

**Prevention:** Always export before major updates.

### Problem: WebAuthn not working (v0.5.0+)

**Cause:** Missing HTTPS or incorrect configuration

**Solution:**

1. Check `.env` configuration:
```bash
grep -E "RP_ID|ORIGIN" .env
```

2. Verify HTTPS in production:
   - WebAuthn requires HTTPS (except localhost)
   - Check reverse proxy SSL configuration

3. Clear browser data and retry

4. Check logs:
```bash
docker compose logs backend | grep -i webauthn
```

### Problem: 2FA codes don't match authenticator app

**Cause:** Time synchronization issue

**Solution:**

```bash
# Check container time
docker exec totp-sync-backend date

# Should match your system time
date

# If different, sync system time:
sudo ntpdate -s time.nist.gov
```

---

## 🔄 Database Migration

You can switch between databases at any time.

### PostgreSQL → SQLite

```bash
# 1. Export entries from web UI
# 2. Edit .env:
DATABASE_TYPE=sqlite
SQLITE_PATH=/data/totp-sync.db

# 3. Restart
docker compose down
docker compose up -d

# 4. Re-import entries
```

### SQLite → PostgreSQL

```bash
# 1. Export entries from web UI
# 2. Edit .env:
DATABASE_TYPE=postgresql
DATABASE_URL=postgresql://totp_user:password@postgres:5432/totp_sync

# 3. Restart
docker compose down
docker compose up -d

# 4. Re-import entries
```

**Note:** No automatic migration between databases - always export/import.

---

## ✅ Post-Migration Checklist

After successful migration, verify:

- [ ] All entries imported correctly
- [ ] TOTP codes are generating
- [ ] 2FA login works
- [ ] Backup codes saved securely
- [ ] Export/import functionality works
- [ ] Search and filtering work
- [ ] Dark mode toggle works
- [ ] Settings can be changed
- [ ] WebAuthn works (if configured)
- [ ] Old version stopped/removed
- [ ] Backups stored safely

---

## 📊 Version Comparison

| Feature | v0.3.0 | v0.4.0 | v0.5.0 |
|---------|--------|--------|--------|
| Encryption | CryptoJS AES-256-CBC | Native crypto AES-256-GCM | Same as v0.4.0 |
| Database | PostgreSQL only | PostgreSQL or SQLite | Same as v0.4.0 |
| Node.js | 18 | 20 | 20 |
| Security audit | Some vulnerabilities | Zero vulnerabilities | Zero vulnerabilities |
| Encryption key | Any format | Hex format (32 chars) | Same as v0.4.0 |
| WebAuthn | ❌ | ❌ | ✅ |
| Registration control | ❌ | ❌ | ✅ |
| Data migration | N/A | Export/import required | None required |

---

## 🎯 Best Practices

### Regular Exports

Create a weekly export routine:

```bash
#!/bin/bash
# backup-totp.sh
DATE=$(date +%Y%m%d)
BACKUP_DIR="$HOME/backups/totp"
mkdir -p "$BACKUP_DIR"

# Login and export manually from web UI
# Save to: $BACKUP_DIR/totp-export-$DATE.json

# Encrypt
gpg --symmetric --cipher-algo AES256 "$BACKUP_DIR/totp-export-$DATE.json"
rm "$BACKUP_DIR/totp-export-$DATE.json"

# Keep last 30 days
find "$BACKUP_DIR" -name "totp-export-*.json.gpg" -mtime +30 -delete
```

Make executable and add to cron:
```bash
chmod +x backup-totp.sh
crontab -e
# Add: 0 2 * * 0 /path/to/backup-totp.sh
```

### Test Imports

- Import to test account first
- Verify all codes work
- Then import to production

### Keep Multiple Backups

- Export file (encrypted)
- Database backup
- `.env` file backup
- Store in 3 different locations (local, cloud, USB)

### Version Pinning

Stay on specific version until ready to update:

```bash
# Pin to specific version
git checkout v0.5.0-beta

# Check current version
git describe --tags
```

### Before Every Update

```bash
# 1. Export data from web UI
# 2. Backup environment
cp .env .env.backup

# 3. Backup database
docker exec totp-sync-db pg_dump -U totp_user totp_sync > backup-$(date +%Y%m%d).sql

# 4. Update
git pull
docker compose up -d --build

# 5. Verify everything works
docker compose logs -f
```

---

## 🚨 Common Mistakes to Avoid

❌ **Things to avoid:**

- Updating without exporting first
- Reusing old `ENCRYPTION_KEY` from v0.3.0
- Deleting backups immediately after migration
- Skipping verification steps
- Using base64 for `ENCRYPTION_KEY` in v0.4.0+
- Forgetting to configure HTTPS for WebAuthn in production

✅ **Things to do:**

- Export before every major update
- Test on backup first if possible
- Keep backups for 30 days minimum
- Verify imports completely
- Use hex format for `ENCRYPTION_KEY` (v0.4.0+)
- Configure HTTPS for production WebAuthn
- Register multiple WebAuthn authenticators

---

## 📞 Need Help?

If you encounter migration issues:

- 💬 [GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)
- 🐛 [Open an Issue](https://github.com/PrzemekSkw/totp-sync/issues)
- 📧 Email: totp.sync@gmail.com

When reporting issues, include:

- Source version (e.g., v0.3.0, v0.4.0)
- Target version (e.g., v0.5.0)
- Error messages from logs
- Steps already tried
- Export file format used

---

## 📚 Additional Resources

- [Installation Guide](INSTALLATION.md)
- [Configuration Guide](CONFIGURATION.md)
- [Security Policy](SECURITY.md)
- [Troubleshooting](Troubleshooting)
- [Changelog](https://github.com/PrzemekSkw/totp-sync#-changelog)

---

**Last Updated:** November 2024  
**Current Version:** v0.5.0-beta  
**Applies to:** All versions

**Remember:** Always export before updating! 💾