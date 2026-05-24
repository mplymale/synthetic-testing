# Synthetic User Testing

A 6-step AI-powered user testing tool. Deploy to Vercel, password-protect via Squarespace or your own method.

## Project structure

```
synthetic-testing/
├── api/
│   └── chat.js       ← Serverless proxy (keeps API key server-side)
├── public/
│   └── index.html    ← Full app
├── vercel.json       ← Routing config
└── README.md
```

## Environment variables (set in Vercel dashboard)

| Variable | Value |
|---|---|
| `ANTHROPIC_API_KEY` | Your Anthropic API key (sk-ant-...) |

## Notes
- API key never touches the browser — all calls go through `/api/chat`
- Page includes `noindex, nofollow` so search engines ignore it
