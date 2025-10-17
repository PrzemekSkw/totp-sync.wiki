# Import Guide

How to migrate from other 2FA applications to TOTP Sync.

## Supported Apps

- ✅ FreeOTP / FreeOTP+
- ✅ 2FAuth
- ✅ Google Authenticator (via export)
- ✅ Authy (manual)
- ✅ Any app that exports otpauth:// URIs

## From FreeOTP / FreeOTP+

FreeOTP+ supports export - perfect for TOTP Sync!

### Step 1: Export from FreeOTP+

1. Open FreeOTP+
2. Tap **⋮** (menu) → **Export**
3. Choose format:
   - **JSON** (recommended)
   - **Key URI list**
4. Save file

### Step 2: Import to TOTP Sync

**For JSON:**
1. Open TOTP Sync
2. Settings → Import/Export
3. Click **"Import JSON"**
4. Select your FreeOTP JSON file
5. Click **"Import"**

**For URI list:**
1. Open the exported .txt file
2. Copy all URIs
3. TOTP Sync → Import/Export → **"Import URI"**
4. Paste URIs
5. Click **"Import"**

✅ Done! All entries imported.

## From 2FAuth

### Step 1: Export from 2FAuth

1. Login to 2FAuth
2. Click **Settings** → **Data**
3. Click **"Export"**
4. Choose **JSON** format
5. Download file

### Step 2: Import to TOTP Sync

1. Open TOTP Sync
2. Settings → Import/Export
3. **"Import JSON"**
4. Select 2FAuth JSON file
5. Click **"Import"**

**Note:** Icons may not transfer - you can add them manually later.

## From Google Authenticator

Google Authenticator now supports export!

### Step 1: Export QR Code

1. Open Google Authenticator
2. Tap **⋮** → **Transfer accounts** → **Export accounts**
3. Select accounts to export
4. QR code appears

### Step 2: Method A - Scan QR

Unfortunately, TOTP Sync can't directly scan Google's QR yet.

Use Method B instead.

### Step 2: Method B - Manual Transfer

For each account:

1. On the service website (Gmail, GitHub, etc.)
2. Go to **Security Settings** → **2FA**
3. **Disable 2FA**
4. **Re-enable 2FA** → Scan new QR with TOTP Sync

Yes, it's tedious. Google doesn't make migration easy! 😔

## From Authy

Authy doesn't support export. Manual migration required.

### For Each Account:

1. Go to service website
2. Security → 2FA settings
3. Disable Authy
4. Re-enable 2FA with new QR code
5. Scan with TOTP Sync

**Tip:** Do 2-3 accounts per day to avoid lockouts.

## From otpauth:// URI

Have a raw URI? Easy!

### Example URI:
```
otpauth://totp/GitHub:user@email.com?secret=JBSWY3DPEHPK3PXP&issuer=GitHub
```

### Import:

1. TOTP Sync → Import/Export
2. **"Import URI"**
3. Paste URI
4. Click **"Import"**

## From QR Code Image

Have a screenshot of QR code?

### Method 1: Online Decoder

1. Go to https://zxing.org/w/decode (or similar)
2. Upload QR image
3. Copy the otpauth:// URI
4. Import URI to TOTP Sync

### Method 2: Manual Entry

1. Use QR decoder to get secret
2. TOTP Sync → **"+"** → Manual Entry
3. Enter service, account, secret
4. Add

## Troubleshooting

### "Invalid Format" Error

**For JSON:**
- Check file is valid JSON
- Try opening in text editor first

**For URI:**
- Must start with `otpauth://`
- Check for typos

### Codes Don't Match

**Check secret format:**
- Must be Base32 (A-Z, 2-7)
- Remove spaces

**Verify on original app first:**
- Compare codes side-by-side
- May need to wait 30 seconds for next code

### Some Entries Failed

Common reasons:
- Invalid secret format
- Missing required fields
- Duplicate entries

Check import log for details.

## Tips

### Test Before Deleting

1. Import to TOTP Sync
2. Verify codes work (test login)
3. Keep old app for 1 week
4. Then delete from old app

### Batch Import

Import multiple entries at once:
```
otpauth://totp/Service1:user?secret=SECRET1
otpauth://totp/Service2:user?secret=SECRET2
otpauth://totp/Service3:user?secret=SECRET3
```

Paste all at once!

### Backup After Import

After successful import:
1. Settings → Export → JSON
2. Save file somewhere safe
3. Store offline backup

## Next Steps

- [User Guide](User-Guide) - Learn to use TOTP Sync
- [FAQ](FAQ) - Common questions