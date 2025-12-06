# Privacy Policy - Galici Extension for Mercado Público

Last updated: December 2024

## Overview

Galici Extension helps Chilean businesses submit bids to Mercado Público faster and easier. This extension operates entirely on your device and does not collect or transmit any personal data to external servers.

## Data Collection

### What We Collect
- **Authentication Token**: Your Mercado Público JWT token (JSON Web Token)
- **Connection Status**: Whether you're logged into Mercado Público

### What We DON'T Collect
- ❌ No personal information
- ❌ No browsing history
- ❌ No analytics or telemetry
- ❌ No usage statistics
- ❌ No cookies from other sites

## Data Storage

### Where Your Data is Stored
- **Locally Only**: All data stored in `chrome.storage.local` (encrypted by Chrome)
- **Never Transmitted**: Token never leaves your device
- **No Cloud Storage**: We don't have servers that store your data

### How Long Data is Stored
- Authentication token: 8 hours
- After 8 hours, token is automatically deleted
- When you logout from Mercado Público, token is immediately deleted

## Data Usage

### How We Use Your Token
- **Purpose**: Send bids to Mercado Público when you click "Submit" in Galici
- **Destination**: Token is only sent to mercadopublico.cl domains
- **Never Shared**: Not shared with Galici servers or third parties
- **User Control**: Bid submission only happens when you explicitly click "Submit"

### Additional Technical Services

To enable bid submission, the extension uses these external services:

- **IP Detection** (api.ipify.org): We obtain your public IP address, which is required by Mercado Público for bid validation. No personal data is sent.
- **reCAPTCHA** (www.google.com/recaptcha): We load Google reCAPTCHA script, which is required by Mercado Público for bot protection. No tracking data is sent.

These services are technically necessary for the extension to work and are required by Mercado Público's API.

### Permissions Required

| Permission | Why We Need It | How We Use It |
|------------|----------------|---------------|
| `storage` | Store authentication token locally | Save token to avoid re-login |
| `webRequest` | Capture token automatically | Intercept MP requests to get token |
| `tabs` | Communicate between pages | Sync status between Galici and MP tabs |
| `scripting` | Execute bid submission | Inject scripts into MP when you click Submit |
| `host_permissions (mercadopublico.cl)` | Access Mercado Público | Required to interact with MP website |
| `host_permissions (localhost)` | Development testing | Only for local development |

## Security

### Token Protection
- Obfuscated before storage (base64 + reverse)
- Chrome.storage.local is encrypted by browser
- Automatic expiration after 8 hours
- Cleared on logout

### What We Don't Do
- ❌ Send tokens to external servers
- ❌ Share data with third parties
- ❌ Track your activity
- ❌ Access other websites (only MP and localhost/galici.cl)
- ❌ Submit bids automatically (only when you click Submit)

## Third-Party Services

We use the following external services:
- **api.ipify.org**: To obtain your IP (required by MP)
- **Google reCAPTCHA**: For bot protection (required by MP)

We DO NOT use analytics, tracking, or telemetry services.

## Children's Privacy

This extension is designed for businesses and is not intended for children under 13.

## Changes to This Policy

We will update this policy if our practices change. Check the "Last updated" date at the top.

## Contact

Questions about privacy? Contact: galici2025@gmail.com

## Open Source

This extension's code is available for review to verify these privacy claims.

---

**Official Website:** https://github.com/IgnacioSilvaS/galici-extension  
**Support:** galici2025@gmail.com  
**Privacy:** galici2025@gmail.com
