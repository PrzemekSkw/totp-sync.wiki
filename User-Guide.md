# User Guide

Complete guide to using TOTP Sync v0.5.0-beta.

## 🚀 Getting Started

### First Time Setup

1. Open your TOTP Sync instance (e.g., http://localhost:5173)
2. Click **"Sign Up"**
3. Enter your email and password (minimum 8 characters)
4. **Optional:** Set up 2FA if required by your instance
   - Scan QR code with authenticator app
   - Save 10 backup codes in a safe place
   - Verify with 6-digit code
5. Click **"Create Account"** - you're in!

### Logging In

**Standard Login:**
1. Enter email and password
2. If 2FA enabled, enter 6-digit code from authenticator app
3. Or use a backup code if needed

**WebAuthn/Passkey Login (v0.5.0+):**
1. Click **"Login with Security Key"** or **"Login with Passkey"**
2. Authenticate with:
   - **Fingerprint** (Touch ID, Android biometrics)
   - **Face** (Face ID, Windows Hello)
   - **Security key** (YubiKey, USB key)
   - **Phone** (Scan QR code with your phone)
3. Done! No password needed 🎉

---

## 🔑 WebAuthn & Passkeys (NEW in v0.5.0)

### What is WebAuthn?

WebAuthn allows **passwordless login** using:
- 🔐 **Platform authenticators:** Touch ID, Face ID, Windows Hello
- 🔑 **Security keys:** YubiKey, Google Titan, USB keys
- 📱 **Cross-device:** Scan QR with phone to login from desktop

### Setting Up Your First Passkey

1. Go to **Settings** → **Security Keys**
2. Click **"Add Security Key"**
3. Give it a name (e.g., "YubiKey", "Touch ID", "My Phone")
4. Follow browser prompts:
   - Touch fingerprint sensor
   - Look at camera for Face ID
   - Insert and tap security key
   - Or scan QR with phone
5. ✅ Done! You can now login without password

### Managing Security Keys

**View Your Keys:**
- Settings → Security Keys
- See all registered authenticators
- View last used date

**Add Multiple Keys:**
- Register backup keys (recommended!)
- Example: YubiKey + Touch ID + Phone
- If one is lost, use another

**Remove a Key:**
1. Go to Settings → Security Keys
2. Click trash icon on key to remove
3. Confirm deletion

**Rename a Key:**
1. Click edit icon on key
2. Enter new name
3. Save

### Cross-Device Authentication

**Login from Desktop Using Phone:**
1. On desktop, click "Login with Passkey"
2. Select "Use a phone, tablet, or security key"
3. QR code appears
4. Scan with phone camera
5. Authenticate on phone (fingerprint/face)
6. Desktop logs in automatically! 📱💻

### WebAuthn Best Practices

✅ **DO:**
- Register multiple authenticators
- Use hardware keys for maximum security
- Keep backup keys available
- Name keys clearly ("Work YubiKey")

❌ **DON'T:**
- Rely on single authenticator only
- Share security keys
- Forget where keys are stored

---

## 📝 Managing TOTP Entries

### Adding Your First Entry

#### Method 1: Scan QR Code (Recommended)

1. Click **"+"** button (top right)
2. Select **"Scan QR Code"**
3. Allow camera access when prompted
4. Point camera at QR code from website
5. Entry automatically added! ✅

**Tips:**
- Good lighting helps scanning
- Hold camera steady
- Most 2FA QR codes work (Google, GitHub, etc.)

#### Method 2: Manual Entry

1. Click **"+"** button
2. Select **"Manual Entry"**
3. Fill in fields:
   - **Service/Issuer:** Website or app name (e.g., "GitHub")
   - **Account Name:** Your username or email
   - **Secret Key:** Base32 secret from website
   - **Algorithm:** Usually SHA1 (default)
   - **Digits:** Usually 6 (default)
   - **Period:** Usually 30 seconds (default)
4. Click **"Add Entry"**

#### Method 3: Import from File

See [Import & Export](#-import--export) section below.

### Viewing TOTP Codes

**Auto-Refresh:**
- Codes refresh automatically every 30 seconds
- Progress bar shows time remaining
- New code appears when timer reaches 0

**Copy Code:**
- Click on the 6-digit code to copy to clipboard
- ✅ "Copied!" confirmation appears
- Paste into website login

**Hide/Show Codes:**
- Click eye icon to toggle visibility
- Useful for privacy in public spaces
- Configure default in Settings

### Searching Entries

**Quick Search (v0.3.0+):**
1. Click 🔍 search icon in navbar
2. Search bar expands smoothly
3. Type to filter entries instantly
4. Searches both account names and issuers
5. Shows "X of Y" results counter
6. Click X to clear search

**Keyboard Shortcut:**
- Press `/` key to focus search
- Or `Ctrl + K` to open search

### Editing Entries

1. Click **⋮** (three dots) on entry card
2. Select **"Edit"**
3. Modify:
   - Service/Issuer name
   - Account name
   - Secret (if needed)
   - Algorithm, digits, period
4. Click **"Save Changes"**

### Deleting Entries

1. Click **⋮** (three dots)
2. Select **"Delete"**
3. Confirm deletion

**⚠️ Warning:** Deletion is permanent and cannot be undone!

**Best Practice:** Export backup before deleting important entries.

### Bulk Operations (v0.3.0+)

**Select Multiple Entries:**
1. Click checkbox on entries to select
2. Select multiple entries
3. Actions appear at top:
   - **Delete Selected** - Remove multiple entries
   - **Export Selected** - Export only selected

---

## 📥 Import & Export

### Exporting Your Data

1. Go to **Settings**
2. Scroll to **"Import/Export"** section
3. Click **"Export"**
4. Choose format:
   - **JSON** - Full backup with all metadata
   - **otpauth URI** - Compatible with other apps
   - **Encrypted JSON** - Password-protected backup
5. Save file securely

**When to Export:**
- ✅ Before major updates
- ✅ Weekly backups (recommended)
- ✅ Before switching devices
- ✅ Before deleting entries

### Importing Data

**Supported Formats:**
- ✅ JSON exports from TOTP Sync
- ✅ otpauth:// URIs (Google Authenticator, Authy, etc.)
- ✅ FreeOTP+ exports
- ✅ 2FAuth exports
- ✅ Aegis Authenticator exports
- ✅ andOTP exports

**Import Steps:**
1. Go to **Settings** → **Import/Export**
2. Click **"Import"**
3. Choose method:
   - **Upload File** - Select JSON/text file
   - **Paste URIs** - Paste otpauth:// links
4. Select import mode:
   - **Replace All** - Delete existing, import new
   - **Merge** - Keep existing, add new
5. Click **"Import"**
6. Review imported entries

**Import Tips:**
- Test with small batch first
- Export current data before importing
- Check for duplicates after merge
- Verify codes work after import

### Compatibility

**Export from TOTP Sync** → Import to:
- ✅ Google Authenticator
- ✅ Microsoft Authenticator  
- ✅ Authy
- ✅ 1Password
- ✅ Bitwarden
- ✅ Any app supporting otpauth:// URIs

**Import to TOTP Sync** ← Export from:
- ✅ Google Authenticator (via QR/export)
- ✅ Authy (via backup)
- ✅ FreeOTP+ (JSON export)
- ✅ 2FAuth (JSON export)
- ✅ Aegis (JSON/encrypted export)
- ✅ andOTP (JSON export)

---

## ⚙️ Settings

### Account Settings

**Email Address:**
- Your login email
- Cannot be changed (contact admin to change)

**Password:**
1. Click **"Change Password"**
2. Enter current password
3. Enter new password (min. 8 characters)
4. Confirm new password
5. Click **"Change Password"**

**Account Created:**
- Shows registration date
- Informational only

### Security Keys (NEW in v0.5.0)

**Manage WebAuthn Authenticators:**
- View all registered keys
- Add new security keys/passkeys
- Remove old keys
- Rename keys for easy identification
- See last used date

**Supported Authenticators:**
- 🖐️ Touch ID (Mac, iPhone, iPad)
- 👤 Face ID (iPhone, iPad)
- 🪟 Windows Hello (face/fingerprint)
- 🤖 Android biometrics
- 🔑 YubiKey (all models with FIDO2)
- 🔐 Google Titan Security Key
- 🔒 Any FIDO2/WebAuthn compatible key

### Two-Factor Authentication (TOTP)

**Enable 2FA for Your Account:**
1. Click **"Enable 2FA"**
2. Scan QR code with authenticator app:
   - Google Authenticator
   - Microsoft Authenticator
   - Authy
   - 1Password
   - Any TOTP app
3. Save 10 backup codes (IMPORTANT!)
4. Enter 6-digit code to verify
5. ✅ 2FA enabled

**Generate New Backup Codes:**
1. Click **"Generate New Codes"**
2. Enter current 2FA code
3. Save new backup codes
4. Old codes are invalidated

**Disable 2FA:**
1. Click **"Disable 2FA"**
2. Enter your password
3. Enter current 2FA code
4. Confirm action

**⚠️ Important:** Save backup codes! If you lose your authenticator app and have no backup codes, you'll need to reset your account.

### Appearance

**Theme:**
- 🌙 **Dark Mode** - Easy on the eyes
- ☀️ **Light Mode** - Bright and clear
- 🔄 **Auto** - Follows system preference

Toggle with theme button in navbar.

**Hide Codes by Default:**
- When enabled, codes are blurred until clicked
- Useful for:
  - Working in public spaces
  - Screen sharing
  - Taking screenshots
- Toggle in Settings

**Auto-Hide After 10 Seconds:**
- Codes automatically hide after 10 seconds
- Security feature for public spaces
- Can be disabled in Settings

### Import/Export

See [Import & Export](#-import--export) section above.

### Danger Zone

**Log Out:**
- Signs you out from current device
- Your data remains saved on server
- Requires login to access again

**Delete Account:**
- ⚠️ Permanently deletes your account
- ⚠️ All TOTP entries will be lost
- ⚠️ Cannot be undone
- Export your data first!

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `/` | Focus search bar |
| `Ctrl + K` | Open search |
| `Ctrl + N` | Add new entry |
| `Ctrl + ,` | Open settings |
| `Esc` | Close modals/search |
| `Ctrl + E` | Export data |
| `Ctrl + I` | Import data |

---

## 💡 Tips & Best Practices

### Security

**1. Use WebAuthn When Possible**
- ✅ Most secure login method
- ✅ No password to steal or phish
- ✅ Hardware-backed security
- Register both YubiKey + biometrics as backup

**2. Enable 2FA on Your Account**
- Extra layer of security for TOTP Sync itself
- Protects your TOTP codes with 2FA
- Save backup codes safely

**3. Regular Backups**
- Export weekly to encrypted file
- Store backups in password manager
- Keep one copy offline (USB drive)

**4. Strong Passwords**
- Use unique password for TOTP Sync
- Minimum 12+ characters
- Use password manager
- Never reuse passwords

### Organization

**1. Use Clear, Descriptive Names**

✅ Good examples:
- "GitHub - work@company.com"
- "Gmail - personal"
- "AWS Root - production"
- "Coinbase - trading"

❌ Bad examples:
- "Account 1"
- "My 2FA"
- "Token"

**2. Consistent Naming**
- Service first, then account: "GitHub - username"
- Or account first: "work@email - GitHub"
- Pick one style and stick to it

**3. Search-Friendly**
- Include company/service name
- Include email or username
- Makes searching fast and easy

### Workflow

**1. Test Before Removing**
- Always verify code works on target site
- Check backup codes are saved
- Then remove from old app

**2. Verify After Import**
- Test a few random codes
- Ensure they work on actual websites
- Check nothing was corrupted

**3. Document Important Entries**
- Add notes in separate file
- Which account for which service
- Recovery email addresses
- Account creation dates

**4. Use Bulk Operations**
- Select multiple entries to delete old ones
- Export specific groups of entries
- Organize before importing

### Privacy

**1. Use Auto-Hide in Public**
- Enable "Hide codes by default"
- Prevents shoulder surfing
- Automatically hides after 10 seconds

**2. Lock Your Screen**
- Don't leave TOTP Sync open unattended
- Use screen lock when away
- Logout from shared computers

**3. HTTPS Only**
- Always access via HTTPS in production
- Use reverse proxy with SSL certificate
- WebAuthn requires HTTPS (except localhost)

---

## 🐛 Troubleshooting

### Login Issues

**Can't login with password:**
- Check email spelling (case-sensitive)
- Verify password is correct
- Try "Forgot Password" link
- Check if 2FA is enabled (need code)

**2FA code not working:**
- Check time on your device (must be synced)
- Try backup code instead
- Wait for next code (codes change every 30 seconds)
- Make sure you're using the right authenticator app

**WebAuthn not working:**
1. Ensure using HTTPS (required, except localhost)
2. Check browser supports WebAuthn (Chrome, Firefox, Safari, Edge)
3. Verify authenticator is registered
4. Try different authenticator
5. Check browser permissions
6. Clear browser cache and try again

### Entry Issues

**Codes not working on website:**
- Check secret key is correct
- Verify algorithm (usually SHA1)
- Check digits count (usually 6)
- Ensure period is 30 seconds
- Time must be synced on device

**Can't scan QR code:**
- Ensure good lighting
- Hold camera steady
- Try manual entry instead
- QR code might be expired
- Check camera permissions

**Entry disappeared:**
- Check search filter (might be hiding it)
- Check if accidentally deleted
- Restore from backup export

### Import/Export Issues

**Import fails:**
- Verify file format is correct
- Check file isn't corrupted
- Try smaller batch
- Check for invalid characters in secrets

**Export file empty:**
- Make sure you have entries
- Try different export format
- Check browser download settings

### Performance

**App loading slow:**
- Too many entries? (try searching/filtering)
- Clear browser cache
- Check server resources
- Restart Docker containers

**Codes not refreshing:**
- Check internet connection
- Verify server is running
- Refresh page (F5)
- Check browser console for errors

### General Issues

**White screen/App crashes:**
1. Clear browser cache
2. Try incognito/private mode
3. Check browser console (F12)
4. Verify all Docker containers running
5. Check logs: `docker compose logs -f`

**Settings not saving:**
- Check internet connection
- Verify authentication token
- Try logging out and back in
- Check server logs for errors

**WebAuthn setup fails:**
- Ensure HTTPS (required in production)
- Check RP_ID matches domain
- Verify ORIGIN is correct
- Browser must support WebAuthn
- Try different authenticator

---

## 📱 Mobile Web Usage

### Using on Phone/Tablet

**Responsive Design:**
- Works on all screen sizes
- Touch-friendly interface
- Swipe gestures supported

**Tips for Mobile:**
1. Add to home screen for app-like experience
2. Use WebAuthn with fingerprint/face
3. Enable auto-hide for security
4. Use search to quickly find entries
5. Portrait mode recommended

**iOS Safari:**
- Supports Face ID/Touch ID via WebAuthn
- Add to home screen: Share → Add to Home Screen
- Full-screen app experience

**Android Chrome:**
- Supports fingerprint via WebAuthn
- Add to home screen: Menu → Add to Home Screen
- PWA-like experience

---

## 🔒 Security Best Practices

### Account Security

**Multi-Layer Protection:**
1. Strong unique password
2. Enable 2FA on TOTP Sync account
3. Register multiple WebAuthn keys
4. Keep backup codes safe
5. Regular password changes

### Data Protection

**Encryption:**
- TOTP secrets encrypted with AES-256-GCM
- Encryption key in environment variables
- Never stored in plaintext
- Secure at rest and in transit

**Backups:**
- Export encrypted backups
- Store in password manager
- Keep offline copy on USB
- Test restores periodically

### Access Control

**When to Logout:**
- Shared/public computers
- End of work session
- Compromised session suspected
- When traveling

**Session Management:**
- 30-day JWT tokens (default)
- Can revoke by changing password
- WebAuthn keys can be individually removed

### Recovery

**Backup Codes:**
- Print and store securely
- Use only when authenticator unavailable
- Generate new after use
- Keep separate from device

**WebAuthn Recovery:**
- Register 2+ keys (YubiKey + biometrics)
- Keep backup key in safe place
- Don't rely on single authenticator
- Test backup keys work

---

## 🎓 Advanced Usage

### Command Line

**Docker Commands:**
```bash
# View logs
docker compose logs -f

# Restart containers
docker compose restart

# Stop application
docker compose down

# Update to latest version
git pull && docker compose up -d --build

# Backup database
docker compose exec postgres pg_dump -U totp_user totp_sync > backup.sql

# Restore database
docker compose exec -T postgres psql -U totp_user totp_sync < backup.sql
```

### API Usage

**Get TOTP Entries:**
```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  http://localhost:3000/api/entries
```

**Add Entry:**
```bash
curl -X POST -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"GitHub","issuer":"GitHub","secret":"YOURSECRET"}' \
  http://localhost:3000/api/entries
```

### Environment Customization

**Force 2FA During Registration:**
```yaml
REQUIRE_2FA_ON_REGISTER: "true"
```

**Disable New Registrations:**
```yaml
ALLOW_REGISTRATION: "false"
```

**WebAuthn Configuration:**
```yaml
RP_NAME: "My TOTP Sync"
RP_ID: "totp.example.com"
ORIGIN: "https://totp.example.com"
```

---

## ❓ FAQ

**Q: What's the difference between 2FA and WebAuthn?**
A: 2FA (TOTP) uses time-based codes from authenticator app. WebAuthn uses hardware keys or biometrics for passwordless login. You can use both!

**Q: Can I use the same TOTP entry on multiple devices?**
A: Yes! TOTP Sync syncs across all your devices. Just login and your entries appear.

**Q: What happens if I lose my WebAuthn key?**
A: Register multiple keys as backup! If you lose access to all keys, use password + 2FA to login and register new key.

**Q: Are my TOTP secrets secure?**
A: Yes! Encrypted with AES-256-GCM, encryption key in environment variables, never stored in plaintext.

**Q: Can I self-host on Raspberry Pi?**
A: Yes! Docker Compose works on ARM devices. Use SQLite for better performance on Pi.

**Q: Does it work offline?**
A: Web app needs internet for sync. Codes generate client-side, so brief offline works. Native mobile apps (v1.0.0+) will have full offline mode.

**Q: How do I migrate from Google Authenticator?**
A: Export from Google Authenticator (QR codes), scan each QR in TOTP Sync, or use "Transfer accounts" feature.

**Q: What's the difference between SQLite and PostgreSQL?**
A: PostgreSQL: multi-user, production. SQLite: single-user, simpler. Choose based on needs.

---

## 📚 Additional Resources

- **GitHub:** [github.com/PrzemekSkw/totp-sync](https://github.com/PrzemekSkw/totp-sync)
- **Issues:** Report bugs and request features
- **Discussions:** Ask questions and share tips
- **Wiki:** Extended documentation
- **Changelog:** See all version updates

---

## 💬 Getting Help

**Need Support?**
1. Check this guide first
2. Search [GitHub Issues](https://github.com/PrzemekSkw/totp-sync/issues)
3. Check [GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)
4. Open new issue with details

**Provide When Asking:**
- TOTP Sync version (v0.5.0-beta)
- Browser and version
- Operating system
- Steps to reproduce issue
- Error messages/logs
- Screenshots if applicable

---

**Version:** v0.5.0-beta  
**Last Updated:** November 2024

<p align="center">
  Made with ❤️ by <a href="https://github.com/PrzemekSkw">PrzemekSkw</a>
</p>