# XHit

Local Manifest V3 Chrome extension for deleting posts, replies, reposts, and likes on X (Twitter) directly from an active browser session.

## Setup

1. Clone this repository.
2. Open `chrome://extensions/` in a Chromium browser and enable Developer mode.
3. Click Load unpacked and select the `XHit` directory containing `manifest.json`.

## Usage

### Live Timeline Mode
1. Log into `https://x.com`.
2. Open the XHit popup, choose targets (Posts, Replies, Reposts, Likes), select a speed profile (`Safe`, `Balanced`, or `Turbo`), and optionally enable Dry Run first.
3. Start the wipe and keep the tab open until completion.

### Archive Mode (Over 3,200 Posts)
1. Download your X data archive and locate `data/tweets.js`.
2. Open Archive Wiper from the extension popup, load `tweets.js` (or a tweet CSV), filter by date or keyword, export a local backup if needed, and run batch deletion.

## Privacy

Runs locally inside the browser session with no external servers or credential storage.

## License

MIT License. See [LICENSE](LICENSE).
