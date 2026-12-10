# xphonesoftware.com

Static website for **xphonesoftware**, hosted on GitHub Pages.

## Structure

- `CNAME` — Custom domain (`xphonesoftware.com`)
- `index.html` — Studio homepage
- `styles.css` — Shared styling (zero external dependencies)
- `vimboard/privacy/index.html` — VimBoard Privacy Policy (`https://xphonesoftware.com/vimboard/privacy/`)

## GoDaddy DNS Setup (One-Time)

In GoDaddy DNS for `xphonesoftware.com`, **leave all Google Workspace `MX` and `TXT` records untouched**, and set:

| Type  | Name | Value / Points To          |
| ----- | ---- | -------------------------- |
| A     | `@`  | `185.199.108.153`          |
| A     | `@`  | `185.199.109.153`          |
| A     | `@`  | `185.199.110.153`          |
| A     | `@`  | `185.199.111.153`          |
| CNAME | `www`| `<github-username>.github.io` |

Remove any old GoDaddy parked/template `A` record for `@` or conflicting `www` record.

## GitHub Pages Setup (One-Time)

1. Repo **Settings → Pages**
2. Source: **Deploy from a branch** → `main` / `/ (root)`
3. Custom domain: `xphonesoftware.com` (auto-loaded from `CNAME`)
4. Once DNS propagates, check **Enforce HTTPS**.
