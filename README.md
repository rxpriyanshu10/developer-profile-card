# Developer Profile Card

A responsive digital business card for Priyanshu Rajput, a software engineer based in Jabalpur, India.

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

Browser checks over local HTTP covered both themes at 320, 375, 768, and 1440 px, with no horizontal overflow or console errors. Checks also covered keyboard navigation, one project preview at a time, focus return, theme persistence, vCard contents, clipboard feedback and manual fallback, and the QR destination. All three project repositories and the Eventline demo opened. LinkedIn redirected signed-out visitors to its authentication wall.
