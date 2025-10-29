# Migration Guide

Guide for migrating from older versions of TOTP Sync to v0.4.0 and later.

## ⚠️ Important Notice

Version v0.4.0 introduces breaking changes in encryption. TOTP secrets encrypted with v0.3.0 or older cannot be decrypted in v0.4.0+ due to:

- Migration from CryptoJS to native Node.js crypto
- Change from AES-256-CBC to AES-256-GCM
- Different encryption format (added IV and authentication tags)

You must export and re-import your data to complete the migration.

## 🔄 Migration Path

Migrating from v0.3.0 or older to v0.4.0+

- Time required: 5-10 minutes
- Difficulty: Easy
- Data loss risk: None (if you follow steps)

## 📋 Migration Steps

### Step 1: Export Your Data (Old Version)

Before updating, export all your TOTP entries:

1. Login to your current installation (v0.3.0 or older)
2. Go to Settings (⚙️ icon in top right)
3. Click "Export Entries"
4. Choose "JSON Format" (recommended)
5. Save the file to a safe location

Alternative: Use URI format if you prefer. This format is compatible with other 2FA apps, but produces larger file sizes.

Example filename: `totp-export-2024-10-29.json`

### Step 2: Backup Your Environment

Backup your configuration before updating:

```bash
# Backup .env file
cp .env .env.backup

# Backup database (if using PostgreSQL)
docker exec totp-sync-db pg_dump -U totp_user totp_sync > backup-pre-v0.4.0.sql

# Or backup SQLite file
docker cp totp-sync-backend:/data/totp-sync.db backup-pre-v0.4.0.db
```

Store these backups in a safe location.

### Step 3: Update Application

Pull the latest version and rebuild:

```bash
cd ~/projekt/totp-sync

# Pull latest code
git pull origin main

# Check you're on v0.4.0
git log --oneline -1

# Stop containers
docker compose down

# Optional: Clean old data (⚠️ DELETES EVERYTHING)
docker compose down -v

# Rebuild with new version
docker compose build --no-cache

# Start updated application
docker compose up -d
```

### Step 4: Generate New Secrets

v0.4.0 requires different secret generation:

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

### Step 5: Update .env File

Edit your `.env` file:

```bash
nano .env
```

Required changes:

```env
# Update these values
JWT_SECRET=your_new_jwt_secret_from_step4
ENCRYPTION_KEY=your_new_encryption_key_from_step4

# Optional: Choose database type (new in v0.4.0)
DATABASE_TYPE=postgresql

# For SQLite
SQLITE_PATH=/data/totp-sync.db

# For PostgreSQL
DATABASE_URL=postgresql://totp_user:your_password@postgres:5432/totp_sync
```

Save and exit (Ctrl+X, Y, Enter).

### Step 6: Restart Application

```bash
# Restart to load new configuration
docker compose restart backend

# Verify it's running
docker compose logs backend | tail -20
```

You should see:

```
✅ Database connected (SQLite or PostgreSQL)
✅ Database tables initialized
🚀 TOTP Sync Backend running on port 3000
```

### Step 7: Register New Account

You must create a new account because encryption changed:

1. Open http://localhost:5173
2. Click "Register"
3. Enter email and password
4. Set up 2FA (if enabled)
5. Save backup codes (important!)

### Step 8: Import Your Data

Now import your exported entries:

1. Login to your new account
2. Go to Settings → Import
3. Choose your export file from Step 1
4. Select import mode:
   - Merge: Add to existing entries (recommended for first import)
   - Replace: Delete all and import
5. Click "Import"

Wait for confirmation: `✅ Successfully imported X entries`

### Step 9: Verify Everything Works

Test your TOTP codes:

1. Open an entry
2. Check the 6-digit code
3. Verify it matches your authenticator app (optional)
4. Test code refresh (wait 30 seconds)

Test 2FA login:

1. Logout
2. Login with email, password, and 2FA code
3. Verify you can access dashboard

### Step 10: Cleanup (Optional)

After verifying everything works:

```bash
# Remove old backups (after 1-2 weeks of testing)
rm .env.backup
rm backup-pre-v0.4.0.*

# Remove export file (but keep encrypted backup)
# First, encrypt it:
gpg --symmetric --cipher-algo AES256 totp-export-2024-10-29.json

# Then delete original unencrypted file
rm totp-export-2024-10-29.json
```

## 🆘 Troubleshooting

### Problem: "ENCRYPTION_KEY must be exactly 32 characters"

Cause: Wrong key format (base64 instead of hex)

Solution:

```bash
# Generate correct hex key (32 chars)
openssl rand -hex 16

# Update .env with new key
nano .env
```

### Problem: "Failed to decrypt secret"

Cause: Trying to use old encrypted data with new encryption

Solution:

1. Export data from old version (Step 1)
2. Delete old database: `docker compose down -v`
3. Restart with new version
4. Re-import data (Step 8)

### Problem: Import fails with "Invalid format"

Cause: Corrupted export file or wrong format

Solution:

1. Check export file is valid JSON
2. Try exporting again from old version
3. Use URI format instead of JSON

### Problem: Can't login to old version to export

Cause: Already updated to v0.4.0

Solution:

If you have database backup:

1. Rollback to v0.3.0:

```bash
git checkout v0.3.0-beta
docker compose down
docker compose up -d
```

2. Restore old database
3. Export entries
4. Update to v0.4.0 again

If no backup, data is lost (cannot decrypt with new code) and you must start fresh with v0.4.0.

Prevention: Always export before major updates.

### Problem: 2FA codes don't match authenticator app

Cause: Time synchronization issue

Solution:

```bash
# Check container time
docker exec totp-sync-backend date

# Should match your system time
date

# If different, sync system time:
sudo ntpdate -s time.nist.gov
```

## 🔄 Database Migration

New in v0.4.0: You can switch between databases.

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

Note: No automatic migration - always export/import.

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
- [ ] Old version stopped/removed
- [ ] Backups stored safely

## 📊 Version Comparison

| Feature | v0.3.0 | v0.4.0 |
|---------|--------|--------|
| Encryption | CryptoJS AES-256-CBC | Native crypto AES-256-GCM |
| Database | PostgreSQL only | PostgreSQL or SQLite |
| Node.js | 18 | 20 |
| Security audit | Some vulnerabilities | Zero vulnerabilities |
| Encryption key | Any format | Hex format (32 chars) |
| Data migration | N/A | Export/import required |

## 🎯 Best Practices

### Regular Exports

Create a weekly export routine:

```bash
#!/bin/bash
DATE=$(date +%Y%m%d)
# Login and export manually from web UI
# Save to: ~/backups/totp-export-$DATE.json
```

### Test Imports

- Import to test account first
- Verify all codes work
- Then import to production

### Keep Multiple Backups

- Export file (encrypted)
- Database backup
- `.env` file backup
- Store in 3 different locations

### Version Pinning

Stay on specific version until ready to update:

```bash
git checkout v0.4.0-beta
```

## 🚨 Common Mistakes to Avoid

Things to avoid:

- Updating without exporting first
- Reusing old `ENCRYPTION_KEY`
- Deleting backups immediately
- Skipping verification steps
- Using base64 for `ENCRYPTION_KEY` in v0.4.0

Things to do:

- Export before every major update
- Test on backup first
- Keep backups for 30 days
- Verify imports completely
- Use hex format for `ENCRYPTION_KEY`

## 📞 Need Help?

If you encounter migration issues:

- [GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)
- [Open an Issue](https://github.com/PrzemekSkw/totp-sync/issues)
- Email: totp.sync@gmail.com

When reporting issues, include:

- Source version (v0.3.0, v0.2.0, etc.)
- Target version (v0.4.0)
- Error messages
- Steps already tried

## 📚 Additional Resources

- [Installation Guide](Installation-Guide)
- [Configuration](Configuration)
- [Security](Security)
- [Troubleshooting](Troubleshooting)
- [Changelog](https://github.com/PrzemekSkw/totp-sync#-changelog)

---

**Last Updated:** October 2024  
**Applies to:** v0.4.0-beta and later

**Remember:** Always export before updating! 💾








