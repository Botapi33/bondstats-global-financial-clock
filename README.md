# BondStats Global Financial Clock

Minimal, mobile-friendly visualization of the global financial day.

## Features

- Real live analog + digital clocks for Tokyo, Singapore, Hong Kong, London and New York
- Automatic daylight-saving handling through the browser's IANA timezone database
- 24-hour liquidity handover visualization
- London–New York overlap highlight
- Live system-state explanation
- Manual UTC scrubber for exploring different times of day
- No API keys, frameworks or external dependencies
- GitHub Pages ready

## Deploy with GitHub Pages

1. Create a new GitHub repository.
2. Upload the files from this repo.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose `main` and `/ (root)`.
6. Save.

## Important note

The clocks are live and real. The `Core hours` indicators are intentionally simplified educational reference windows rather than official exchange-status feeds. Local holidays, market-specific lunch breaks, settlement cut-offs and other infrastructure schedules may differ.

## Structure

- `index.html` — complete application
- `README.md` — usage and deployment
- `LICENSE` — MIT license
