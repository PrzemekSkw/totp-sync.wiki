# Roadmap

Planned features and improvements for TOTP Sync.

## 🚨 Critical (v0.2.0) - Next Release

**Must fix before stable release:**

- [ ] **Fix 2FA Login** - Currently broken, users get white screen
- [ ] **Fix Mandatory 2FA Registration** - Complete the flow properly
- [ ] **Comprehensive Testing** - Test all features thoroughly
- [ ] **Security Audit** - Review encryption and authentication

**Target:** Q1 2026

---

## 📱 Mobile (v0.3.0)

**Android Application:**

- [ ] React Native Android app
- [ ] QR code scanner (camera)
- [ ] Biometric authentication (fingerprint/face)
- [ ] Offline mode with local cache
- [ ] Push notifications for sync
- [ ] Real-time sync with web app
- [ ] Material Design 3 UI

**Target:** Q2 2026

---

## 🍎 iOS Support (v0.4.0)

**iOS Application:**

- [ ] React Native iOS app
- [ ] Face ID / Touch ID support
- [ ] iCloud sync option
- [ ] Share extension (auto-fill codes)
- [ ] Apple Watch companion app
- [ ] iOS design guidelines

**Target:** Q3 2026

---

## ✨ Features (v0.5.0)

**User-Requested Features:**

- [ ] **Search & Filter** - Find entries quickly
- [ ] **Categories/Groups** - Organize entries
- [ ] **Favorites** - Pin important entries to top
- [ ] **Icons Library** - Auto-match service icons
- [ ] **Bulk Operations** - Select multiple entries
- [ ] **Entry Notes** - Add custom notes to entries
- [ ] **Tags** - Tag entries for organization
- [ ] **Sort Options** - By name, date, frequency

**Target:** Q4 2026

---

## 🔐 Security Enhancements (v0.6.0)

**Advanced Security:**

- [ ] **Vault Password** - Master password for extra encryption
- [ ] **Password History** - Track password changes
- [ ] **Session Management** - View/revoke active sessions
- [ ] **Failed Login Alerts** - Email notifications
- [ ] **IP Whitelist** - Restrict access by IP
- [ ] **Rate Limiting** - Prevent brute force
- [ ] **Audit Log** - Track all account activities
- [ ] **Encrypted Backups** - Encrypted export files

**Target:** Q1 2027

---

## 🌐 Integration & API (v0.7.0)

**Third-Party Integration:**

- [ ] **Public API** - REST API for developers
- [ ] **Webhooks** - Real-time event notifications
- [ ] **Browser Extension** - Chrome/Firefox auto-fill
- [ ] **CLI Tool** - Command-line interface
- [ ] **Zapier Integration** - Connect with other apps
- [ ] **LDAP/SSO Support** - Enterprise authentication
- [ ] **Import Plugins** - Direct import from popular apps

**Target:** Q2 2027

---

## 🔑 Authentication Methods (v0.8.0)

**Alternative Login Options:**

- [ ] **OAuth2/OIDC Support** - Social login integration
  - [ ] Google OAuth
  - [ ] GitHub OAuth
  - [ ] Microsoft Account
  - [ ] Custom OIDC provider (PocketID, Authelia, Keycloak)
  - [ ] Account linking (multiple methods per user)
- [ ] **SAML 2.0** - Enterprise SSO
- [ ] **WebAuthn/Passkeys** - Passwordless login
- [ ] **Magic Links** - Email-based login

**Configuration Example:**
```env
# OAuth Providers
OAUTH_GOOGLE_CLIENT_ID=your_client_id
OAUTH_GOOGLE_CLIENT_SECRET=your_secret

OAUTH_GITHUB_CLIENT_ID=your_client_id
OAUTH_GITHUB_CLIENT_SECRET=your_secret

# Custom OIDC (PocketID, Authelia, Keycloak)
OIDC_ENABLED=true
OIDC_ISSUER_URL=https://auth.yourdomain.com
OIDC_CLIENT_ID=totp-sync
OIDC_CLIENT_SECRET=your_secret
OIDC_SCOPE=openid profile email
```

**Target:** Q4 2026

---

## 🌐 Reverse Proxy & SSL (v0.8.5)

**Production Deployment Support:**

- [ ] **SSL/TLS Configuration**
  - [ ] Built-in HTTPS support
  - [ ] Let's Encrypt integration
  - [ ] Custom certificate support
- [ ] **Reverse Proxy Compatibility**
  - [ ] Nginx Proxy Manager support
  - [ ] Traefik labels
  - [ ] Caddy configuration
  - [ ] HAProxy support
- [ ] **Environment Variables**
```env
  # SSL Settings
  ENABLE_HTTPS=true
  SSL_CERT_PATH=/certs/fullchain.pem
  SSL_KEY_PATH=/certs/privkey.pem
  
  # Proxy Settings
  TRUST_PROXY=true
  BEHIND_PROXY=true
  PUBLIC_URL=https://totp.yourdomain.com
  
  # Security Headers
  ENABLE_HSTS=true
  ENABLE_CSP=true
```
- [ ] **Docker Compose Examples**
  - [ ] With Nginx Proxy Manager
  - [ ] With Traefik
  - [ ] With Caddy
  - [ ] Standalone with SSL

**Target:** Q1 2027

---

## 🔢 Additional OTP Types (v0.9.0)

**Beyond TOTP:**

- [ ] **Steam Guard** - Steam authenticator codes
  - [ ] Steam-specific algorithm
  - [ ] Trade confirmation support
  - [ ] Import from Steam Guard Mobile
- [ ] **HOTP** - HMAC-based OTP (counter-based)
  - [ ] Counter management
  - [ ] Manual increment option
  - [ ] Import from HOTP apps
- [ ] **OCRA** - Challenge-response codes
- [ ] **mOTP** - Mobile OTP
- [ ] **Yandex OTP** - Yandex-specific format
- [ ] **Custom Algorithms** - User-defined OTP

**Entry Types:**
```
TOTP: Time-based (30s refresh) ✅ Current
STEAM: Steam Guard format
HOTP: Counter-based (manual)
OCRA: Challenge-response
```

**Import Support:**
- Steam Guard exports
- HOTP URI format: `otpauth://hotp/...`
- Custom algorithm definitions

**Target:** Q2 2027

---

## 👥 Multi-User & Teams (v1.0.0)

**Team Features:**

- [ ] **User Roles** - Admin, member, viewer
- [ ] **Shared Vaults** - Team shared entries
- [ ] **Permissions** - Granular access control
- [ ] **Activity Feed** - Team activity log
- [ ] **Admin Dashboard** - User management
- [ ] **Group Policies** - Enforce security rules
- [ ] **Usage Analytics** - Team usage statistics

**Target:** Q3 2027

---

## 🎨 UI/UX Improvements (Ongoing)

**Continuous Improvements:**

- [ ] Drag & drop reordering
- [ ] Customizable themes
- [ ] Accessibility improvements (WCAG 2.1)
- [ ] Multiple language support (i18n)
- [ ] Responsive design refinements
- [ ] Animation polish
- [ ] Loading state improvements
- [ ] Error message clarity

---

## 🔧 Technical Improvements (Ongoing)

**Under the Hood:**

- [ ] **Performance Optimization** - Faster load times
- [ ] **Code Refactoring** - Cleaner architecture
- [ ] **Test Coverage** - Unit & integration tests
- [ ] **Documentation** - API docs, code comments
- [ ] **CI/CD Pipeline** - Automated testing/deployment
- [ ] **Database Migrations** - Automated schema updates
- [ ] **Monitoring** - Health checks, metrics
- [ ] **Caching Layer** - Redis for performance

---

## 💡 Future Ideas (Under Consideration)

**Possible Features:**

- Hardware key support (YubiKey, FIDO2)
- Self-destructing codes
- Time-limited sharing
- Emergency access
- Password manager integration
- Backup to cloud (encrypted)
- Desktop application (Electron)
- Kubernetes deployment
- Email-based TOTP
- SMS fallback codes
- OCRA Challenge-Response
- Push Notifications (like Duo)
- QR Code Generation - Share entries securely
- Time Zone Support - For travelers
- Multiple Profiles - Personal/Work separation

**Status:** Gathering feedback

---

## 📊 Version History

| Version | Status | Release Date | Highlights |
|---------|--------|--------------|------------|
| v0.1.0-alpha | 🟡 Current | Dec 2025 | Initial release, basic TOTP |
| v0.2.0 | 📅 Planned | Q1 2026 | Fix 2FA, stability |
| v0.3.0 | 📅 Planned | Q2 2026 | Android app |
| v0.4.0 | 📅 Planned | Q3 2026 | iOS app |
| v0.5.0 | 📅 Planned | Q4 2026 | Features & UX |
| v0.6.0 | 📅 Planned | Q1 2027 | Security enhancements |
| v0.7.0 | 📅 Planned | Q2 2027 | API & integrations |
| v0.8.0 | 📅 Planned | Q4 2026 | OAuth/OIDC login |
| v0.8.5 | 📅 Planned | Q1 2027 | SSL & proxy support |
| v0.9.0 | 📅 Planned | Q2 2027 | Steam/HOTP support |
| v1.0.0 | 📅 Planned | Q3 2027 | Stable release |

---

## 🎯 Development Priorities

**Current Focus (Dec 2025 - Feb 2026):**

1. Fix 2FA login bug
2. Complete registration flow
3. Add comprehensive tests
4. Security audit
5. Documentation improvements

**Next Up (Q1-Q2 2026):**

1. Android mobile app
2. iOS mobile app
3. Search & filtering
4. Categories/groups

**Later (Q3-Q4 2026):**

1. OAuth/OIDC integration (Google, GitHub, PocketID)
2. Reverse proxy & SSL support
3. Browser extensions
4. Steam Guard & HOTP

---

## 🗳️ Vote on Features

Want to influence the roadmap?

**Community Voting:**
- 👍 React to [GitHub Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)
- 💬 Comment on feature requests
- 🐛 Report bugs with priority labels

Most requested features get prioritized!

---

## 🤝 Contributing

Want to help build these features?

- 🔧 Check [open issues](https://github.com/PrzemekSkw/totp-sync/issues)
- 📖 Read [Development Guide](Development)
- 💬 Join discussions
- 🎯 Pick a feature and start coding!

**Especially Needed:**
- React Native developers for mobile apps
- OAuth/OIDC integration experts
- Security researchers for audits
- Technical writers for documentation

---

## 📢 Stay Updated

**Follow development:**
- ⭐ Star the repo for updates
- 👀 Watch releases
- 📧 Subscribe to discussions
- 🐦 Follow on social media (if available)

---

## ⏱️ Timeline Disclaimer

Dates are estimates and may change based on:
- Development complexity
- Community feedback
- Available resources
- Critical bug fixes

Alpha/beta software - expect delays! 😊

---

## 💖 Support Development

Speed up development:
- [GitHub Sponsors](https://github.com/sponsors/PrzemekSkw)
- [Buy Me a Coffee](https://buymeacoffee.com/przemekskw)
- [PayPal](https://paypal.me/przemekskw)

Your support helps dedicate more time to development!

---

**Last Updated:** December 2025