# AI Content Generation Studio

An AI-powered writing studio built with HTML, CSS, and vanilla JavaScript, designed to generate blogs, social media captions, scripts, proposals, and other written content with Google's Gemini API.

## Features

- Multiple content-generation templates.
- Controls for tone, length, audience, purpose, keywords, and output format.
- Generated-content utilities, including copy, download, and print.
- Responsive interface and theme styling.

## Technology

- HTML5
- CSS3
- JavaScript
- Google Gemini API

## Run locally

1. Download or clone this repository.
2. Open `config.js` and replace `YOUR_GEMINI_API_KEY` with your own Gemini API key.
3. Open `index.html` in a browser. If needed, start a local server:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/).

## Security

The repository configuration contains only a placeholder API key. A key placed in browser JavaScript is visible to users. Do not deploy a public client-side app with an unrestricted key. For production, route API requests through a backend/serverless function and keep the key in server-side environment variables.

If a real key was committed previously, revoke or rotate it. Removing it from the latest file does not erase it from Git history.

## AI usage

See [AI_USAGE.md](AI_USAGE.md) for prompt inputs, responsible review, and privacy considerations.

## License

Add the license applicable to the original project before redistributing it.
