# Troubleshooting

Common issues and solutions for TOTP Sync v0.5.0-beta.

## 🔐 WebAuthn Issues (NEW)

### WebAuthn not working

**Error:** "WebAuthn is not available" or nothing happens when clicking passkey login

**Requirements Check:**
1. **HTTPS required** (except localhost)
   - Production: Must use HTTPS
   - Testing: `localhost` works with HTTP
2. **Browser support** - Chrome 67+, Firefox 60+, Safari 13+, Edge 18+
3. **Environment variables set**:
```env
RP_ID="yourdomain.com"          # Your domain (no protocol/port)
ORIGIN="https://yourdomain.com"  # Full URL with protocol
```

**Solutions:**

**1. Check HTTPS:**
```bash
# Test if HTTPS works
curl -I https://yourdomain.com

# For localhost testing
RP_ID="localhost"
ORIGIN="http://localhost:5173"
```

**2. Verify browser support:**
- Open browser console (F12)
- Type: `window.PublicKeyCredential`
- Should return function, not `undefined`

**3. Check domain configuration:**
```bash
# RP_ID must match your domain exactly
# Wrong: "https://example.com" or "example.com:5173"
# Correct: "example.com"

# ORIGIN must be full URL
# Wrong: "example.com"
# Correct: "https://example.com"
```

**4. Clear browser cache:**
```bash
Ctrl + Shift + Delete
```
Then restart browser.

---

### "The operation either timed out or was not allowed"

**Cause:** User cancelled authentication or security key not responding

**Solutions:**

1. **Try again** - Click login button again
2. **Check security key** - Make sure it's properly inserted and blinking
3. **Touch sensor** - Some keys require physical touch within 5 seconds
4. **Different authenticator** - Try Touch ID, Face ID, or different key
5. **Browser permissions** - Allow when prompted

---

### Security key not recognized

**For YubiKey/Hardware keys:**

1. **Check USB connection** - Try different port
2. **Update firmware** - Visit YubiKey manager
3. **Try different browser** - Chrome usually has best support
4. **Check compatibility** - Must be FIDO2/WebAuthn compatible

**For platform authenticators (Touch ID, Windows Hello):**

1. **Enable biometrics** - Check system settings
2. **Register fingerprint** - Must have at least one registered
3. **Browser permissions** - Allow biometric access

---

### Cross-device authentication not working

**Error:** QR code doesn't appear or phone can't scan

**Requirements:**
- Both devices on same network OR
- Bluetooth enabled on both devices

**Solutions:**

1. **Enable Bluetooth** on desktop and phone
2. **Same Wi-Fi network** - Both devices connected
3. **Update browser** - Use latest Chrome/Edge/Safari
4. **Try different method** - Use platform authenticator instead
5. **Check phone camera permissions**

---

### Can't remove security key

**Error:** "Failed to remove authenticator"

**Cause:** Last authenticator can't be removed if no password login available

**Solution:**

1. **Register another key first** - Add backup authenticator
2. **Then remove old one**
3. **Or keep password enabled** - Don't disable password completely

---

### WebAuthn setup fails during registration

**Error:** Registration completes but WebAuthn fails

**Solution:**

1. **Complete registration first** with password
2. **Then add WebAuthn** in Settings → Security Keys
3. **Check backend logs:**
```bash
docker compose logs backend | grep -i webauthn
```

---

## 🔑 Login Issues

### Can't login - "Invalid email or password"

**Possible causes:**

1. **Wrong credentials**
   - Check email spelling (case-sensitive)
   - Verify password
   - Try password reset (if enabled)

2. **2FA enabled** - Need 6-digit code
   - Enter code from authenticator app
   - Or use backup code

3. **Token expired** - Clear browser:
```javascript
// F12 → Console
localStorage.clear()
```
Then refresh (F5)

4. **Database issue** - Check logs:
```bash
docker compose logs backend | grep -i error
```

---

### 2FA code not working

**Most common: Time sync issue**

**Check time synchronization:**
```bash
timedatectl status
```

Time must be within 30 seconds of actual time.

**Fix:**
```bash
# Enable NTP
sudo timedatectl set-ntp true

# Force sync
sudo systemctl restart systemd-timesyncd

# Verify
timedatectl status
```

**Other causes:**
- Wrong authenticator app (check it's for TOTP Sync account)
- Code expired (wait for next 30-second cycle)
- Backup code already used

**Emergency access:**
- Use one of your 10 backup codes
- Each code works only once

---

### White/blank screen after login

**Solution 1: Clear cache**
```bash
# Hard refresh
Ctrl + F5

# Or clear cache
Ctrl + Shift + Delete
```

**Solution 2: Clear local storage**
```javascript
// F12 → Console
localStorage.clear()
```
Then refresh page.

**Solution 3: Incognito mode**
```bash
Ctrl + Shift + N  # Chrome
Ctrl + Shift + P  # Firefox
```

If works in incognito → cache issue. Clear all site data.

---

### Stuck on loading screen

**Check backend status:**
```bash
docker compose ps
docker compose logs backend
```

Should see:
```
✅ Database connected
🚀 TOTP Sync Backend running on port 3000
```

**If backend not running:**
```bash
docker compose restart backend
```

**Check database:**
```bash
docker compose logs postgres  # or logs backend if using SQLite
```

---

### Session expired / Logged out randomly

**Cause:** JWT token expired (default: 30 days)

**Solutions:**

1. **Login again** - Normal behavior
2. **Increase token expiry** (not recommended for security):
```env
JWT_EXPIRY=90d  # 90 days
```
3. **Use WebAuthn** - Faster re-login without typing password

---

## 📝 Registration Issues

### "Registration failed" error

**Check requirements:**

1. **Email format** - Must be valid email
2. **Password length** - Minimum 8 characters
3. **2FA setup** (if required):
   - Scan QR code correctly
   - Enter 6-digit code
   - Save backup codes

**If 2FA required but failing:**

1. **Check time sync** (see 2FA section above)
2. **Try different authenticator app**
3. **Admin can disable mandatory 2FA:**
```env
REQUIRE_2FA_ON_REGISTER=false
```
Restart: `docker compose restart backend`

---

### Email already registered

**Solutions:**

1. **Use different email**
2. **Login if it's your account**
3. **Reset database** (⚠️ deletes all data):
```bash
docker compose down -v
docker compose up -d
```

---

### 2FA QR code won't scan

**Solutions:**

1. **Increase brightness** - Better lighting helps
2. **Zoom in/out** - Adjust distance
3. **Different angle** - Try rotating phone
4. **Manual entry**:
   - Click "Enter manually"
   - Copy secret key
   - Paste in authenticator app

---

## 🔢 TOTP Code Issues

### Codes don't work on websites

**Most common: Time synchronization**

Your server time must match real time within 30 seconds!

**Check server time:**
```bash
# Check time
date

# Check time sync status
timedatectl status
```

**Fix time sync:**
```bash
# Enable NTP
sudo timedatectl set-ntp true

# Force sync
sudo systemctl restart systemd-timesyncd

# Or install ntpdate
sudo apt install ntpdate
sudo ntpdate pool.ntp.org

# Verify
timedatectl status
```

**For Docker container time issues:**
```bash
# Restart containers
docker compose restart
```

---

**Check secret format:**

TOTP secrets must be Base32:
- ✅ Valid: `JBSWY3DPEHPK3PXP`
- ❌ Invalid: `MTIzNDU2Nzg=` (Base64)
- ❌ Invalid: `abc123` (lowercase)

**Test secret:**
1. Go to https://totp.app
2. Enter same secret
3. Codes should match TOTP Sync

If they don't match → secret is wrong, re-scan QR code.

---

### Codes refresh too fast/slow

**Normal behavior:** 30-second intervals (TOTP standard)

If seems wrong:
- Check time sync (above)
- Progress bar should match 30 seconds
- Some sites use 60 seconds (Steam Guard) - not supported yet

---

### Code accepted once, then "already used"

**Cause:** Some websites remember used codes for ~90 seconds

**Solution:** Wait for next code (30 seconds) and try again

This is website behavior, not TOTP Sync issue.

---

## 📥 Import/Export Issues

### "Invalid format" when importing JSON

**Check JSON validity:**
```bash
# Install jq if needed
sudo apt install jq

# Validate JSON
cat your-export.json | jq
```

If error shown → JSON is corrupted.

**Solutions:**

1. **Re-export** from source app
2. **Check file encoding** - Must be UTF-8
3. **Remove BOM** (if present):
```bash
dos2unix your-export.json
```
4. **Try online JSON validator:** https://jsonlint.com

---

### Import succeeds but codes don't work

**Causes:**

1. **Wrong secret format** - See "TOTP Code Issues" above
2. **Algorithm mismatch** - Most use SHA1
3. **Period mismatch** - Most use 30 seconds
4. **Time sync** - See time sync section

**Fix:**

1. Check imported entry details (Edit)
2. Verify: SHA1, 6 digits, 30 seconds
3. Re-scan original QR code if available

---

### Can't export - button doesn't work

**Check browser console (F12):**

Look for JavaScript errors.

**Solutions:**

1. **Refresh page** - Ctrl + F5
2. **Different browser** - Try Chrome/Firefox
3. **Check backend:**
```bash
docker compose logs backend | grep -i export
```
4. **Database issue** - Check if entries load:
```bash
docker compose logs backend | grep -i entries
```

---

### Export file empty

**Causes:**

1. **No entries** - Add at least one entry first
2. **Database error** - Check logs
3. **Browser download blocked** - Check browser settings

**Solutions:**

```bash
# Check if entries exist in database
docker compose exec postgres psql -U totp_user totp_sync -c "SELECT COUNT(*) FROM totp_entries;"

# Or for SQLite
docker compose exec backend cat /data/totp-sync.db | strings | grep -i secret
```

---

## ⚡ Performance Issues

### Slow loading

**For Raspberry Pi:**
- Use **SQLite instead of PostgreSQL**:
```env
DATABASE_TYPE=sqlite
SQLITE_PATH=/data/totp-sync.db
```
- Use ethernet instead of WiFi
- Close other Docker containers
- Check SD card speed (use Class 10 or better)

**For all systems:**

```bash
# Check resource usage
docker stats

# Check disk space
df -h

# Check memory
free -h
```

**Optimization:**

```bash
# Restart containers
docker compose restart

# Clear Docker cache
docker system prune -a
```

---

### High CPU usage

**Check what's causing it:**
```bash
docker stats
```

**Check for error loops:**
```bash
docker compose logs --tail=100 | grep -i error
```

**Solutions:**

1. **Restart services:**
```bash
docker compose restart
```

2. **Check for infinite loops** in logs
3. **Limit resources** (docker-compose.yml):
```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
```

---

### Database slow queries

**For PostgreSQL:**

```bash
# Check database size
docker compose exec postgres psql -U totp_user totp_sync -c "\l+"

# Check slow queries (if logging enabled)
docker compose logs postgres | grep -i "duration:"
```

**For SQLite:**

SQLite generally faster for single-user setups.

**Optimize:**

```bash
# For PostgreSQL - vacuum database
docker compose exec postgres psql -U totp_user totp_sync -c "VACUUM ANALYZE;"
```

---

## 🌐 Network Issues

### Can't access from other devices on LAN

**1. Check firewall:**
```bash
# Ubuntu/Debian
sudo ufw allow 5173
sudo ufw status

# CentOS/RHEL
sudo firewall-cmd --permanent --add-port=5173/tcp
sudo firewall-cmd --reload

# Check if open
sudo netstat -tulpn | grep 5173
```

**2. Find server IP:**
```bash
# Linux
ip addr show | grep inet

# Or
hostname -I
```

**3. Access from other device:**
```
http://SERVER_IP:5173
```

Replace `SERVER_IP` with actual IP address (e.g., `192.168.1.100`).

---

### "Connection refused" from mobile

**Check Vite binding:**

File: `web/vite.config.js`
```javascript
export default defineConfig({
  server: {
    host: '0.0.0.0',  // MUST be 0.0.0.0 (not localhost)
    port: 5173
  }
})
```

**Restart if changed:**
```bash
docker compose restart web
```

**Test from server itself:**
```bash
curl http://0.0.0.0:5173
```

Should return HTML.

---

### API requests failing (404, 500)

**Check backend is running:**
```bash
docker compose ps
```

All services should be "Up".

**Test backend directly:**
```bash
# From server
curl http://localhost:3000/api/auth/verify

# Should return JSON (even if error)
```

**Check nginx proxy in container:**
```bash
docker compose logs web | grep -i api
docker compose logs web | grep -i error
```

**Common cause:** Wrong `VITE_API_URL` in web container.

---

### WebSocket connection fails

**Error:** "WebSocket connection failed" in console

**Cause:** Behind reverse proxy without WebSocket support

**Solution:**

For Nginx:
```nginx
location / {
    proxy_pass http://localhost:5173;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

For Caddy:
```
yourdomain.com {
    reverse_proxy localhost:5173
}
```

Caddy handles WebSockets automatically.

---

## 🐳 Docker Issues

### "Cannot connect to Docker daemon"

**Start Docker:**
```bash
# Start service
sudo systemctl start docker

# Enable on boot
sudo systemctl enable docker

# Check status
sudo systemctl status docker
```

**Add user to docker group:**
```bash
sudo usermod -aG docker $USER

# Logout and login for changes to take effect
# Or use
newgrp docker
```

---

### "Port is already allocated"

**Find what's using the port:**
```bash
# Linux
sudo lsof -i :5173

# Or
sudo netstat -tulpn | grep 5173
```

**Solutions:**

1. **Kill the process:**
```bash
sudo kill -9 
```

2. **Change port** in `docker-compose.yml`:
```yaml
ports:
  - "8080:80"  # Use 8080 instead
```

---

### Container keeps restarting

**Check logs:**
```bash
docker compose logs 

# Example
docker compose logs backend
docker compose logs postgres
```

**Common causes:**

1. **Missing .env variables**:
```bash
# Verify .env exists
cat .env | grep -v "^#" | grep -v "^$"
```

2. **Port conflicts** - See above

3. **Out of memory:**
```bash
docker stats
free -h
```

4. **Database not ready** - Backend trying to connect before PostgreSQL starts:
```yaml
# In docker-compose.yml
backend:
  depends_on:
    postgres:
      condition: service_healthy
```

---

### Can't stop containers

**Force stop:**
```bash
# Try graceful stop first
docker compose down

# Force stop
docker compose down --remove-orphans

# If still running
docker ps -a
docker stop 
docker rm -f 
```

**Nuclear option:**
```bash
docker ps -a -q | xargs docker stop
docker ps -a -q | xargs docker rm
```

---

### Out of disk space

**Check space:**
```bash
df -h
docker system df
```

**Clean up:**
```bash
# Remove stopped containers
docker container prune

# Remove unused images
docker image prune -a

# Remove unused volumes (⚠️ deletes data!)
docker volume prune

# Clean everything (⚠️ deletes ALL unused Docker data)
docker system prune -a --volumes
```

---

### Build fails on Raspberry Pi

**Error:** `npm install timeout`

**Solution 1: Increase timeout**
```bash
docker compose build --build-arg NPM_TIMEOUT=900000
```

**Solution 2: Use --no-cache**
```bash
docker compose build --no-cache
```

**Solution 3: Disable buildkit**
```bash
DOCKER_BUILDKIT=0 docker compose build
```

**For Pi:** Consider using SQLite instead of PostgreSQL for better performance.

---

## 💾 Database Issues

### PostgreSQL connection errors

**Check PostgreSQL status:**
```bash
docker compose logs postgres
```

Should see:
```
PostgreSQL init process complete; ready for start up.
database system is ready to accept connections
```

**If not ready:**
```bash
# Restart PostgreSQL
docker compose restart postgres

# Wait 10 seconds
sleep 10

# Restart backend
docker compose restart backend
```

---

### SQLite connection errors

**Check file exists:**
```bash
docker compose exec backend ls -la /data/totp-sync.db
```

**Check permissions:**
```bash
docker compose exec backend ls -la /data/
```

Should be writable by container user.

**Fix permissions:**
```bash
chmod -R 777 ./data  # Not recommended for production
# Or properly set container user permissions
```

---

### "Database is locked" (SQLite)

**Cause:** Another process accessing database

**Solutions:**

1. **Check for multiple instances:**
```bash
docker compose ps
```

2. **Restart backend:**
```bash
docker compose restart backend
```

3. **Switch to PostgreSQL** if multiple users:
```env
DATABASE_TYPE=postgresql
```

---

### Database corruption

**Symptoms:**
- Random errors
- Data inconsistencies  
- Can't login
- Foreign key constraint failures

**For PostgreSQL:**

```bash
# Backup if possible
docker compose exec postgres pg_dump -U totp_user totp_sync > backup.sql

# Check for corruption
docker compose exec postgres psql -U totp_user totp_sync -c "SELECT pg_database.datname, pg_database_size(pg_database.datname) FROM pg_database;"

# Recreate database
docker compose down
docker volume rm totp-sync_postgres_data
docker compose up -d

# Restore
cat backup.sql | docker compose exec -T postgres psql -U totp_user totp_sync
```

**For SQLite:**

```bash
# Backup
docker compose exec backend cat /data/totp-sync.db > backup.db

# Check integrity
sqlite3 backup.db "PRAGMA integrity_check;"

# If corrupted, dump and restore
sqlite3 backup.db ".dump" | sqlite3 new.db
```

---

### Migration failures

**Error:** "Migration already applied" or "Table already exists"

**Solution 1: Reset migrations**
```bash
# Backup data first!
docker compose exec postgres pg_dump -U totp_user totp_sync > backup.sql

# Drop and recreate
docker compose down -v
docker compose up -d
```

**Solution 2: Manual migration**
```bash
# Check migrations table
docker compose exec postgres psql -U totp_user totp_sync -c "SELECT * FROM migrations;"

# Apply specific migration
docker compose exec backend npm run migrate
```

---

## 🔧 General Issues

### ".env file not found"

**Create .env:**
```bash
cp .env.example .env
```

**Generate secrets:**
```bash
# JWT Secret
openssl rand -base64 32

# Encryption Key (must be 32 hex chars)
openssl rand -hex 16
```

**Edit .env:**
```bash
nano .env
```

Paste generated secrets.

---

### Environment variables not applied

**Restart containers:**
```bash
docker compose down
docker compose up -d
```

**Verify variables inside container:**
```bash
docker compose exec backend env | grep JWT_SECRET
```

---

### CORS errors in browser console

**Error:** "CORS policy: No 'Access-Control-Allow-Origin' header"

**Cause:** Usually behind reverse proxy with wrong config

**Solution:**

For Nginx:
```nginx
add_header Access-Control-Allow-Origin *;
add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
add_header Access-Control-Allow-Headers "Content-Type, Authorization";
```

For Docker internal networking: Should work automatically.

---

## 🆘 Still Having Issues?

### Collect Debug Information

**1. Check versions:**
```bash
docker --version
docker compose version
cat /etc/os-release
```

**2. Collect logs:**
```bash
docker compose logs > full-logs.txt
```

**3. Check configuration:**
```bash
# .env file (remove secrets before sharing!)
cat .env | sed 's/=.*/=***REDACTED***/g'

# Docker Compose
cat docker-compose.yml
```

### Get Help

**1. Search existing issues:**
- [GitHub Issues](https://github.com/PrzemekSkw/totp-sync/issues)
- Check if your problem already reported

**2. Create new issue:**
- Include logs (remove secrets!)
- Steps to reproduce
- System information
- Expected vs actual behavior

**3. Community support:**
- [GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)
- Ask questions
- Share solutions

### Debug Mode

Enable detailed logging:

**.env:**
```env
NODE_ENV=development
LOG_LEVEL=debug
```

**Rebuild:**
```bash
docker compose down
docker compose up -d --build
```

**Watch logs:**
```bash
docker compose logs -f
```

---

## 🛡️ Preventive Measures

### Regular Backups

**Automated backup script:**
```bash
#!/bin/bash
# backup.sh

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="./backups"

mkdir -p $BACKUP_DIR

# Backup .env
cp .env $BACKUP_DIR/.env-$DATE

# Backup database (PostgreSQL)
docker compose exec -T postgres pg_dump -U totp_user totp_sync > $BACKUP_DIR/db-$DATE.sql

# Or SQLite
# docker compose exec backend cat /data/totp-sync.db > $BACKUP_DIR/db-$DATE.db

# Export entries via API
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/export > $BACKUP_DIR/entries-$DATE.json

# Keep only last 30 days
find $BACKUP_DIR -mtime +30 -delete

echo "Backup completed: $DATE"
```

**Schedule with cron:**
```bash
chmod +x backup.sh

# Run weekly (Sunday 2 AM)
crontab -e
# Add line:
0 2 * * 0 /path/to/backup.sh
```

### Monitor Health

**Create health check script:**
```bash
#!/bin/bash
# health.sh

# Check if services running
if ! docker compose ps | grep -q "Up"; then
    echo "ERROR: Services not running!"
    docker compose up -d
fi

# Check backend responding
if ! curl -sf http://localhost:3000/api/auth/verify > /dev/null; then
    echo "ERROR: Backend not responding!"
    docker compose restart backend
fi

# Check disk space
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 90 ]; then
    echo "WARNING: Disk usage at ${DISK_USAGE}%!"
fi
```

### Keep Updated

**Check for updates:**
```bash
cd totp-sync
git fetch
git log HEAD..origin/main --oneline
```

**Update:**
```bash
# Backup first!
./backup.sh

# Pull updates
git pull

# Rebuild
docker compose down
docker compose up -d --build

# Check logs
docker compose logs -f
```

---

## 📚 Additional Resources

- **[User Guide](User-Guide)** - Complete usage documentation
- **[FAQ](FAQ)** - Common questions
- **[Configuration](Configuration)** - Advanced setup
- **[API Documentation](API-Documentation)** - For developers

---

**Version:** v0.5.0-beta  
**Last Updated:** November 2024

<p align="center">
  Made with ❤️ by <a href="https://github.com/PrzemekSkw">PrzemekSkw</a>
</p>






