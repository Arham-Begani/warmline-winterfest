# Warmline

An offline check-in board for a small group during a winter outage. Warmline helps one coordinator record who has replied, who hasn't been reached and who needs follow-up first.

**[Try the hosted demo](https://warmline-winterfest.vercel.app/)**. Choose **Load sample board** to try it without entering private information. [Watch the 3:00 judging demo](https://youtu.be/x0gaEF_Z-TI).

## Run locally

```sh
python -m http.server 8000
```

Open `http://localhost:8000`. Visit once online so the service worker caches the app. Then switch the browser offline, reload, and try changing a check-in or downloading a handoff. You can also open `index.html` directly for a standalone copy; service-worker caching requires localhost or HTTPS.

## What it does

- Shows checked-in and unanswered totals, with an explicit priority status.
- Stores the board and a next-round checklist locally in the browser.
- Downloads a timestamped plain-text handoff without sending anything.

No account, analytics, phone-number collection, automatic messages, external API calls, or sync. Clearing browser storage removes the board. Warmline is a demonstration, not an emergency service, and does not determine whether anyone is safe. Use sample data when presenting it.

## Evidence and disclosure

Checked in Chromium at mobile width, including offline reload, an offline status edit, persistence on a second reload, and a download with the updated priority. These are browser tests, not deployment in a real outage.

The project was made for Hackstead Winterfest during the build window. ChatGPT generated the HTML, CSS, and JavaScript and assisted with testing, write-up, and the demo. The demo shows real working software with fictional data; its narration and instrumental soundtrack were synthesized for the entry.
