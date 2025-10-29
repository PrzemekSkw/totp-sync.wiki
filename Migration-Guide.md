<html><head></head><body><h1>Migration Guide</h1>
<p>Guide for migrating from older versions of TOTP Sync to v0.4.0 and later.</p>
<hr>
<h2>⚠️ Important Notice</h2>
<p><strong>Version v0.4.0 introduces breaking changes in encryption!</strong></p>
<p>TOTP secrets encrypted with v0.3.0 or older <strong>cannot be decrypted</strong> in v0.4.0+ due to:</p>
<ul>
<li>Migration from CryptoJS to native Node.js crypto</li>
<li>Change from AES-256-CBC to AES-256-GCM</li>
<li>Different encryption format (added IV and authentication tags)</li>
</ul>
<p><strong>You must export and re-import your data.</strong></p>
<hr>
<h2>🔄 Migration Path</h2>
<h3>From v0.3.0 or older → v0.4.0+</h3>
<p><strong>Time required:</strong> 5-10 minutes<br>
<strong>Difficulty:</strong> Easy<br>
<strong>Data loss risk:</strong> None (if you follow steps)</p>
<hr>
<h2>📋 Migration Steps</h2>
<h3>Step 1: Export Your Data (Old Version)</h3>
<p><strong>Before updating</strong>, export all your TOTP entries:</p>
<ol>
<li><strong>Login to your current installation</strong> (v0.3.0 or older)</li>
<li><strong>Go to Settings</strong> (⚙️ icon in top right)</li>
<li><strong>Click "Export Entries"</strong></li>
<li><strong>Choose "JSON Format"</strong> (recommended)</li>
<li><strong>Save the file</strong> to a safe location</li>
</ol>
<p><strong>Alternative:</strong> Use URI format if you prefer</p>
<ul>
<li>Advantage: Compatible with other 2FA apps</li>
<li>Disadvantage: Larger file size</li>
</ul>
<p><strong>File example:</strong> <code>totp-export-2024-10-29.json</code></p>
<hr>
<h3>Step 2: Backup Your Environment</h3>
<p><strong>Critical:</strong> Backup your configuration before updating!</p>
<pre><code class="language-bash"># Backup .env file
cp .env .env.backup

# Backup database (if using PostgreSQL)
docker exec totp-sync-db pg_dump -U totp_user totp_sync &gt; backup-pre-v0.4.0.sql

# Or backup SQLite file
docker cp totp-sync-backend:/data/totp-sync.db backup-pre-v0.4.0.db
</code></pre>
<p>Store these backups in a <strong>safe location</strong>.</p>
<hr>
<h3>Step 3: Update Application</h3>
<p>Pull the latest version and rebuild:</p>
<pre><code class="language-bash">cd ~/projekt/totp-sync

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
</code></pre>
<hr>
<h3>Step 4: Generate New Secrets</h3>
<p><strong>v0.4.0 requires different secret generation!</strong></p>
<pre><code class="language-bash"># Generate JWT Secret (same as before)
JWT_SECRET=$(openssl rand -base64 32)
echo "JWT_SECRET=$JWT_SECRET"

# Generate Encryption Key (NEW FORMAT - must be hex!)
ENCRYPTION_KEY=$(openssl rand -hex 16)
echo "ENCRYPTION_KEY=$ENCRYPTION_KEY"
</code></pre>
<p><strong>⚠️ Important:</strong></p>
<ul>
<li><code>ENCRYPTION_KEY</code> is now <strong>hex format</strong> (not base64)</li>
<li>Must be exactly <strong>32 characters</strong> (16 bytes in hex)</li>
<li>Old base64 keys will <strong>NOT work</strong></li>
</ul>
<hr>
<h3>Step 5: Update .env File</h3>
<p>Edit your <code>.env</code> file:</p>
<pre><code class="language-bash">nano .env
</code></pre>
<p><strong>Required changes:</strong></p>
<pre><code class="language-env"># Update these values
JWT_SECRET=your_new_jwt_secret_from_step4
ENCRYPTION_KEY=your_new_encryption_key_from_step4

# Optional: Choose database type (new in v0.4.0)
DATABASE_TYPE=postgresql  # or 'sqlite'

# If using SQLite (new option!)
SQLITE_PATH=/data/totp-sync.db

# If using PostgreSQL (existing)
DATABASE_URL=postgresql://totp_user:your_password@postgres:5432/totp_sync
</code></pre>
<p><strong>Save</strong> and exit (Ctrl+X, Y, Enter).</p>
<hr>
<h3>Step 6: Restart Application</h3>
<pre><code class="language-bash"># Restart to load new configuration
docker compose restart backend

# Verify it's running
docker compose logs backend | tail -20
</code></pre>
<p>You should see:</p>
<pre><code>✅ Database connected (SQLite or PostgreSQL)
✅ Database tables initialized
🚀 TOTP Sync Backend running on port 3000
</code></pre>
<hr>
<h3>Step 7: Register New Account</h3>
<p><strong>You must create a new account</strong> because encryption changed:</p>
<ol>
<li>Open http://localhost:5173</li>
<li>Click <strong>"Register"</strong></li>
<li>Enter <strong>email and password</strong></li>
<li><strong>Set up 2FA</strong> (if enabled)</li>
<li><strong>Save backup codes</strong> (important!)</li>
</ol>
<hr>
<h3>Step 8: Import Your Data</h3>
<p>Now import your exported entries:</p>
<ol>
<li><strong>Login</strong> to your new account</li>
<li><strong>Go to Settings</strong> → Import</li>
<li><strong>Choose your export file</strong> from Step 1</li>
<li><strong>Select import mode:</strong>
<ul>
<li><strong>Merge</strong> - Add to existing entries (recommended for first import)</li>
<li><strong>Replace</strong> - Delete all and import</li>
</ul>
</li>
<li><strong>Click "Import"</strong></li>
</ol>
<p>Wait for confirmation:</p>
<pre><code>✅ Successfully imported X entries
</code></pre>
<hr>
<h3>Step 9: Verify Everything Works</h3>
<p><strong>Test your TOTP codes:</strong></p>
<ol>
<li>Open an entry</li>
<li>Check the 6-digit code</li>
<li>Verify it matches your authenticator app (optional)</li>
<li>Test code refresh (wait 30 seconds)</li>
</ol>
<p><strong>Test 2FA login:</strong></p>
<ol>
<li>Logout</li>
<li>Login with email, password, and 2FA code</li>
<li>Verify you can access dashboard</li>
</ol>
<hr>
<h3>Step 10: Cleanup (Optional)</h3>
<p>After verifying everything works:</p>
<pre><code class="language-bash"># Remove old backups (after 1-2 weeks of testing)
rm .env.backup
rm backup-pre-v0.4.0.*

# Remove export file (keep encrypted backup)
# Encrypt it first:
gpg --symmetric --cipher-algo AES256 totp-export-2024-10-29.json
# Then delete original
rm totp-export-2024-10-29.json
</code></pre>
<hr>
<h2>🆘 Troubleshooting</h2>
<h3>Problem: "ENCRYPTION_KEY must be exactly 32 characters"</h3>
<p><strong>Cause:</strong> Wrong key format (base64 instead of hex)</p>
<p><strong>Solution:</strong></p>
<pre><code class="language-bash"># Generate correct hex key (32 chars)
openssl rand -hex 16

# Update .env with new key
nano .env
</code></pre>
<hr>
<h3>Problem: "Failed to decrypt secret"</h3>
<p><strong>Cause:</strong> Trying to use old encrypted data with new encryption</p>
<p><strong>Solution:</strong></p>
<ol>
<li>Export data from old version (Step 1)</li>
<li>Delete old database: <code>docker compose down -v</code></li>
<li>Restart with new version</li>
<li>Re-import data (Step 8)</li>
</ol>
<hr>
<h3>Problem: Import fails with "Invalid format"</h3>
<p><strong>Cause:</strong> Corrupted export file or wrong format</p>
<p><strong>Solution:</strong></p>
<ol>
<li>Check export file is valid JSON</li>
<li>Try exporting again from old version</li>
<li>Use URI format instead of JSON</li>
</ol>
<hr>
<h3>Problem: Can't login to old version to export</h3>
<p><strong>Cause:</strong> Already updated to v0.4.0</p>
<p><strong>Solution:</strong></p>
<p><strong>If you have database backup:</strong></p>
<ol>
<li>Rollback to v0.3.0:</li>
</ol>
<pre><code class="language-bash">git checkout v0.3.0-beta
docker compose down
docker compose up -d
</code></pre>
<ol start="2">
<li>Restore old database</li>
<li>Export entries</li>
<li>Update to v0.4.0 again</li>
</ol>
<p><strong>If no backup:</strong></p>
<ul>
<li>Data is lost (cannot decrypt with new code)</li>
<li>Must start fresh with v0.4.0</li>
</ul>
<p><strong>Prevention:</strong> Always export before major updates!</p>
<hr>
<h3>Problem: 2FA codes don't match authenticator app</h3>
<p><strong>Cause:</strong> Time synchronization issue</p>
<p><strong>Solution:</strong></p>
<pre><code class="language-bash"># Check container time
docker exec totp-sync-backend date

# Should match your system time
date

# If different, sync system time:
sudo ntpdate -s time.nist.gov
</code></pre>
<hr>
<h2>🔄 Database Migration (PostgreSQL ↔ SQLite)</h2>
<p><strong>New in v0.4.0:</strong> You can switch between databases!</p>
<h3>PostgreSQL → SQLite</h3>
<pre><code class="language-bash"># 1. Export entries from web UI
# 2. Edit .env:
DATABASE_TYPE=sqlite
SQLITE_PATH=/data/totp-sync.db

# 3. Restart
docker compose down
docker compose up -d

# 4. Re-import entries
</code></pre>
<h3>SQLite → PostgreSQL</h3>
<pre><code class="language-bash"># 1. Export entries from web UI
# 2. Edit .env:
DATABASE_TYPE=postgresql
DATABASE_URL=postgresql://totp_user:password@postgres:5432/totp_sync

# 3. Restart
docker compose down
docker compose up -d

# 4. Re-import entries
</code></pre>
<p><strong>Note:</strong> No automatic migration - always export/import!</p>
<hr>
<h2>✅ Post-Migration Checklist</h2>
<p>After successful migration, verify:</p>
<ul>
<li>[ ] All entries imported correctly</li>
<li>[ ] TOTP codes are generating</li>
<li>[ ] 2FA login works</li>
<li>[ ] Backup codes saved securely</li>
<li>[ ] Export/import functionality works</li>
<li>[ ] Search and filtering work</li>
<li>[ ] Dark mode toggle works</li>
<li>[ ] Settings can be changed</li>
<li>[ ] Old version stopped/removed</li>
<li>[ ] Backups stored safely</li>
</ul>
<hr>
<h2>📊 Version Comparison</h2>

Feature | v0.3.0 | v0.4.0
-- | -- | --
Encryption | CryptoJS AES-256-CBC | Native crypto AES-256-GCM
Database | PostgreSQL only | PostgreSQL or SQLite
Node.js | 18 | 20
Security audit | Some vulnerabilities | Zero vulnerabilities
Encryption key | Any format | Hex format (32 chars)
Data migration | N/A | Export/import required


<hr>
<h2>🎯 Best Practices</h2>
<p><strong>1. Regular Exports</strong></p>
<pre><code class="language-bash"># Weekly export script
#!/bin/bash
DATE=$(date +%Y%m%d)
# Login and export manually from web UI
# Save to: ~/backups/totp-export-$DATE.json
</code></pre>
<p><strong>2. Test Imports</strong></p>
<ul>
<li>Import to test account first</li>
<li>Verify all codes work</li>
<li>Then import to production</li>
</ul>
<p><strong>3. Keep Multiple Backups</strong></p>
<ul>
<li>Export file (encrypted)</li>
<li>Database backup</li>
<li><code>.env</code> file backup</li>
<li>Store in 3 different locations</li>
</ul>
<p><strong>4. Version Pinning</strong></p>
<pre><code class="language-bash"># Stay on specific version
git checkout v0.4.0-beta

# Only update when ready
git checkout main
git pull
</code></pre>
<hr>
<h2>🚨 Common Mistakes</h2>
<p><strong>❌ Don't:</strong></p>
<ul>
<li>Update without exporting first</li>
<li>Reuse old <code>ENCRYPTION_KEY</code></li>
<li>Delete backups immediately</li>
<li>Skip verification steps</li>
<li>Use base64 for <code>ENCRYPTION_KEY</code> in v0.4.0</li>
</ul>
<p><strong>✅ Do:</strong></p>
<ul>
<li>Export before every major update</li>
<li>Test on backup first</li>
<li>Keep backups for 30 days</li>
<li>Verify imports completely</li>
<li>Use hex format for <code>ENCRYPTION_KEY</code></li>
</ul>
<hr>
<h2>📞 Need Help?</h2>
<p><strong>Migration issues?</strong></p>
<ul>
<li><a href="https://github.com/PrzemekSkw/totp-sync/discussions">GitHub Discussions</a></li>
<li><a href="https://github.com/PrzemekSkw/totp-sync/issues">Open an Issue</a></li>
<li>Email: skweresp@gmail.com</li>
</ul>
<p><strong>Include:</strong></p>
<ul>
<li>Source version (v0.3.0, v0.2.0, etc.)</li>
<li>Target version (v0.4.0)</li>
<li>Error messages</li>
<li>Steps already tried</li>
</ul>
<hr>
<h2>📚 Additional Resources</h2>
<ul>
<li><a href="https://claude.ai/chat/Installation-Guide">Installation Guide</a></li>
<li><a href="https://claude.ai/chat/Configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/Security">Security</a></li>
<li><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></li>
<li><a href="https://github.com/PrzemekSkw/totp-sync#-changelog">Changelog</a></li>
</ul>
<hr>
<p><strong>Last Updated:</strong> October 2024<br>
<strong>Applies to:</strong> v0.4.0-beta and later</p>
<hr>
<p><strong>Remember:</strong> Always export before updating! 💾</p></body></html># Migration Guide

Guide for migrating from older versions of TOTP Sync to v0.4.0 and later.

---

## ⚠️ Important Notice

**Version v0.4.0 introduces breaking changes in encryption!**

TOTP secrets encrypted with v0.3.0 or older **cannot be decrypted** in v0.4.0+ due to:
- Migration from CryptoJS to native Node.js crypto
- Change from AES-256-CBC to AES-256-GCM
- Different encryption format (added IV and authentication tags)

**You must export and re-import your data.**

---

## 🔄 Migration Path

### From v0.3.0 or older → v0.4.0+

**Time required:** 5-10 minutes  
**Difficulty:** Easy  
**Data loss risk:** None (if you follow steps)

---

## 📋 Migration Steps

### Step 1: Export Your Data (Old Version)

**Before updating**, export all your TOTP entries:

1. **Login to your current installation** (v0.3.0 or older)
2. **Go to Settings** (⚙️ icon in top right)
3. **Click "Export Entries"**
4. **Choose "JSON Format"** (recommended)
5. **Save the file** to a safe location

**Alternative:** Use URI format if you prefer
- Advantage: Compatible with other 2FA apps
- Disadvantage: Larger file size

**File example:** `totp-export-2024-10-29.json`

---

### Step 2: Backup Your Environment

**Critical:** Backup your configuration before updating!

```bash
# Backup .env file
cp .env .env.backup

# Backup database (if using PostgreSQL)
docker exec totp-sync-db pg_dump -U totp_user totp_sync > backup-pre-v0.4.0.sql

# Or backup SQLite file
docker cp totp-sync-backend:/data/totp-sync.db backup-pre-v0.4.0.db
```

Store these backups in a **safe location**.

---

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

---

### Step 4: Generate New Secrets

**v0.4.0 requires different secret generation!**

```bash
# Generate JWT Secret (same as before)
JWT_SECRET=$(openssl rand -base64 32)
echo "JWT_SECRET=$JWT_SECRET"

# Generate Encryption Key (NEW FORMAT - must be hex!)
ENCRYPTION_KEY=$(openssl rand -hex 16)
echo "ENCRYPTION_KEY=$ENCRYPTION_KEY"
```

**⚠️ Important:** 
- `ENCRYPTION_KEY` is now **hex format** (not base64)
- Must be exactly **32 characters** (16 bytes in hex)
- Old base64 keys will **NOT work**

---

### Step 5: Update .env File

Edit your `.env` file:

```bash
nano .env
```

**Required changes:**

```env
# Update these values
JWT_SECRET=your_new_jwt_secret_from_step4
ENCRYPTION_KEY=your_new_encryption_key_from_step4

# Optional: Choose database type (new in v0.4.0)
DATABASE_TYPE=postgresql  # or 'sqlite'

# If using SQLite (new option!)
SQLITE_PATH=/data/totp-sync.db

# If using PostgreSQL (existing)
DATABASE_URL=postgresql://totp_user:your_password@postgres:5432/totp_sync
```

**Save** and exit (Ctrl+X, Y, Enter).

---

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

---

### Step 7: Register New Account

**You must create a new account** because encryption changed:

1. Open http://localhost:5173
2. Click **"Register"**
3. Enter **email and password**
4. **Set up 2FA** (if enabled)
5. **Save backup codes** (important!)

---

### Step 8: Import Your Data

Now import your exported entries:

1. **Login** to your new account
2. **Go to Settings** → Import
3. **Choose your export file** from Step 1
4. **Select import mode:**
   - **Merge** - Add to existing entries (recommended for first import)
   - **Replace** - Delete all and import
5. **Click "Import"**

Wait for confirmation:
```
✅ Successfully imported X entries
```

---

### Step 9: Verify Everything Works

**Test your TOTP codes:**

1. Open an entry
2. Check the 6-digit code
3. Verify it matches your authenticator app (optional)
4. Test code refresh (wait 30 seconds)

**Test 2FA login:**

1. Logout
2. Login with email, password, and 2FA code
3. Verify you can access dashboard

---

### Step 10: Cleanup (Optional)

After verifying everything works:

```bash
# Remove old backups (after 1-2 weeks of testing)
rm .env.backup
rm backup-pre-v0.4.0.*

# Remove export file (keep encrypted backup)
# Encrypt it first:
gpg --symmetric --cipher-algo AES256 totp-export-2024-10-29.json
# Then delete original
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

---

### Problem: "Failed to decrypt secret"

**Cause:** Trying to use old encrypted data with new encryption

**Solution:**
1. Export data from old version (Step 1)
2. Delete old database: `docker compose down -v`
3. Restart with new version
4. Re-import data (Step 8)

---

### Problem: Import fails with "Invalid format"

**Cause:** Corrupted export file or wrong format

**Solution:**
1. Check export file is valid JSON
2. Try exporting again from old version
3. Use URI format instead of JSON

---

### Problem: Can't login to old version to export

**Cause:** Already updated to v0.4.0

**Solution:**

**If you have database backup:**
1. Rollback to v0.3.0:
```bash
git checkout v0.3.0-beta
docker compose down
docker compose up -d
```
2. Restore old database
3. Export entries
4. Update to v0.4.0 again

**If no backup:**
- Data is lost (cannot decrypt with new code)
- Must start fresh with v0.4.0

**Prevention:** Always export before major updates!

---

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

## 🔄 Database Migration (PostgreSQL ↔ SQLite)

**New in v0.4.0:** You can switch between databases!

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

**Note:** No automatic migration - always export/import!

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
- [ ] Old version stopped/removed
- [ ] Backups stored safely

---

## 📊 Version Comparison

| Feature | v0.3.0 | v0.4.0 |
|---------|--------|--------|
| Encryption | CryptoJS AES-256-CBC | Native crypto AES-256-GCM |
| Database | PostgreSQL only | PostgreSQL or SQLite |
| Node.js | 18 | 20 |
| Security audit | Some vulnerabilities | Zero vulnerabilities |
| Encryption key | Any format | Hex format (32 chars) |
| Data migration | N/A | Export/import required |

---

## 🎯 Best Practices

**1. Regular Exports**
```bash
# Weekly export script
#!/bin/bash
DATE=$(date +%Y%m%d)
# Login and export manually from web UI
# Save to: ~/backups/totp-export-$DATE.json
```

**2. Test Imports**
- Import to test account first
- Verify all codes work
- Then import to production

**3. Keep Multiple Backups**
- Export file (encrypted)
- Database backup
- `.env` file backup
- Store in 3 different locations

**4. Version Pinning**
```bash
# Stay on specific version
git checkout v0.4.0-beta

# Only update when ready
git checkout main
git pull
```

---

## 🚨 Common Mistakes

**❌ Don't:**
- Update without exporting first
- Reuse old `ENCRYPTION_KEY`
- Delete backups immediately
- Skip verification steps
- Use base64 for `ENCRYPTION_KEY` in v0.4.0

**✅ Do:**
- Export before every major update
- Test on backup first
- Keep backups for 30 days
- Verify imports completely
- Use hex format for `ENCRYPTION_KEY`

---

## 📞 Need Help?

**Migration issues?**
- [[GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)](https://github.com/PrzemekSkw/totp-sync/discussions)
- [[Open an Issue](https://github.com/PrzemekSkw/totp-sync/issues)](https://github.com/PrzemekSkw/totp-sync/issues)
- Email: totp.sync@gmail.com

**Include:**
- Source version (v0.3.0, v0.2.0, etc.)
- Target version (v0.4.0)
- Error messages
- Steps already tried

---

## 📚 Additional Resources

- [[Installation Guide](https://claude.ai/chat/Installation-Guide)](Installation-Guide)
- [[Configuration](https://claude.ai/chat/Configuration)](Configuration)
- [[Security](https://claude.ai/chat/Security)](Security)
- [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)
- [[Changelog](https://github.com/PrzemekSkw/totp-sync#-changelog)](https://github.com/PrzemekSkw/totp-sync#-changelog)

---

**Last Updated:** October 2024  
**Applies to:** v0.4.0-beta and later

---

**Remember:** Always export before updating! 💾