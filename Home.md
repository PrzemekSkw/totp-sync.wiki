# Welcome to TOTP Sync Wiki

**TOTP Sync** is a self-hosted two-factor authentication (2FA) application with web interface and cross-device synchronization.

## ⚠️ Project Status

This project is currently in **alpha stage**. See [Known Issues](#known-issues) before using.

## 📚 Documentation

- **[Installation Guide](Installation-Guide)** - How to install and setup
- **[Configuration](Configuration)** - Environment variables and settings
- **[User Guide](User-Guide)** - How to use the application
- **[Import Guide](Import-Guide)** - Migrate from other 2FA apps
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[API Documentation](API-Documentation)** - For developers
- **[FAQ](FAQ)** - Frequently asked questions
- **[Roadmap](Roadmap)** - Planned features

## 🚀 Quick Start
```bash
git clone https://github.com/PrzemekSkw/totp-sync.git
cd totp-sync
cp .env.example .env
# Edit .env with your secrets
docker compose up -d
```

Open http://localhost:5173

## ⚠️ Known Issues

- **2FA Login**: Currently broken - do NOT enable 2FA in Settings
- **Mandatory 2FA Registration**: Disabled temporarily

## 🤝 Contributing

See [Development](Development) guide for contribution guidelines.

## 📞 Support

- 🐛 [Report bugs](https://github.com/PrzemekSkw/totp-sync/issues)
- 💬 [Discussions](https://github.com/PrzemekSkw/totp-sync/discussions)
- ❤️ [Sponsor the project](https://github.com/sponsors/PrzemekSkw)
