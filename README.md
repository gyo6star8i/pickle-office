# Pickle Office

A personal, password-locked dashboard page served with GitHub Pages.

- `index.html` contains only the unlock screen plus an encrypted payload
  (PBKDF2-HMAC-SHA256, 210,000 iterations → AES-256-GCM, decrypted in the browser).
- The dashboard content itself is never stored here in plaintext.
- No issue reporting, no collaboration: this repository is a private delivery
  vehicle for one page.

URL: https://gyo6star8i.github.io/pickle-office/
