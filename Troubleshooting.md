# Troubleshooting

Common issues and solutions.

## Installation Issues

### Docker Compose fails to start

**Error:** `Cannot connect to Docker daemon`

**Solution:**
```bash
# Start Docker
sudo systemctl start docker

# Add user to docker group
sudo usermod -aG docker $USER

# Logout and login again
```

---

**Error:** `port is already allocated`

**Solution:**
```bash
# Check what's using the port
sudo lsof -i :5173

# Kill the process or change port in docker-compose.yml
```

---

### Build fails on Raspberry Pi

**Error:** `npm install timeout`

**Solution:**
```bash
# Increase timeout
docker compose build --build-arg NPM_TIMEOUT=600000

# Or use pre-built images (when available)
```

---

### Database won't initialize

**Error:** `database "totp" does not exist`

**Solution:**
```bash
# Remove volume and recreate
docker compose down -v
docker compose up -d
```

⚠️ This deletes all data!

---

## Login Issues

### Can't login - "Invalid email or password"

**Possible causes:**

1. **Wrong credentials** - Try password reset (not implemented yet)

2. **Token expired** - Clear browser:
```javascript
// F12 → Console
localStorage.clear()
```

3. **Database issue** - Check logs:
```bash
docker compose logs backend | grep -i error
```

---

### White/blank screen after login

**Solution:**
```bash
# Clear cache
Ctrl + Shift + Delete

# Hard refresh
Ctrl + F5

# Or try incognito mode
Ctrl + Shift + N
```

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

---

## Registration Issues

### "Registration failed" error

**If 2FA prompt appears:**

⚠️ Known bug! See workaround:

1. Check `.env`:
```env
REQUIRE_2FA_ON_REGISTER=false
```

2. Check `backend/src/routes/auth.js` line 13:
```javascript
const REQUIRE_2FA_ON_REGISTER = false;
```

3. Rebuild:
```bash
docker compose down
docker compose up -d --build
```

---

### Email already registered

Account already exists. Try:
- Different email
- Reset database (loses all data):
```bash
docker compose down -v
docker compose up -d
```

---

## TOTP Code Issues

### Codes don't work on websites

**Most common:** Time sync issue

**Check server time:**
```bash
timedatectl status
```

**Fix time sync:**
```bash
# Enable NTP
sudo timedatectl set-ntp true

# Force sync
sudo systemctl restart systemd-timesyncd

# Verify
timedatectl status
```

Time must be within 30 seconds accuracy!

---

**Check secret format:**
- Must be Base32 (A-Z, 2-7, =)
- No spaces
- Check for typos

**Test with online tool:**
```
https://totp.app
```
Enter same secret - codes should match.

---

### Codes refresh too fast/slow

TOTP uses 30-second intervals. This is standard and can't be changed.

If seems wrong - check time sync (above).

---

## Import/Export Issues

### "Invalid format" when importing JSON

**Check JSON validity:**
```bash
cat your-export.json | jq
```

If error - JSON is corrupted.

**Try:**
- Re-export from source app
- Open in text editor and fix syntax
- Import entries manually

---

### Import succeeds but codes don't work

**Cause:** Secrets not in Base32 format

**Solution:**
1. Check original app export
2. Verify secret format
3. Re-import or enter manually

---

### Can't export - button doesn't work

**Check browser console (F12):**

Look for errors.

**Try:**
- Refresh page (Ctrl + F5)
- Different browser
- Check backend logs:
```bash
docker compose logs backend
```

---

## Performance Issues

### Slow loading

**For Raspberry Pi:**
- Use ethernet instead of WiFi
- Close other Docker containers
- Check SD card speed

**For all systems:**
```bash
# Check resource usage
docker stats

# Check disk space
df -h
```

---

### High CPU usage

**Check logs:**
```bash
docker compose logs --tail=100
```

Look for error loops.

**Restart services:**
```bash
docker compose restart
```

---

## Network Issues

### Can't access from other devices on LAN

**Check firewall:**
```bash
# Allow port
sudo ufw allow 5173

# Check status
sudo ufw status
```

**Check server IP:**
```bash
ip addr show | grep inet
```

Access via: `http://SERVER_IP:5173`

---

### "Connection refused" from mobile

**Check binding:**

File: `web/vite.config.js`
```javascript
server: {
  host: '0.0.0.0',  // Must be 0.0.0.0
  port: 5173
}
```

**Restart if changed:**
```bash
docker compose restart web
```

---

### API requests failing (404, 500)

**Check nginx proxy:**
```bash
docker compose logs web | grep api
```

**Test backend directly:**
```bash
curl http://localhost:3000/api/auth/verify
```

Should return JSON (even if error).

---

## Docker Issues

### Container keeps restarting

**Check logs:**
```bash
docker compose logs [service-name]
```

Common causes:
- Missing `.env` variables
- Port conflicts
- Out of memory

---

### Can't stop containers
```bash
# Force stop
docker compose down --remove-orphans

# If still running
docker ps
docker stop [container-id]
docker rm [container-id]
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
# Remove unused images
docker image prune -a

# Remove volumes (⚠️ deletes data!)
docker volume prune
```

---

## Database Issues

### Connection errors

**Check PostgreSQL status:**
```bash
docker compose logs postgres
```

**Recreate database:**
```bash
docker compose down -v
docker compose up -d
```

---

### Database corruption

**Symptoms:**
- Random errors
- Data inconsistencies
- Can't login

**Solution:**
```bash
# Backup if possible
docker exec totp-sync-db pg_dump -U totp totp > backup.sql

# Recreate
docker compose down -v
docker compose up -d

# Restore
cat backup.sql | docker exec -i totp-sync-db psql -U totp totp
```

---

## Still Having Issues?

### Get Help

1. **Check logs:**
```bash
docker compose logs > logs.txt
```

2. **Create GitHub issue:**
- Include logs (remove secrets!)
- Describe steps to reproduce
- System info (OS, Docker version)

3. **Community support:**
- [GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)

### Debug Mode

Enable detailed logging:

`.env`:
```env
NODE_ENV=development
```

Rebuild:
```bash
docker compose up -d --build
```

More logs will appear in:
```bash
docker compose logs -f
```

---

## Preventive Measures

### Regular Backups
```bash
# Weekly backup script
#!/bin/bash
DATE=$(date +%Y%m%d)
docker exec totp-sync-db pg_dump -U totp totp > backup-$DATE.sql
cp .env .env-backup-$DATE
```

### Monitor Logs
```bash
# Watch for errors
docker compose logs -f | grep -i error
```

### Keep Updated
```bash
# Check for updates
cd totp-sync
git fetch
git log HEAD..origin/main --oneline

# Update
git pull
docker compose up -d --build
```

---

## Next Steps

- [FAQ](FAQ) - Common questions
- [User Guide](User-Guide) - How to use
- [Configuration](Configuration) - Advanced setup