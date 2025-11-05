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

## 📋 v0.6.0-beta - Organization & Management

**Entry Organization:**

- [ ] **Categories/Groups** - Organize entries into custom groups
  - [ ] Create, edit, delete categories
  - [ ] Assign entries to categories
  - [ ] Color-coded categories
  - [ ] Category-based filtering
- [ ] **Sort Options** - Multiple sorting methods
  - [ ] By name (A-Z, Z-A)
  - [ ] By date added (newest/oldest)
  - [ ] By last used
  - [ ] By category
  - [ ] Custom manual order
- [ ] **Favorites** - Pin important entries to top
  - [ ] Star/favorite toggle
  - [ ] Favorites section at top
  - [ ] Quick access to most-used codes
- [ ] **Entry Notes** - Add custom notes to entries
  - [ ] Multi-line text notes
  - [ ] Timestamps
  - [ ] Edit/delete notes
- [ ] **Tags** - Tag entries for flexible organization
  - [ ] Create custom tags
  - [ ] Multiple tags per entry
  - [ ] Tag-based filtering
  - [ ] Tag management interface

**Target:** Q1 2025

---

## 🎨 v0.7.0-beta - UI/UX Enhancements

**User Experience:**

- [ ] **Drag & Drop** - Reorder entries manually
- [ ] **Icons Library** - Auto-match service icons
  - [ ] 500+ pre-loaded service icons
  - [ ] Custom icon upload
  - [ ] Icon search
- [ ] **Customizable Themes** - Multiple color schemes
  - [ ] Light/Dark mode presets
  - [ ] Custom color picker
  - [ ] Theme export/import
- [ ] **Accessibility** - WCAG 2.1 compliance
  - [ ] Screen reader support
  - [ ] Keyboard navigation
  - [ ] High contrast mode
  - [ ] Font size options
- [ ] **Animation Polish** - Smoother transitions
- [ ] **Loading States** - Better feedback during operations
- [ ] **Responsive Design** - Improved mobile web experience

**Target:** Q2 2025

---

## 🌐 v0.8.0-beta - Integration & Export

**Import/Export Improvements:**

- [ ] **Backup Schedule** - Automated backups
  - [ ] Daily/weekly/monthly schedules
  - [ ] Encrypted backup files
  - [ ] Cloud storage integration (optional)
- [ ] **Export Formats** - Multiple export options
  - [ ] Encrypted JSON
  - [ ] Plain JSON (for migration)
  - [ ] CSV format
  - [ ] QR code sheet (PDF)
- [ ] **Import Plugins** - Direct import from popular apps
  - [ ] Aegis Authenticator
  - [ ] andOTP
  - [ ] FreeOTP+
  - [ ] Microsoft Authenticator
  - [ ] 1Password
- [ ] **Browser Extension** - Chrome/Firefox auto-fill
  - [ ] Auto-fill TOTP codes
  - [ ] Context menu integration
  - [ ] Quick copy to clipboard

**Target:** Q3 2025

---

## 🔐 v0.9.0-beta - Security & Authentication

**Advanced Security:**

- [ ] **OAuth2/OIDC Support** - Social login integration
  - [ ] Google OAuth
  - [ ] GitHub OAuth
  - [ ] Microsoft Account
  - [ ] Custom OIDC provider (PocketID, Authelia, Keycloak)
  - [ ] Account linking (multiple methods per user)
- [ ] **Session Management** - View/revoke active sessions
  - [ ] List all active sessions
  - [ ] Device information
  - [ ] Location tracking
  - [ ] Remote logout
- [ ] **Vault Password** - Master password for extra encryption
- [ ] **Password History** - Track password changes
- [ ] **Failed Login Alerts** - Email notifications
- [ ] **Rate Limiting** - Prevent brute force
- [ ] **Audit Log** - Track all account activities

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

**Target:** Q4 2025

---

## 🌍 v0.10.0-beta - Internationalization & Production

**Going Global:**

- [ ] **Multi-language Support** - i18n implementation
  - [ ] English (default)
  - [ ] Polish
  - [ ] German
  - [ ] French
  - [ ] Spanish
  - [ ] Italian
  - [ ] Portuguese
  - [ ] Japanese
  - [ ] Chinese (Simplified)
  - [ ] Community translations
- [ ] **Reverse Proxy & SSL** - Production deployment
  - [ ] Built-in HTTPS support
  - [ ] Let's Encrypt integration
  - [ ] Nginx Proxy Manager support
  - [ ] Traefik labels
  - [ ] Caddy configuration
- [ ] **Performance Optimization** - Faster load times
  - [ ] Code splitting
  - [ ] Lazy loading
  - [ ] Caching improvements
- [ ] **Production Hardening** - Enterprise-ready
  - [ ] Health checks
  - [ ] Metrics/monitoring
  - [ ] IP Whitelist
  - [ ] SAML 2.0 support

**Target:** Q1 2026

---

## 🔢 v0.11.0-beta - Advanced OTP Types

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

**Target:** Q2 2026

---

## 🔗 v0.12.0-beta - API & Integrations

**Developer Features:**

- [ ] **Public API** - REST API for developers
  - [ ] API key management
  - [ ] Rate limiting
  - [ ] Comprehensive documentation
  - [ ] SDK libraries (Node.js, Python, Go)
- [ ] **Webhooks** - Real-time event notifications
  - [ ] Entry created/updated/deleted
  - [ ] Login events
  - [ ] Security alerts
- [ ] **CLI Tool** - Command-line interface
  - [ ] List entries
  - [ ] Generate codes
  - [ ] Import/export
  - [ ] Backup management
- [ ] **Zapier Integration** - Connect with other apps
- [ ] **LDAP/SSO Support** - Enterprise authentication

**Target:** Q3 2026

---

## 👥 v0.13.0-beta - Multi-User & Teams

**Team Features:**

- [ ] **User Roles** - Admin, member, viewer
- [ ] **Shared Vaults** - Team shared entries
- [ ] **Permissions** - Granular access control
- [ ] **Activity Feed** - Team activity log
- [ ] **Admin Dashboard** - User management
- [ ] **Group Policies** - Enforce security rules
- [ ] **Usage Analytics** - Team usage statistics
- [ ] **Invite System** - Email invitations
- [ ] **Team Billing** - Subscription management

**Target:** Q4 2026

---

## 📱 v1.0.0 - Android Application (MAJOR RELEASE)

**Native Android App:**

- [ ] **React Native Android app** - Native mobile experience
- [ ] **QR code scanner** - Built-in camera scanner
- [ ] **Biometric authentication** - Fingerprint and face unlock
- [ ] **Offline mode** - Work without internet
  - [ ] Local encrypted cache
  - [ ] Sync when online
  - [ ] Conflict resolution
- [ ] **Push notifications** - Real-time sync alerts
- [ ] **Material Design 3** - Modern Android UI
- [ ] **Widget Support** - Home screen widgets
- [ ] **Auto-fill Service** - System-wide auto-fill
- [ ] **Wear OS Support** - Smartwatch companion app
- [ ] **Background sync** - Automatic synchronization
- [ ] **Share Sheet** - Share codes securely
- [ ] **App Shortcuts** - Quick actions
- [ ] **Play Store Release** - Official release

**Target:** Q2 2027

---

## 🍎 v1.1.0 - iOS Application

**Native iOS App:**

- [ ] **React Native iOS app** - Native iOS experience
- [ ] **Face ID / Touch ID** - Biometric authentication
- [ ] **iCloud sync option** - Native cloud backup
- [ ] **Share extension** - Auto-fill codes system-wide
- [ ] **iOS Shortcuts** - Siri integration
- [ ] **Apple Watch** - Companion watchOS app
- [ ] **iOS Widgets** - Home/Lock screen widgets
- [ ] **Focus Mode** - iOS Focus integration
- [ ] **Handoff Support** - Continue on other devices
- [ ] **App Store Release** - Official release

**Target:** Q4 2027

---

## 🎨 UI/UX Improvements (Ongoing)

**Continuous Improvements:**

- [x] Dark mode support ✅
- [x] Search functionality ✅
- [ ] Drag & drop reordering (v0.7.0)
- [ ] Customizable themes (v0.7.0)
- [ ] Accessibility improvements (v0.7.0)
- [ ] Multiple language support (v0.10.0)
- [ ] Responsive design refinements
- [ ] Animation polish
- [ ] Loading state improvements
- [ ] Error message clarity

---

## 🔧 Technical Improvements (Ongoing)

**Under the Hood:**

- [x] Node.js native crypto ✅ (v0.4.0)
- [x] SQLite support ✅ (v0.4.0)
- [x] WebAuthn implementation ✅ (v0.5.0)
- [ ] Performance optimization (v0.10.0)
- [ ] Code refactoring
- [ ] Test coverage - Unit & integration tests
- [ ] Documentation - API docs, code comments
- [ ] CI/CD Pipeline - Automated testing/deployment
- [ ] Database migrations - Automated schema updates
- [ ] Monitoring - Health checks, metrics
- [ ] Caching layer - Redis for performance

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
- Push Notifications (like Duo Mobile)
- QR Code Generation - Share entries securely
- Time Zone Support - For travelers
- Multiple Profiles - Personal/Work separation
- Family Sharing - Share with family members
- Temporary Access Codes - One-time share links

**Status:** Gathering feedback

---

## 📊 Version History

| Version | Status | Release Date | Highlights |
|---------|--------|--------------|------------|
| v0.1.0-alpha | ✅ Released | Oct 2024 | Initial release, basic TOTP |
| v0.2.0-beta | ✅ Released | Oct 2024 | 2FA fixes, stability |
| v0.3.0-beta | ✅ Released | Oct 2024 | Search & filtering |
| v0.4.0-beta | ✅ Released | Oct 2024 | Security upgrade, SQLite |
| v0.5.0-beta | ✅ Released | Nov 2024 | WebAuthn/Passkeys |
| v0.6.0-beta | 📅 Planned | Q1 2025 | Categories, tags, favorites, notes, sorting |
| v0.7.0-beta | 📅 Planned | Q2 2025 | UI/UX enhancements, icons |
| v0.8.0-beta | 📅 Planned | Q3 2025 | Import/export, browser extension |
| v0.9.0-beta | 📅 Planned | Q4 2025 | OAuth, advanced security |
| v0.10.0-beta | 📅 Planned | Q1 2026 | i18n, production features |
| v0.11.0-beta | 📅 Planned | Q2 2026 | Steam Guard, HOTP, OCRA |
| v0.12.0-beta | 📅 Planned | Q3 2026 | API, webhooks, CLI |
| v0.13.0-beta | 📅 Planned | Q4 2026 | Multi-user, teams |
| **v1.0.0** | 📅 Planned | **Q2 2027** | **🎉 Android App (MAJOR)** |
| v1.1.0 | 📅 Planned | Q4 2027 | iOS App |

---

## 🎯 Development Priorities

**Current Focus (Nov 2024):**

1. ✅ Search functionality - COMPLETED!
2. ✅ 2FA fixes - COMPLETED!
3. ✅ WebAuthn/Passkeys - COMPLETED!
4. Testing and bug fixes
5. Community feedback gathering
6. Documentation improvements

**Next Up (Q1 2025 - v0.6.0):**

1. Categories and groups implementation
2. Sorting options (by name, date, custom)
3. Favorites/pinning system
4. Entry notes feature
5. Tags system

**Then (Q2 2025 - v0.7.0):**

1. Icons library integration
2. Drag & drop reordering
3. Customizable themes
4. Accessibility improvements
5. UI/UX polish

**Later (Q3-Q4 2025):**

1. Browser extension
2. OAuth/OIDC integration
3. Advanced security features
4. Import/export improvements

**2026 Focus:**

1. i18n and translations
2. Additional OTP types (Steam, HOTP)
3. Public API
4. Multi-user support

**2027 - The Big One:**

1. 🎉 **Android Mobile App (v1.0.0)**
2. iOS Mobile App (v1.1.0)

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
- 📖 Read [CONTRIBUTING.md](CONTRIBUTING.md)
- 💬 Join discussions
- 🎯 Pick a feature and start coding!

**Especially Needed:**
- Frontend developers for UI/UX features
- React Native developers (for future mobile apps)
- OAuth/OIDC integration experts
- Security researchers for audits
- Technical writers for documentation
- Translators for internationalization

---

## 📢 Stay Updated

**Follow development:**
- ⭐ [Star the repo](https://github.com/PrzemekSkw/totp-sync) for updates
- 👀 Watch releases on GitHub
- 📧 Subscribe to [discussions](https://github.com/PrzemekSkw/totp-sync/discussions)
- 🐦 Follow [@PrzemekSkw](https://github.com/PrzemekSkw) on GitHub

---

## ⏱️ Timeline Disclaimer

**Important Notes:**

- All dates are **estimates** and subject to change
- Development is done in **free time**
- Priorities may shift based on:
  - Community feedback
  - Critical bugs
  - Security issues
  - Available resources
- Beta software - expect changes and breaking updates
- v1.0.0 (Android) is the first **production-ready** release

**Current Status:**
- 🔵 Web app: **Beta** (v0.5.0-beta)
- 🟡 Mobile apps: **Planned** (v1.0.0+)
- 🟢 Production: **2027 target**

---

## 💖 Support Development

Help speed up development and reach v1.0.0 faster!

**Support Options:**
- ☕ [Buy Me a Coffee](https://buymeacoffee.com/przemekskw)
- 💰 [PayPal](https://paypal.me/przemekskw)
- 💝 [GitHub Sponsors](https://github.com/sponsors/PrzemekSkw)

Your support helps:
- Dedicate more time to development
- Reach mobile app development sooner
- Cover infrastructure costs
- Improve documentation

Every contribution matters! ❤️

---

## 📝 Release Strategy

**Beta Phase (v0.x):**
- Web application only
- Regular updates
- Breaking changes possible
- Community feedback driven

**Production Phase (v1.0.0+):**
- Android app release
- Stable API
- Semantic versioning
- Long-term support
- iOS app (v1.1.0)

**Support:**
- Latest version: Full support
- Previous version: Bug fixes only
- Older versions: Security patches only

---

**Last Updated:** November 2024

---

<p align="center">
  <strong>🚀 The journey to v1.0.0 starts now!</strong>
</p>

<p align="center">
  Made with ❤️ by <a href="https://github.com/PrzemekSkw">PrzemekSkw</a>
</p>