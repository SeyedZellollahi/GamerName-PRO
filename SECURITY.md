# Security Policy

## Supported Versions

| Version | Supported |
|:---:|:---:|
| 0.1.x | ✅ |
| < 0.1.0 | ❌ |

## Reporting a Vulnerability

**Please do NOT open a public issue for security vulnerabilities.**

Instead, email: **security@[your-domain]** (or use GitHub's [private vulnerability reporting](../../security/advisories/new))

You should receive a response within 48 hours.

## Scope

This project is a **client-side static web app** with no backend. The attack surface is limited to:

- **`localStorage`** — user data is stored locally
- **`navigator.clipboard`** — clipboard writes
- **External CDN libraries** — Font Awesome, Google Fonts, html2canvas
- **Image generation** — via html2canvas (client-side)

### Out of scope
- XSS in user-provided names (we use `textContent` where possible)
- Denial of service via huge Zalgo text (browser-limited)
- Issues in third-party libraries — please report upstream

## Best Practices

When contributing, avoid:
- `innerHTML` with user input (use `textContent`)
- `eval()` or `Function()` constructors
- Hardcoded credentials or API keys
- Loading untrusted scripts

Thank you for helping keep GamerName Pro safe! 🙏
