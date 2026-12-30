# Social Media Time Warden

A browser extension and dashboard that track how long you spend on social media and step in when you reach your limit.

Built for the Postman Web Dev Challenge.

## What it does

- **Tracks time** on X, Facebook, Instagram, TikTok, YouTube and Snapchat
- **Daily limits** for each site, with a warning at 80%
- **Steps in** at the limit with a popup: snooze for 5 minutes, close the tab or dismiss
- **Dashboard** with today's usage and your limits

## How it's built

| Part | Folder | Technology |
|---|---|---|
| Extension | `browser-extension` | Chrome Manifest V3, JavaScript |
| Dashboard | `web-app` | Next.js, React, TypeScript, Tailwind CSS |
| API | `mcp-server` | Node.js, Express, Supabase (PostgreSQL) |

## Run it locally

You need Node.js 18+ and Chrome or Edge.

```bash
git clone https://github.com/YonAndualem/social-media-time-warden.git
cd social-media-time-warden
```

**API** (http://localhost:3001):

```bash
cd mcp-server
npm install
cp .env.example .env    # add your Supabase details
npm start
```

**Dashboard** (http://localhost:3000), in a second terminal:

```bash
cd web-app
npm install
npm run dev
```

**Extension:** open `chrome://extensions`, turn on **Developer mode**, choose **Load unpacked** and select the `browser-extension` folder.

## More

- [Setup guide](SETUP.md)
- [Database setup](docs/supabase-setup.md)
- [API notes](docs/api-design.md)
- [Testing the popups](POPUP_TESTING.md)

[MIT License](LICENSE)
