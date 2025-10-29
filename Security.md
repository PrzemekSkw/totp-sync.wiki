# Security

Security policies, best practices, and vulnerability reporting for TOTP Sync.

## 🔒 Security Overview

TOTP Sync takes security seriously. This document outlines our security measures, best practices, and how to report vulnerabilities.

---

## 🛡️ Security Features

### Current Implementation

**Encryption:**
- ✅ **TOTP Secrets:** AES-256-GCM encryption (v0.4.0+)
- ✅ **Passwords:** bcrypt hashing (cost factor 12)
- ✅ **JWT Tokens:** HS256 signing
- ✅ **Database:** Encrypted secrets at rest

**Authentication:**
- ✅ Email + password login
- ✅ 2FA support
- ✅ JWT token-based sessions
- ✅ Secure password requirements (min. 8 chars)

**Network Security:**
- ✅ HTTPS ready (via reverse proxy)
- ✅ Security headers (helmet.js)
- ✅ Rate limiting
- ✅ CORS protection

**What Changed in v0.4.0:**
- ✅ Removed CryptoJS dependency (security improvement)
- ✅ Native Node.js crypto (better maintained)
- ✅ AES-256-GCM instead of CBC (more secure)
- ✅ Authentication tags (data integrity)
- ✅ Zero npm vulnerabilities

---

## 🔐 Encryption Details

### TOTP Secret Encryption

**Algorithm:** AES-256-GCM (as of v0.4.0)

**Previous versions (v0.3.0 and older):** AES-256-CBC with CryptoJS (deprecated)

**Current Implementation (v0.4.0+):**
- Uses Node.js native `crypto` module
- AES-256-GCM (Galois/Counter Mode)
- 16-byte random IV (Initialization Vector) per secret
- Authentication tags for integrity verification
- Format: `iv:authTag:encryptedData` (all in hex)

**Process:**
```
1. User enters TOTP secret (Base32)
2. Generate random 16-byte IV
3. Encrypt with AES-256-GCM using ENCRYPTION_KEY
4. Get authentication tag from cipher
5. Store as: iv:authTag:encryptedData
6. On retrieval: decrypt with IV and verify authTag → generate code
```

**Key Requirements:**
- `ENCRYPTION_KEY` must be exactly 32 characters (hex format)
- Generated with: `openssl rand -hex 16`
- Stored in `.env` file
- Never transmitted over network

**Why GCM over CBC:**
- ✅ Built-in authentication (prevents tampering)
- ✅ More secure than CBC mode
- ✅ Industry standard for modern encryption
- ✅ No padding oracle attacks
- ✅ Better performance
- ✅ Native Node.js support (no external dependencies)

**⚠️ Critical:** 
- Losing `ENCRYPTION_KEY` means **permanent data loss**
- Changing `ENCRYPTION_KEY` requires data migration
- Secrets from v0.3.0 or older cannot be decrypted in v0.4.0+

**Migration from v0.3.0:**
If upgrading from older versions, you must:
1. Export your entries using the old version
2. Update to v0.4.0
3. Re-import your entries (they will be re-encrypted with new method)

See [[Migration Guide](https://claude.ai/chat/Migration-Guide)](Migration-Guide) for detailed instructions.

---

### Password Hashing

**Algorithm:** bcrypt

**Parameters:**
- Cost factor: 12 rounds
- Salt: automatically generated per password

**Process:**
```
1. User enters password
2. bcrypt generates salt
3. Password + salt hashed 12 rounds
4. Hash stored in database
5. Login: hash comparison (constant time)
```

**Why bcrypt:**
- Resistant to rainbow tables
- Adaptive (can increase rounds)
- Slow by design (prevents brute force)
- Industry standard for password hashing

---

### JWT Tokens

**Algorithm:** HS256 (HMAC-SHA256)

**Payload:**
```json
{
  "userId": 123,
  "email": "user@example.com",
  "iat": 1234567890,
  "exp": 1234654290
}
```

**Expiration:** 24 hours

**Storage:** Browser localStorage

**Refresh:** Not yet implemented (planned v0.7.0)

---

## 🚨 Known Vulnerabilities

**MEDIUM SEVERITY:**
- 🟡 **No Session Timeout** - JWT tokens don't auto-expire
  - **Impact:** Stolen tokens remain valid 24 hours
  - **Mitigation:** Logout when done, short token expiry
  - **Status:** Planned for v0.7.0

**LOW SEVERITY:**
- 🟢 **No Rate Limiting on Login** - Brute force possible
  - **Impact:** Account compromise if weak password
  - **Mitigation:** Use strong passwords, enable 2FA
  - **Status:** Planned for v0.7.0

---

## 🔒 Security Best Practices

### For Users

**1. Strong Passwords**
```bash
# Generate secure password
openssl rand -base64 24
```

Minimum requirements:
- ✅ 8+ characters
- ✅ Mix of letters, numbers, symbols
- ✅ No common words or patterns
- ✅ Unique to this application

**2. Secure Environment Variables**
```bash
# Never commit .env to git
echo ".env" >> .gitignore

# Restrict file permissions
chmod 600 .env

# Backup safely offline
cp .env .env.backup
# Store on encrypted USB drive
```

**3. HTTPS in Production**

Never expose without HTTPS:
```nginx
# Redirect HTTP to HTTPS
server {
    listen 80;
    return 301 https://$host$request_uri;
}
```

**4. Firewall Configuration**
```bash
# Allow only necessary ports
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 443/tcp  # HTTPS only
sudo ufw enable
```

**5. Regular Backups**

**For PostgreSQL:**
```bash
# Weekly backup script
#!/bin/bash
DATE=$(date +%Y%m%d)
docker exec totp-sync-db pg_dump -U totp_user totp_sync | \
  gpg --symmetric --cipher-algo AES256 > backup-$DATE.sql.gpg
```

**For SQLite:**
```bash
# Simple file copy
DATE=$(date +%Y%m%d)
docker cp totp-sync-backend:/data/totp-sync.db backup-$DATE.db
# Encrypt it
gpg --symmetric --cipher-algo AES256 backup-$DATE.db
```

**6. Monitor Access Logs**
```bash
# Check for suspicious activity
docker compose logs web | grep -E "40[13]|50[0-9]"
docker compose logs backend | grep -i "error\|fail"
```

---

### For Administrators

**1. Network Isolation**
```yaml
# docker-compose.yml
networks:
  frontend:
    internal: false
  backend:
    internal: true  # No external access

services:
  postgres:
    networks:
      - backend  # Database not exposed
```

**2. Secret Rotation**

Rotate secrets periodically:
```bash
# Generate new JWT secret
openssl rand -base64 32

# Update .env
nano .env

# Restart (logs out all users)
docker compose restart backend
```

**⚠️ Warning:** Cannot rotate `ENCRYPTION_KEY` without data migration!

To rotate `ENCRYPTION_KEY`:
1. Export all entries
2. Generate new `ENCRYPTION_KEY`
3. Update `.env`
4. Restart application
5. Re-import entries (will be encrypted with new key)

**3. Audit Logging**

Enable detailed logs:
```env
NODE_ENV=production
LOG_LEVEL=info
AUDIT_LOG=true
```

**4. Security Headers**

Already enabled via helmet.js:
- `X-Frame-Options: SAMEORIGIN`
- `X-Content-Type-Options: nosniff`
- `X-XSS-Protection: 1; mode=block`
- `Strict-Transport-Security` (when HTTPS)
- `Content-Security-Policy`

**5. Database Security**

**PostgreSQL:**
```bash
# Use strong database password
POSTGRES_PASSWORD=$(openssl rand -base64 32)

# Limit connections (in postgresql.conf):
max_connections = 20

# Enable SSL for database (future feature)
```

**SQLite:**
```bash
# Restrict file permissions
chmod 600 /path/to/totp-sync.db

# Regular backups (file is small)
cp totp-sync.db totp-sync.db.backup
```

---

## 🐛 Reporting Vulnerabilities

### Security Issue Reporting

**DO NOT** open public GitHub issues for security vulnerabilities!

**Instead:**

1. **Email:** skweresp@gmail.com
   - Subject: `[SECURITY] TOTP Sync Vulnerability`
   - Include:
     - Vulnerability description
     - Steps to reproduce
     - Impact assessment
     - Suggested fix (optional)
     - Your preferred contact method

2. **Expected Response:**
   - Acknowledgment: within 48 hours
   - Initial assessment: within 7 days
   - Fix timeline: depends on severity

3. **Disclosure Policy:**
   - We'll work on a fix privately
   - Credit given to reporter (if desired)
   - Public disclosure after fix released
   - Security advisory published on GitHub

---

## 🏆 Security Researchers

### Hall of Fame

Security researchers who responsibly disclosed vulnerabilities:

*No vulnerabilities reported yet.*

### Bug Bounty

Currently no bug bounty program.

**Rewards:**
- 🏅 Credit in release notes
- ⭐ Special mention in README
- 💖 Eternal gratitude
- 🎁 Small token of appreciation (for critical findings)

---

## 📋 Security Checklist

### Before Deployment

- [ ] Change all default passwords
- [ ] Generate unique `JWT_SECRET`
- [ ] Generate unique `ENCRYPTION_KEY`
- [ ] Backup `.env` securely
- [ ] Enable HTTPS
- [ ] Configure firewall
- [ ] Enable 2FA for admin accounts
- [ ] Set up monitoring
- [ ] Configure automated backups
- [ ] Review security headers
- [ ] Test disaster recovery

### Regular Maintenance

- [ ] Weekly: Check logs for anomalies
- [ ] Weekly: Verify backups are working
- [ ] Monthly: Update Docker images
- [ ] Monthly: Backup verification (test restore)
- [ ] Quarterly: Security audit
- [ ] Quarterly: Rotate JWT secret
- [ ] Quarterly: Review user access
- [ ] Yearly: Full security assessment
- [ ] Yearly: Review access controls

---

## 🔄 Security Updates

### How We Handle Security Issues

**Critical Vulnerabilities:**
1. Immediate private fix
2. Emergency release within 24-48 hours
3. Security advisory published
4. All users notified via:
   - GitHub Security Advisory
   - Release notes
   - Project discussions

**High Severity:**
1. Fix within 1 week
2. Include in next release
3. Release notes mention fix
4. Security advisory if needed

**Medium/Low Severity:**
1. Fix in regular development cycle
2. Mentioned in changelog
3. Included in next minor version

### Security Advisory Process

When security issues are fixed:
1. **Private disclosure** to maintainers
2. **Fix developed** in private branch
3. **Testing** in isolated environment
4. **Release** with security patch
5. **Public disclosure** 7 days after fix
6. **CVE assigned** for critical issues

---

## 🛠️ Planned Security Improvements

See [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap) for timeline:

**v0.7.0 - Security Enhancements:**
- Session management and auto-logout
- IP whitelisting
- Comprehensive audit logging
- Advanced rate limiting
- Failed login notifications
- Account lockout after failed attempts

**v0.9.0 - OAuth/OIDC:**
- Reduces password exposure
- Leverages provider security
- Optional 2FA enforcement
- Social login options

**v1.0.0 - Enterprise Security:**
- SAML 2.0 support
- LDAP integration
- Hardware key support (YubiKey, FIDO2)
- Compliance certifications (SOC 2, ISO 27001)
- Security Information and Event Management (SIEM) integration

---

## 📚 Additional Resources

**Security Guides:**
- [[OWASP Top 10](https://owasp.org/www-project-top-ten/)](https://owasp.org/www-project-top-ten/)
- [[Docker Security Best Practices](https://docs.docker.com/engine/security/)](https://docs.docker.com/engine/security/)
- [[Node.js Security Checklist](https://nodejs.org/en/docs/guides/security/)](https://nodejs.org/en/docs/guides/security/)
- [[NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)](https://www.nist.gov/cyberframework)

**Encryption Standards:**
- [[AES-256-GCM](https://en.wikipedia.org/wiki/Galois/Counter_Mode)](https://en.wikipedia.org/wiki/Galois/Counter_Mode)
- [[bcrypt](https://en.wikipedia.org/wiki/Bcrypt)](https://en.wikipedia.org/wiki/Bcrypt)
- [[JWT Best Practices](https://jwt.io/introduction)](https://jwt.io/introduction)
- [[OWASP Cryptographic Storage](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)

**Compliance:**
- GDPR considerations for EU users
- SOC 2 (planned)
- ISO 27001 (planned)
- HIPAA considerations (if applicable)

**Tools:**
- [[npm audit](https://docs.npmjs.com/cli/v8/commands/npm-audit)](https://docs.npmjs.com/cli/v8/commands/npm-audit) - Dependency vulnerability scanning
- [[Snyk](https://snyk.io/)](https://snyk.io/) - Advanced security scanning
- [[OWASP ZAP](https://www.zaproxy.org/)](https://www.zaproxy.org/) - Web application security testing

---

## 🔐 Responsible Disclosure

We believe in responsible disclosure and appreciate security researchers who:

✅ Give us reasonable time to fix issues (typically 90 days)
✅ Don't exploit vulnerabilities beyond proof-of-concept
✅ Don't access user data unnecessarily
✅ Coordinate disclosure timing with maintainers
✅ Provide detailed reproduction steps
✅ Suggest remediation when possible

**What we promise:**
- Timely response and acknowledgment
- Transparent communication throughout the process
- Public credit (unless you prefer anonymity)
- Good faith effort to fix issues quickly
- No legal action for good-faith research

Thank you for helping keep TOTP Sync secure! 🙏

---

**Last Updated:** October 2024  
**Current Version:** v0.4.0-beta  
**Security Contact:** totp.sync@gmail.com

---

## 📞 Contact

**For security issues:** totp.sync@gmail.com  
**For general questions:** [[GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)](https://github.com/PrzemekSkw/totp-sync/discussions)  
**For bug reports:** [[GitHub Issues](https://github.com/PrzemekSkw/totp-sync/issues)](https://github.com/PrzemekSkw/totp-sync/issues)