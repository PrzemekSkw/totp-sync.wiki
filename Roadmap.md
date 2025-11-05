# Roadmap

Planned features and improvements for TOTP Sync.

## ✅ v0.5.0-beta - CURRENT (November 2024)
- ✅ **WebAuthn/Passkey support** - Passwordless login with biometrics and security keys
- ✅ **Cross-device authentication** - Scan QR code with phone to login from desktop
- ✅ **Security key management** - Add/remove YubiKey, Touch ID, Windows Hello in Settings
- ✅ **Registration control** - `ALLOW_REGISTRATION` environment variable
- ✅ **Enhanced security** - FIDO2/WebAuthn standard support
- ✅ **Platform authenticators** - Touch ID, Face ID, Windows Hello, Android biometrics
- ✅ **Roaming authenticators** - YubiKey, Google Titan, USB security keys
- ✅ **.well-known/webauthn** - Domain verification support
- ✅ **Updated documentation** - WebAuthn setup guide and troubleshooting
**Status: Released** 🎉

## ✅ v0.4.0-beta - COMPLETED (October 2024)
- ✅ **Security upgrade** - Migrated to Node.js native crypto module
- ✅ **AES-256-GCM encryption** - Upgraded from AES-256-CBC with authentication
- ✅ **SQLite support** - Choose between PostgreSQL and SQLite
- ✅ **Node.js 20** - Updated runtime for better performance
- ✅ **Zero vulnerabilities** - Clean npm security audit
- ✅ **Breaking change** - Encryption system overhaul (migration required)
**Status: Released** 🎉

## ✅ v0.3.0-beta - COMPLETED (October 2024)
- ✅ **Search functionality** - Live filtering by account name and issuer
- ✅ Expandable search bar with smooth animations
- ✅ Result counter - Shows "X of Y" matches
- ✅ Empty state when no results found
- ✅ Client-side filtering for 100+ entries
**Status: Released** 🎉

## ✅ v0.2.0-beta - COMPLETED (October 2024)
- ✅ Fix 2FA Login - Now working correctly
- ✅ Fix Mandatory 2FA Registration - Flow completed
- ✅ UI Improvements - Removed unused icons, added custom branding
- ✅ Bug Fixes - Fixed white screen crashes
**Status: Released** 🎉

---

## 📱 Mobile (v0.6.0)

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

## 🍎 iOS Support (v0.7.0)

**iOS Application:**

- [ ] React Native iOS app
- [ ] Face ID / Touch ID support
- [ ] iCloud sync option
- [ ] Share extension (auto-fill codes)
- [ ] Apple Watch companion app
- [ ] iOS design guidelines

**Target:** Q3 2026

---

## ✨ Features (v0.8.0)

**User-Requested Features:**

- [x] **Search & Filter** - Find entries quickly ✅ (v0.3.0)
- [ ] **Categories/Groups** - Organize entries
- [ ] **Favorites** - Pin important entries to top
- [ ] **Icons Library** - Auto-match service icons
- [x] **Bulk Operations** - Select multiple entries ✅ (v0.3.0)
- [ ] **Entry Notes** - Add custom notes to entries
- [ ] **Tags** - Tag entries for organization
- [ ] **Sort Options** - By name, date, frequency

**Target:** Q4 2026

---

## 🔐 Security Enhancements (v0.9.0)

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

## 🌐 Integration & API (v0.10.0)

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

## 🔑 Authentication Methods (v0.11.0)

**Alternative Login Options:**

- [ ] **OAuth2/OIDC Support** - Social login integration
  - [ ] Google OAuth
  - [ ] GitHub OAuth
  - [ ] Microsoft Account
  - [ ] Custom OIDC provider (PocketID, Authelia, Keycloak)
  - [ ] Account linking (multiple methods per user)
- [ ] **SAML 2.0** - Enterprise SSO
- [x] **WebAuthn/Passkeys** - Passwordless login ✅ (v0.5.0)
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

**Target:** Q3 2027

---

## 🌐 Reverse Proxy & SSL (v0.12.0)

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

**Target:** Q4 2027

---

## 🔢 Additional OTP Types (v1.0.0)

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

**Target:** Q1 2028

---

## 👥 Multi-User & Teams (v1.1.0)

**Team Features:**

- [ ] **User Roles** - Admin, member, viewer
- [ ] **Shared Vaults** - Team shared entries
- [ ] **Permissions** - Granular access control
- [ ] **Activity Feed** - Team activity log
- [ ] **Admin Dashboard** - User management
- [ ] **Group Policies** - Enforce security rules
- [ ] **Usage Analytics** - Team usage statistics

**Target:** Q2 2028

---

## 🎨 UI/UX Improvements (Ongoing)

**Continuous Improvements:**

- [x] Dark mode support ✅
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

- [x] Hardware key support (YubiKey, FIDO2) ✅ (v0.5.0)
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
| v0.1.0-alpha | ✅ Released | Oct 2024 | Initial release, basic TOTP |
| v0.2.0-beta | ✅ Released | Oct 2024 | Fix 2FA, stability |
| v0.3.0-beta | ✅ Released | Oct 2024 | Search & filtering |
| v0.4.0-beta | ✅ Released | Oct 2024 | Security upgrade, native crypto |
| v0.5.0-beta | ✅ Released | Nov 2024 | WebAuthn/Passkeys, passwordless login |
| v0.6.0 | 📅 Planned | Q2 2026 | Android app |
| v0.7.0 | 📅 Planned | Q3 2026 | iOS app |
| v0.8.0 | 📅 Planned | Q4 2026 | Features & UX |
| v0.9.0 | 📅 Planned | Q1 2027 | Security enhancements |
| v0.10.0 | 📅 Planned | Q2 2027 | API & integrations |
| v0.11.0 | 📅 Planned | Q3 2027 | OAuth/OIDC authentication |
| v0.12.0 | 📅 Planned | Q4 2027 | Reverse proxy & SSL |
| v1.0.0 | 📅 Planned | Q1 2028 | Additional OTP types (production ready) |
| v1.1.0 | 📅 Planned | Q2 2028 | Multi-user & teams |

---

## 🎯 Development Priorities

**Current Focus (Nov 2024):**

1. ✅ Search functionality - COMPLETED!
2. ✅ 2FA fixes - COMPLETED!
3. ✅ WebAuthn/Passkeys - COMPLETED!
4. Testing and bug fixes
5. Community feedback gathering
6. Documentation improvements

**Next Up (Q1-Q2 2026):**

1. Android mobile app development
2. iOS mobile app development
3. Categories/groups
4. Sorting options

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

---

## ⏱️ Timeline Disclaimer

Dates are estimates and may change based on:
- Development complexity
- Community feedback
- Available resources
- Critical bug fixes

Beta software - expect changes! 😊

---

## 💖 Support Development

Speed up development:
- [GitHub Sponsors](https://github.com/sponsors/PrzemekSkw)
- [Buy Me a Coffee](https://buymeacoffee.com/przemekskw)
- [PayPal](https://paypal.me/przemekskw)

Your support helps dedicate more time to development!

---

**Last Updated:** November 2024