# User Guide

Complete guide to using TOTP Sync.

## ⚠️ Important Notice

**DO NOT enable 2FA in Settings** - login with 2FA is currently broken. This will be fixed in future versions.

## Getting Started

### First Time Setup

1. Open http://localhost:5173 (or your server IP)
2. Click **"Sign Up"**
3. Enter email and password (min. 8 characters)
4. Click **"Sign Up"** - you're logged in!

## Adding Your First TOTP Entry

### Method 1: Scan QR Code

1. Click **"+"** button (top right)
2. Select **"Scan QR Code"** 
3. Allow camera access
4. Point camera at QR code
5. Entry automatically added!

**Note:** QR scanning works best in good lighting.

### Method 2: Manual Entry

1. Click **"+"** button
2. Select **"Manual Entry"**
3. Fill in:
   - **Service:** Website/app name (e.g., "GitHub")
   - **Account:** Your username/email
   - **Secret:** The secret key (Base32 format)
4. Click **"Add"**

### Method 3: Import from File

See [Import Guide](Import-Guide).

## Managing Entries

### View TOTP Codes

- Codes refresh automatically every 30 seconds
- Progress bar shows time remaining
- Click **eye icon** to reveal hidden codes (if enabled)

### Edit Entry

1. Click **⋮** (three dots) on entry
2. Select **"Edit"**
3. Change name, icon, or group
4. Click **"Save"**

### Delete Entry

1. Click **⋮** (three dots)
2. Select **"Delete"**
3. Confirm deletion

**⚠️ Warning:** Deletion is permanent!

### Copy Code

Click on the 6-digit code to copy to clipboard.

## Import & Export

### Export Your Data

1. Click **Settings** (gear icon)
2. Scroll to **"Import/Export"**
3. Choose format:
   - **JSON** - Full backup with all data
   - **URI** - Compatible with other apps

### Import Data

See detailed [Import Guide](Import-Guide).

## Settings

### Account Settings

- **Email:** Your login email (cannot be changed)
- **Password:** Click "Change Password"

### Two-Factor Authentication

**⚠️ DO NOT ENABLE** - Currently broken!

When fixed, this will add extra security to your account.

### Appearance

**Dark Mode:**
- Toggle dark/light theme
- Automatic based on system preference

**Hide Codes by Default:**
- When enabled, codes are hidden until clicked
- Useful for privacy in public

### Danger Zone

**Log Out:**
- Signs you out from the application
- Your data remains saved

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + K` | Search entries |
| `Ctrl + N` | New entry |
| `Ctrl + ,` | Open settings |
| `/` | Focus search |

## Tips & Tricks

### 1. Organize with Names

Use clear, descriptive names:
- ✅ "GitHub - work"
- ✅ "Gmail - personal"
- ❌ "Account 1"

### 2. Test Before Deleting

Before removing an entry:
1. Verify it works on the target site
2. Take a screenshot of QR/secret
3. Then delete

### 3. Regular Backups

Export your data weekly:
```bash