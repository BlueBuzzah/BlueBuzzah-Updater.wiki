# Privacy Policy

**Effective Date:** November 1, 2025

**Last Updated:** November 25, 2025

BlueBuzzah Updater is committed to protecting your privacy. This policy explains our data practices in simple, clear terms.

## Data Collection and Storage

**BlueBuzzah Updater operates entirely on your local device.**

- **All data stays on your computer** - No cloud storage. No external servers.
- **Firmware files cached locally** - Downloaded firmware versions stored in your application data directory for faster future updates
- **No usage tracking** - We don't collect analytics, telemetry, or usage statistics
- **No personal data collected** - The application does not request, store, or transmit any personal information

**What is stored locally:**
- Downloaded firmware releases (cached for reuse)
- Application preferences and settings
- Update logs (stored only on your device)

**What is NOT stored:**
- User accounts or profiles
- Device serial numbers or unique identifiers
- Location data
- Browsing history or app usage patterns

## Data Transmission

**BlueBuzzah Updater only communicates with GitHub to fetch firmware releases.**

### Internet Connections
The application makes network requests exclusively to:
1. **GitHub API** (`api.github.com`) - To retrieve available firmware releases
2. **GitHub Releases** (`github.com`) - To download firmware files

**What is transmitted:**
- Standard HTTP requests to GitHub's public API
- No personal information
- No device identifiers
- No usage metrics

**What is NOT transmitted:**
- Your device information
- Your update history
- Your installed firmware versions
- Any personally identifiable information

### Offline Operation
- Device detection works entirely offline
- Firmware installation requires no internet connection (if firmware already cached)
- Internet only required for initial firmware download

## Personal Information

**BlueBuzzah Updater does not collect, store, or transmit any personal information.**

- **No account creation required** - No sign-up process. No login credentials.
- **No email addresses** - We don't ask for or store contact information
- **No names or demographics** - The app doesn't know who you are
- **No payment information** - The application is completely free

## Third-Party Access

**No third-party services have access to your data.**

- **No analytics platforms** - No Google Analytics, Mixpanel, or similar services
- **No advertising networks** - No ads, no trackers
- **No crash reporting services** - No automatic crash reports sent externally
- **GitHub API only** - The sole external service used is GitHub's public release API

**GitHub's Role:**
- BlueBuzzah Updater fetches publicly available firmware releases from GitHub
- This uses standard HTTPS connections to GitHub's public API
- GitHub may log these requests per their own privacy policy: [https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement)
- We have no control over or access to GitHub's logs

## Data Control

**Users maintain complete control over all local data.**

You can:
1. **Clear cached firmware** - Delete downloaded firmware files from your application data
directory manually
2. **Uninstall completely** - Removing the application deletes all associated data
3. **Reset settings** - Reinstall the application for a fresh start

**Where your data is stored:**

| Platform | Location |
|----------|----------|
| **macOS** | `~/Library/Application Support/com.bluebuzzah.updater/` |
| **Windows** | `%APPDATA%\com.bluebuzzah.updater\` |

You can manually delete these directories at any time to remove all cached data.

## Children's Privacy

BlueBuzzah Updater does not knowingly collect any information from users of any age. The application:

- Does not require age verification
- Does not collect personal information from anyone, including children under 13
- Complies with COPPA (Children's Online Privacy Protection Act) by design through non-collection

## Security

**Privacy-by-design architecture ensures your data stays secure.**

### Local-First Security
- All operations happen on your device
- No data transmitted to external servers (except public GitHub API)
- No authentication tokens or credentials stored
- No session data maintained

### File System Security
- Application follows operating system permission models
- Only accesses device drives when explicitly updating connected CircuitPython devices
- No background processes or services
- No privileged escalation requests (except standard OS installation)

### Network Security
- All GitHub communications use HTTPS encryption
- No custom servers or backends
- No peer-to-peer connections
- No data collection endpoints

## Changes to Privacy Policy

We may update this privacy policy from time to time to reflect:
- Changes in application functionality
- Legal or regulatory requirements
- User feedback and transparency improvements

**How we notify you:**
- Updated privacy policy posted at: [https://github.com/BlueBuzzah/BlueBuzzah-Updater/blob/main/PRIVACY.md](https://github.com/BlueBuzzah/BlueBuzzah-Updater/blob/main/PRIVACY.md)
- "Last Updated" date at the top of this document
- Major changes announced in release notes

**Your continued use** of BlueBuzzah Updater after privacy policy updates constitutes acceptance of the revised policy.

## Open Source Transparency

BlueBuzzah Updater is open source software. You can:

- **Review the source code** at [https://github.com/BlueBuzzah/BlueBuzzah-Updater](https://github.com/BlueBuzzah/BlueBuzzah-Updater)
- **Verify our privacy claims** by inspecting the codebase
- **Audit network requests** to confirm only GitHub API is contacted
- **Build from source** if you prefer complete control

## Contact & Compliance

**Questions about this privacy policy?**

- **Email:** [Contact form or email address]
- **GitHub Issues:** [https://github.com/BlueBuzzah/BlueBuzzah-Updater/issues](https://github.com/BlueBuzzah/BlueBuzzah-Updater/issues)
- **Documentation:** [https://github.com/BlueBuzzah/BlueBuzzah-Updater/wiki](https://github.com/BlueBuzzah/BlueBuzzah-Updater/wiki)

**Compliance:**
- **GDPR** - No personal data collected, stored, or processed
- **CCPA** - No personal information sold or shared (because none is collected)
- **COPPA** - No data collection from children or any users

---

**Summary:** BlueBuzzah Updater is designed with privacy as a core principle. Your data stays on your device. We don't track you, profile you, or collect information about you. The application only connects to GitHub to download public firmware releases.

**Copyright © 2025 BlueBuzzah Partners. All rights reserved.**