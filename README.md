# Synthetic User Testing

An AI-powered user testing tool that runs a product or design through a structured, six-step evaluation from the perspective of a synthetic user — fast qualitative feedback without scheduling live sessions.

## How it works

You describe the product and the user you want to simulate, and the tool walks through a guided six-step flow, generating persona-grounded reactions, friction points, and suggestions at each stage. It’s meant as a quick first-pass sanity check to surface obvious usability issues before putting something in front of real people.

## Architecture

A lightweight single-page app backed by one serverless function that proxies requests to the model, so the API key stays server-side and never reaches the browser.

```
synthetic-testing/
  api/
    chat.js        Serverless proxy — keeps the API key server-side
  public/
    index.html     The full app (UI + step flow)
  vercel.json      Routing config
```

## Stack

- **Frontend:** Single self-contained `index.html` — HTML, CSS, vanilla JavaScript, no build step
- **Backend:** Node.js serverless function on Vercel
- **Model:** Anthropic Claude

## Deployment

Deploys to Vercel as-is. Set one environment variable in the Vercel dashboard:

| Variable | Value |
|----------|-------|
| `ANTHROPIC_API_KEY` | Your Anthropic API key |

The key is only ever read server-side inside `api/chat.js` — it is never exposed to the client. The app also sets `noindex, nofollow` so it stays out of search results, and can be password-protected at the hosting or proxy layer.
