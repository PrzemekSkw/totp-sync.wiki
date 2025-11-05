# Welcome to TOTP Sync Wiki

**TOTP Sync** is a self-hosted two-factor authentication (2FA) application with web interface, cross-device synchronization, and WebAuthn/passkey support.

## 📌 Current Version

**v0.5.0-beta** (November 2024)

Latest features:
- ✅ WebAuthn/Passkey passwordless login
- ✅ Cross-device authentication (QR code)
- ✅ Security key management (YubiKey, Touch ID, etc.)
- ✅ Search & filtering
- ✅ 2FA working correctly
- ✅ SQLite & PostgreSQL support

## 📚 Documentation

### Getting Started
- **[Installation Guide](Installation-Guide)** - How to install and setup
- **[Quick Start](Quick-Start)** - Get running in 5 minutes
- **[User Guide](User-Guide)** - Complete usage documentation
- **[Configuration](Configuration)** - Environment variables and settings

### Features & Usage
- **[WebAuthn Setup](WebAuthn-Setup)** - Passwordless login guide
- **[Import Guide](Import-Guide)** - Migrate from other 2FA apps
- **[Search & Filtering](Search-Guide)** - Finding entries quickly
- **[Import/Export](Import-Export)** - Backup and restore

### Help & Support
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Security Best Practices](Security)** - Keep your account safe

### Development
- **[API Documentation](API-Documentation)** - For developers
- **[Development Guide](Development)** - Contributing guidelines
- **[Roadmap](Roadmap)** - Planned features and timeline
- **[Changelog](Changelog)** - Version history

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/PrzemekSkw/totp-sync.git
cd totp-sync

# Setup environment
cp .env.example .env

# Generate secrets
openssl rand -base64 32  # JWT_SECRET
openssl rand -hex 16     # ENCRYPTION_KEY

# Edit .env with your secrets
nano .env

# Start application
docker compose up -d
```

Open http://localhost:5173 in your browser.

## ✨ Key Features

### 🔐 Security & Authentication
- **WebAuthn/Passkeys** - Login with Touch ID, Face ID, Windows Hello
- **Security Keys** - YubiKey, Google Titan, FIDO2 hardware keys
- **Cross-device** - Scan QR with phone to login from desktop
- **2FA Protection** - Secure your TOTP Sync account with 2FA
- **AES-256-GCM** - End-to-end encryption for secrets
- **Backup Codes** - Emergency access recovery

### 🔍 Organization
- **Live Search** - Instant filtering as you type
- **Bulk Operations** - Select and manage multiple entries
- **Import/Export** - JSON, otpauth URI formats
- **Compatible** - Works with Google Authenticator, Authy, etc.

### 🎨 User Experience
- **Dark Mode** - Easy on the eyes
- **Responsive** - Works on desktop, tablet, mobile
- **Fast** - Client-side filtering for 100+ entries
- **Modern UI** - Clean, intuitive interface

### 🔄 Synchronization
- **Cross-device sync** - Access from any device
- **Self-hosted** - Full control over your data
- **PostgreSQL or SQLite** - Choose your database
- **Docker** - Easy deployment and updates

## 🆕 What's New in v0.5.0

### WebAuthn/Passkey Support
Login without passwords using:
- 🖐️ Touch ID (Mac, iPhone, iPad)
- 👤 Face ID (iPhone, iPad)
- 🪟 Windows Hello (face/fingerprint)
- 🤖 Android biometrics
- 🔑 YubiKey and other FIDO2 keys
- 📱 Cross-device authentication (phone → desktop)

### Security Enhancements
- Multiple authenticators support
- Security key management interface
- Registration control (enable/disable signups)
- Enhanced HTTPS/domain verification

See full [Changelog](Changelog) for details.

## 🗺️ Project Status

### Current Status: **Beta** 🟡

The web application is in **beta testing**:
- ✅ Core features stable and working
- ✅ Security audited and encrypted
- ✅ Production-ready with caution
- 🔄 Minor features still in development
- 📱 Mobile apps planned for v1.0.0 (2027)

### What Works:
- ✅ User registration and login
- ✅ WebAuthn/Passkey authentication
- ✅ 2FA (TOTP) for account security
- ✅ TOTP entry management
- ✅ Search and filtering
- ✅ Import/Export (JSON, otpauth)
- ✅ Dark mode
- ✅ Docker deployment
- ✅ PostgreSQL and SQLite

### In Development:
- 🔄 Categories and groups (v0.6.0)
- 🔄 Entry notes and tags (v0.6.0)
- 🔄 Favorites/pinning (v0.6.0)
- 🔄 Drag & drop sorting (v0.7.0)
- 🔄 Icons library (v0.7.0)
- 🔄 Browser extension (v0.8.0)

See [Roadmap](Roadmap) for future plans.

## 📋 Requirements

- **Docker** & Docker Compose
- **2GB RAM** minimum (4GB recommended)
- **500MB disk space**
- **Modern browser** (Chrome, Firefox, Safari, Edge)

For WebAuthn:
- **HTTPS** in production (localhost works with HTTP)
- **Browser with WebAuthn support** (all modern browsers)

## 🤝 Contributing

We welcome contributions!

- 🐛 [Report bugs](https://github.com/PrzemekSkw/totp-sync/issues)
- 💡 [Request features](https://github.com/PrzemekSkw/totp-sync/discussions)
- 🔧 [Submit pull requests](https://github.com/PrzemekSkw/totp-sync/pulls)
- 📖 [Improve documentation](https://github.com/PrzemekSkw/totp-sync/wiki)

See [Development Guide](Development) for contribution guidelines.

## 📞 Support

**Need Help?**
- 📖 Check the [User Guide](User-Guide)
- 🔍 Search [existing issues](https://github.com/PrzemekSkw/totp-sync/issues)
- 💬 Ask in [Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)
- 🐛 [Open new issue](https://github.com/PrzemekSkw/totp-sync/issues/new)

**Stay Updated:**
- ⭐ [Star the repository](https://github.com/PrzemekSkw/totp-sync)
- 👀 Watch releases on GitHub
- 📧 Subscribe to discussions

## 💖 Support Development

Help make TOTP Sync better:

- ☕ [Buy Me a Coffee](https://buymeacoffee.com/przemekskw)
- 💰 [PayPal](https://paypal.me/przemekskw)
- 💝 [GitHub Sponsors](https://github.com/sponsors/PrzemekSkw)

Your support helps:
- Dedicate more time to development
- Add new features faster
- Reach mobile app development sooner
- Cover infrastructure costs

## 🔒 Security

**Found a security vulnerability?**

Please DO NOT open a public issue. Instead:
- 📧 Email: [your-email] (add your email)
- 🔐 Report privately via GitHub Security tab

We take security seriously and will respond promptly.

## 📄 License

MIT License - see [LICENSE](https://github.com/PrzemekSkw/totp-sync/blob/main/LICENSE) file.

Free to use for personal and commercial purposes.

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=PrzemekSkw/totp-sync&type=Date)](https://star-history.com/#PrzemekSkw/totp-sync&Date)

---

<p align="center">
  <strong>Self-hosted • Secure • Open Source</strong>
</p>

<p align="center">
  Made with ❤️ by <a href="https://github.com/PrzemekSkw">PrzemekSkw</a>
</p>

<p align="center">
  <sub>v0.5.0-beta • November 2024</sub>
</p>