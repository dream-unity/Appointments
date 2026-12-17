# Appointments

A self-contained, encrypted appointment reader. Open [the published desk](https://philosophyofintelligence.life/appointments/) over HTTPS, or open the downloaded index.html in a current browser. Enter the separately provided access key. The page needs no account, analytics, network data feed or external JavaScript. The site’s reading fonts are optional.

## Publishing

The main site pins this repository’s `web-release` branch as a Git submodule at `appointments`. Test a new build on `main` before advancing `web-release` to that commit. Keep the site route out of navigation. Use synthetic fixtures for any public tests.

Only publish the reader and authenticated ciphertext. Never commit an access key, decrypted schedule, messages, source notes, or private test artifacts. The sealed payload uses AES-256-GCM with a fresh nonce and a PBKDF2-SHA256 key derived from a randomly generated access key. Treat anyone with the key as able to read that release permanently. A new release cannot revoke an old copy.

The lock clears the open view. If enabled, saved notes are encrypted in this browser using a separate key and random nonces. They do not sync across devices. Closing the page discards the unlock key. Check original correspondence before acting on any schedule.
