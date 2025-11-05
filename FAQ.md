# Frequently Asked Questions (FAQ)

Common questions about TOTP Sync v0.5.0-beta.

## 📱 General

### What is TOTP Sync?

TOTP Sync is a self-hosted two-factor authentication (2FA) application. It generates time-based one-time passwords (TOTP) for securing your online accounts, similar to Google Authenticator or Authy, but you host it yourself with additional features like WebAuthn/passkey support and cross-device sync.

### Why self-host instead of using Google Authenticator?

**Advantages:**
- ✅ Sync across devices (web-based, mobile apps planned)
- ✅ WebAuthn/passwordless login support
- ✅ No vendor lock-in
- ✅ Full control of your data
- ✅ Easy backup and restore
- ✅ Import/Export capabilities
- ✅ Search and filtering
- ✅ Bulk operations
- ✅ Dark mode and modern UI

### Is it safe?

Yes, when properly configured:
- All TOTP secrets are encrypted with AES-256-GCM in database
- WebAuthn provides phishing-resistant authentication
- Passwords hashed with bcrypt
- No data sent to third parties
- Runs entirely on your infrastructure
- Open source for security audits

**Important:** Use HTTPS in production and keep `.env` secrets secure!

### Is there a mobile app?

Not yet. Native mobile apps for Android and iOS are planned:
- **v1.0.0** - Android app (Q2 2027)
- **v1.1.0** - iOS app (Q4 2027)

Currently, you can:
- Access via mobile browser
- Add to home screen (PWA-like experience)
- Use WebAuthn with fingerprint/Face ID

### Can I use it offline?

The web app requires internet connection for sync, but codes generate client-side so brief offline works. Future mobile apps (v1.0.0+) will have full offline mode with local encrypted cache.

---

## 🔑 WebAuthn & Passkeys (NEW in v0.5.0)

### What is WebAuthn/Passkey?

WebAuthn allows **passwordless login** using:
- 🖐️ Biometrics (Touch ID, Face ID, fingerprint)
- 🪟 Windows Hello (face/fingerprint)
- 🔑 Hardware security keys (YubiKey, Google Titan)
- 📱 Your phone as authenticator

It's more secure than passwords because it's phishing-resistant and uses public-key cryptography.

### How do I set up WebAuthn?

1. Login to TOTP Sync with password
2. Go to **Settings** → **Security Keys**
3. Click **"Add Security Key"**
4. Choose a name (e.g., "YubiKey", "Touch ID")
5. Follow browser prompts to authenticate
6. Done! You can now login without password

See [WebAuthn Setup Guide](WebAuthn-Setup) for details.

### Can I login without a password?

Yes! After registering a passkey/security key:
1. Go to login page
2. Click **"Login with Passkey"** or **"Use Security Key"**
3. Authenticate with fingerprint/face/key
4. Done! No password needed

### What devices support WebAuthn?

**Platform Authenticators:**
- ✅ macOS (Touch ID)
- ✅ iOS/iPadOS (Face ID, Touch ID)
- ✅ Windows 10/11 (Windows Hello)
- ✅ Android 9+ (fingerprint, face)

**Hardware Keys:**
- ✅ YubiKey (all FIDO2 models)
- ✅ Google Titan Security Key
- ✅ Any FIDO2/WebAuthn compatible key

**Browsers:**
- ✅ Chrome 67+
- ✅ Firefox 60+
- ✅ Safari 13+
- ✅ Edge 18+

### Can I use my phone to login from desktop?

Yes! Cross-device authentication:
1. On desktop, click "Login with Passkey"
2. Select "Use a phone, tablet, or security key"
3. QR code appears
4. Scan with phone camera
5. Authenticate on phone
6. Desktop logs in automatically

Requires both devices to have Bluetooth enabled.

### What if I lose my security key?

Register multiple authenticators as backup! Example:
- Primary: YubiKey
- Backup: Touch ID on Mac
- Emergency: Phone biometrics

If you lose all authenticators, you can still login with password + 2FA code.

### Does WebAuthn replace 2FA?

No, they're different:
- **WebAuthn:** Passwordless *login* to TOTP Sync
- **2FA (TOTP):** Extra protection for your TOTP Sync *account*

You can (and should) use both:
1. Login with passkey (no password)
2. If enabled, enter 2FA code from authenticator app

### Does WebAuthn require HTTPS?

Yes, in production. HTTPS is required for WebAuthn except on `localhost`.

For testing: `localhost` works with HTTP.
For production: Must use HTTPS with valid certificate.

---

## 🔐 Two-Factor Authentication (2FA)

### Can I enable 2FA in Settings now?

**Yes!** 2FA is working correctly in v0.5.0-beta. The previous issues have been fixed.

You can now safely:
- Enable 2FA during registration (if required)
- Enable/disable 2FA in Settings
- Generate new backup codes
- Use backup codes for login

### Why does my instance require 2FA during registration?

Your admin configured `REQUIRE_2FA_ON_REGISTER="true"`. This forces all users to set up 2FA during registration for enhanced security.

If you want optional 2FA, admin needs to change to `"false"`.

### What's the difference between 2FA and WebAuthn?

**2FA (TOTP):**
- Protects your TOTP Sync *account*
- Uses authenticator app (Google Authenticator, Authy)
- Time-based 6-digit codes
- Optional (unless admin requires it)

**WebAuthn:**
- Changes *how you login* to TOTP Sync
- Uses biometrics or security keys
- No password needed
- Phishing-resistant

Example workflow:
1. Login with passkey (WebAuthn) ← no password!
2. Enter 2FA code (if enabled) ← extra security

### What happens if I lose my authenticator app?

Use one of your 10 backup codes to login. Each code works once.

**If you have no backup codes:**
- You'll need to reset your account (data loss)
- Always save backup codes in secure location!

### Can I generate new backup codes?

Yes! In Settings:
1. Go to **Two-Factor Authentication**
2. Click **"Generate New Backup Codes"**
3. Enter current 2FA code to verify
4. Save new codes (old codes are invalidated)

---

## 💾 Installation & Setup

### What are the system requirements?

**Minimum:**
- 2GB RAM
- 500MB disk space
- Docker & Docker Compose
- Linux/macOS/Windows with WSL2

**Recommended:**
- 4GB RAM
- Raspberry Pi 4 or better
- SSD storage

**For WebAuthn:**
- HTTPS in production (reverse proxy with SSL)
- Modern browser with WebAuthn support

### Can I run it on Raspberry Pi?

Yes! Works great on Raspberry Pi 3B+ or newer.

Recommendation: Use SQLite instead of PostgreSQL for better performance on Pi:
```env
DATABASE_TYPE=sqlite
SQLITE_PATH=/data/totp-sync.db
```

Note: Initial Docker build takes ~10-15 minutes on Pi.

### Do I need a domain name?

**For local/LAN use:** No
- Access via `http://localhost:5173`
- Or `http://192.168.1.X:5173`

**For internet access:** Yes
- Need domain for HTTPS
- HTTPS required for WebAuthn in production

### How do I set up HTTPS?

Use reverse proxy (recommended):
1. Install Nginx/Caddy/Traefik
2. Get SSL certificate (Let's Encrypt)
3. Configure proxy to forward to port 5173
4. Update WebAuthn environment variables:
```env
RP_ID="yourdomain.com"
ORIGIN="https://yourdomain.com"
```

See [Configuration](Configuration#reverse-proxy-setup) for details.

### Can I change the port?

Yes. Edit `docker-compose.yml`:
```yaml
web:
  ports:
    - "8080:80"  # Change 5173 to 8080
```

Then update `ORIGIN` if using WebAuthn.

### What database should I use?

**PostgreSQL** (default):
- ✅ Multi-user support
- ✅ Production-ready
- ✅ Concurrent access
- ✅ Better for multiple users

**SQLite**:
- ✅ Simpler setup
- ✅ Single file database
- ✅ Better for Raspberry Pi
- ✅ Easier backups
- ✅ Good for personal use

Choose based on your needs!

---

## 📚 Usage

### How do I add TOTP entries?

Three methods:

**1. Scan QR Code** (easiest)
- Click **"+"** button
- Select "Scan QR Code"
- Point camera at QR code

**2. Manual Entry**
- Click **"+"** button
- Select "Manual Entry"
- Enter service name, account, and secret key

**3. Import from File**
- Settings → Import/Export
- Upload JSON or paste otpauth:// URIs
- Choose "Merge" or "Replace All"

### How do I search for entries?

**v0.3.0+** has live search:
1. Click 🔍 icon in navbar (or press `/`)
2. Type to filter instantly
3. Searches both account names and issuers
4. Shows "X of Y" results counter

### Can I organize entries into categories?

Not yet. Categories, groups, and tags are planned for **v0.6.0-beta** (Q1 2025).

Current workaround: Use naming convention like "GitHub - work" or "Personal - Gmail".

### How do I backup my data?

**Method 1: Export (Recommended)**
```
Settings → Import/Export → Export
```
Choose format:
- **JSON** - Full backup
- **otpauth URI** - Compatible with other apps
- **Encrypted JSON** - Password-protected

Save file securely offline.

**Method 2: Database Backup**

**PostgreSQL:**
```bash
docker compose exec postgres pg_dump -U totp_user totp_sync > backup.sql
```

**SQLite:**
```bash
docker compose exec backend cat /data/totp-sync.db > backup.db
```

**Method 3: Full Docker Backup**
```bash
# Backup .env
cp .env .env.backup

# Backup volumes
docker run --rm \
  -v totp-sync_postgres_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/db-backup.tar.gz /data
```

### How do I restore from backup?

**From JSON Export:**
```
Settings → Import/Export → Import
```

**From Database Backup:**

**PostgreSQL:**
```bash
cat backup.sql | docker compose exec -T postgres psql -U totp_user totp_sync
```

**SQLite:**
```bash
docker compose down
cat backup.db > ./data/totp-sync.db
docker compose up -d
```

### Codes don't match the website?

**Most common cause: Time sync issue**

Check time synchronization:
```bash
timedatectl status
```

Time must be accurate. If off by >30 seconds, codes won't work.

Fix:
```bash
sudo timedatectl set-ntp true
```

**Other causes:**
- Wrong secret key (re-scan QR code)
- Wrong algorithm (should be SHA1)
- Wrong digits (should be 6)
- Wrong period (should be 30 seconds)

### Can I use the same account on multiple devices?

Yes! TOTP Sync syncs across all devices:
1. Login from any device (computer, phone, tablet)
2. Your entries automatically sync
3. Changes appear on all devices

Just access the same server URL from different devices.

---

## 🔒 Security

### What encryption is used?

**v0.5.0-beta encryption:**
- **TOTP Secrets:** AES-256-GCM (authenticated encryption)
- **Passwords:** bcrypt (cost factor 12)
- **JWT Tokens:** HS256
- **WebAuthn:** FIDO2 public-key cryptography

**v0.3.0 and earlier** used AES-256-CBC (less secure).

### What happens if I lose my encryption key?

**All TOTP secrets are permanently lost.**

The `ENCRYPTION_KEY` cannot be recovered. Always backup your `.env` file securely!

Without encryption key:
- ❌ Can't decrypt TOTP secrets
- ❌ Can't access your codes
- ❌ Must re-add all accounts

### Can someone steal my TOTP secrets from the database?

No, if properly configured:
- Secrets encrypted with AES-256-GCM
- Even with database access, secrets unreadable without key
- Passwords hashed (bcrypt, cannot be reversed)
- Encryption key in `.env` file (separate from database)

Attacker needs:
1. Database access
2. Your `ENCRYPTION_KEY` from `.env`
3. Your password to login

### Should I expose this to the internet?

Only with proper security:
- ✅ HTTPS (reverse proxy with SSL certificate)
- ✅ Strong unique passwords
- ✅ Firewall configured
- ✅ Regular updates
- ✅ WebAuthn enabled (phishing-resistant)
- ✅ 2FA enabled on accounts
- ✅ Monitor access logs

**Never expose without HTTPS!** Credentials sent in plaintext without HTTPS.

### Is WebAuthn more secure than passwords?

Yes! WebAuthn is:
- ✅ **Phishing-resistant** - Credentials bound to domain
- ✅ **No passwords to steal** - Uses public-key cryptography
- ✅ **Hardware-backed** - Keys stored in secure element
- ✅ **No password reuse** - Each site gets unique credential
- ✅ **MFA built-in** - Possession + biometric/PIN

Passwords can be:
- Phished
- Stolen in breaches
- Reused across sites
- Guessed/brute-forced

### What if my server gets hacked?

**With proper security:**
1. Secrets still encrypted (need `ENCRYPTION_KEY`)
2. Passwords still hashed (can't reverse)
3. WebAuthn keys stored on your device (not server)

**Defense in depth:**
- Strong passwords
- WebAuthn enabled
- 2FA enabled
- Firewall rules
- Regular security updates
- Access log monitoring
- Backup encryption keys offline

### Can I disable new user registrations?

Yes! After creating your account:

```env
ALLOW_REGISTRATION=false
```

Restart containers:
```bash
docker compose down
docker compose up -d
```

Now only existing users can login. New signups disabled.

---

## 🔧 Technical

### What database does it use?

**Two options** (v0.4.0+):

**PostgreSQL 16** (default):
- Full ACID compliance
- Multi-user support
- Production-ready
- Better for teams

**SQLite 3**:
- Single file database
- Simpler setup
- Better for Raspberry Pi
- Good for personal use

Choose in `.env`:
```env
DATABASE_TYPE=postgresql  # or sqlite
```

### Can I switch from PostgreSQL to SQLite?

Yes, but data won't migrate automatically:
1. Export all entries (JSON)
2. Change `DATABASE_TYPE=sqlite` in `.env`
3. Restart: `docker compose down && docker compose up -d`
4. Import entries

### What encryption algorithm is used?

**v0.4.0-beta+:**
- AES-256-GCM (Galois/Counter Mode)
- Authenticated encryption
- 96-bit IV (random per encryption)
- 128-bit authentication tag
- Node.js native crypto module

**v0.3.0 and earlier:**
- AES-256-CBC (less secure)
- CryptoJS library (deprecated)

**Migration:** v0.4.0 breaks compatibility. Must re-add entries.

### How are secrets stored?

```
plaintext secret 
  → AES-256-GCM encrypt (with random IV)
  → base64 encode
  → PostgreSQL/SQLite
```

Encryption key from `ENCRYPTION_KEY` in `.env` (32 hex characters).

Format: `iv:encryptedData:authTag` (all base64)

### Can I migrate to a different server?

Yes:
1. **Export entries** from old server (JSON)
2. **Backup `.env`** file (critical!)
3. Setup new server with **same secrets**:
   - Same `ENCRYPTION_KEY`
   - Same `JWT_SECRET`
   - Can change `POSTGRES_PASSWORD`
4. **Import entries** on new server

**Critical:** Use same `ENCRYPTION_KEY` or secrets won't decrypt!

### What ports does it use?

- **5173** - Web interface (Vite dev server)
- **3000** - Backend API (Express)
- **5432** - PostgreSQL (internal Docker network only)

External access only needs 5173 (or custom port).

### Can I run multiple instances?

Not recommended with shared database - would conflict.

Options:
1. **One instance, multiple users** (recommended)
   - Each user has own account
   - Separate data per user
2. **Multiple instances, separate databases**
   - Each instance has own `.env` and database
   - Different ports/domains

### Does it work behind a reverse proxy?

Yes! Tested with:
- ✅ Nginx
- ✅ Nginx Proxy Manager
- ✅ Caddy
- ✅ Traefik
- ✅ HAProxy

Configure WebAuthn properly:
```env
RP_ID="yourdomain.com"  # Your domain
ORIGIN="https://yourdomain.com"  # Full URL
```

See [Reverse Proxy Guide](Configuration#reverse-proxy).

---

## 🐛 Troubleshooting

### White screen after login

**Fix 1: Clear local storage**
1. Press F12 (browser console)
2. Type: `localStorage.clear()`
3. Press Enter
4. Refresh page (F5)

**Fix 2: Clear cache**
1. Clear browser cache
2. Try incognito/private mode

**Fix 3: Check logs**
```bash
docker compose logs -f
```

### "Registration failed" error

**Check:**
1. Email format valid
2. Password min 8 characters
3. If 2FA required: QR code scanned, code entered correctly
4. Database running: `docker compose ps`

See [Troubleshooting](Troubleshooting#registration-issues).

### WebAuthn not working

**Requirements:**
- ✅ HTTPS (except localhost)
- ✅ `RP_ID` matches domain
- ✅ `ORIGIN` is full URL
- ✅ Modern browser (Chrome 67+, Firefox 60+, Safari 13+)

**Fixes:**
1. Check browser WebAuthn support
2. Verify HTTPS is working
3. Clear browser cache
4. Try different authenticator
5. Check browser permissions (allow)

**Localhost testing:**
```env
RP_ID="localhost"
ORIGIN="http://localhost:5173"
```

### Can't access from other devices on LAN

**Fix 1: Firewall**
```bash
sudo ufw allow 5173
```

**Fix 2: Check binding**
Vite binds to `0.0.0.0` by default (already configured).

**Fix 3: Use IP address**
Access via `http://192.168.1.X:5173` (not localhost).

### Database connection failed

**Check PostgreSQL status:**
```bash
docker compose logs postgres
```

**Recreate database (⚠️ DELETES DATA):**
```bash
docker compose down -v
docker compose up -d
```

**If using SQLite:**
Check file permissions on `./data/totp-sync.db`.

### Import fails

**Check:**
- File format correct (JSON or otpauth URIs)
- File not corrupted
- Secrets valid (Base32 format)
- Try smaller batch

**For otpauth URIs:**
- Each URI on new line
- Format: `otpauth://totp/Service:account?secret=...`

### Codes generating but not working

1. **Check time sync** (most common):
   ```bash
   timedatectl status
   ```
2. **Verify secret** - Re-scan QR code
3. **Check algorithm** - Should be SHA1
4. **Check period** - Should be 30 seconds

---

## 🤝 Contributing

### How can I contribute?

Multiple ways:
- 🐛 [Report bugs](https://github.com/PrzemekSkw/totp-sync/issues)
- 💡 [Request features](https://github.com/PrzemekSkw/totp-sync/discussions)
- 🔧 [Submit pull requests](https://github.com/PrzemekSkw/totp-sync/pulls)
- 📖 [Improve documentation](https://github.com/PrzemekSkw/totp-sync/wiki)
- 🌐 Translate to other languages (v0.10.0)
- ⭐ Star the project!
- 💬 Help others in Discussions

See [Contributing Guide](CONTRIBUTING.md).

### Can I donate/sponsor?

Yes! Support development:
- 💝 [GitHub Sponsors](https://github.com/sponsors/PrzemekSkw)
- ☕ [Buy Me a Coffee](https://buymeacoffee.com/przemekskw)
- 💰 [PayPal](https://paypal.me/przemekskw)

Your support helps:
- Dedicate more time to development
- Add features faster
- Reach mobile app development sooner
- Cover infrastructure costs

### When will feature X be added?

Check [Roadmap](Roadmap) for planned features and timelines.

**Next releases:**
- **v0.6.0** (Q1 2025) - Categories, tags, notes, favorites
- **v0.7.0** (Q2 2025) - UI improvements, icons
- **v0.8.0** (Q3 2025) - Browser extension, export improvements
- **v1.0.0** (Q2 2027) - Android app 🎉

### Is this production-ready?

**Current status: Beta (v0.5.0-beta)**

Safe to use but:
- ✅ Core features stable
- ✅ Security audited
- ✅ Encryption strong
- 🟡 Some features still in development
- 🟡 Breaking changes possible before v1.0.0
- 🟡 Backup regularly

**Recommendations:**
- ✅ Use for personal projects
- ✅ Use behind firewall
- ✅ Test thoroughly before production
- ⚠️ Not recommended for large teams yet
- 📱 Wait for v1.0.0 for mobile apps

---

## 📞 Still Have Questions?

- 📖 [User Guide](User-Guide) - Complete documentation
- 🔧 [Troubleshooting](Troubleshooting) - Common issues
- 💬 [GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions) - Ask community
- 🐛 [GitHub Issues](https://github.com/PrzemekSkw/totp-sync/issues) - Report bugs

---

**Version:** v0.5.0-beta  
**Last Updated:** November 2024

<p align="center">
  Made with ❤️ by <a href="https://github.com/PrzemekSkw">PrzemekSkw</a>
</p>
