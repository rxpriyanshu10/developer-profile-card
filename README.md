# Developer Profile Card

A responsive digital business card for Priyanshu Rajput, a software engineer based in Jabalpur, India.

[Live demo](https://priyanshu-profile-card.vercel.app/)

## Features

- Light and dark themes follow the device preference and remember manual choices.
- The React, Node.js, and PostgreSQL badges open previews of HiveCode, Alcovia AI Tools, and Eventline.
- Save Contact downloads a vCard. Copy Email provides feedback and a manual fallback when clipboard access is unavailable.
- Share Profile flips the card to a QR code. The card also displays live India Standard Time and links to GitHub and LinkedIn.

## Technical approach

The entire site is in `index.html`, with embedded CSS, vanilla JavaScript, and inline SVG. It has no build step, backend, runtime dependencies, or environment variables. The browser generates the QR code and vCard locally. The QR uses the current hosted page by default and falls back to GitHub for local previews.

## Run locally

Open `index.html` in a modern browser. To test over HTTP with Python 3, run this command from the project directory and open [http://127.0.0.1:8000](http://127.0.0.1:8000).

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## Testing

- Local and Vercel browser checks passed in both themes at 320, 375, 768, and 1440 px, with no horizontal overflow or console errors. Checks covered keyboard controls, project previews, focus return, and theme persistence.
- The public production URL returned HTTP 200 without authentication. The downloaded vCard contained the expected name and email, the system clipboard matched the copied address, and the rendered QR decoded to the permanent production URL. A local test with clipboard access blocked verified the manual fallback.
- All three project repositories and the Eventline demo opened. LinkedIn redirected signed-out visitors to its authentication wall.
