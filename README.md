# noa-portfolio

Personal portfolio site — single static HTML file, no build step.

```bash
python3 -m http.server 8000   # or just open index.html directly
```

## Structure

- **Floor 1 (hero):** name, bio, and an "Ask about Noa" CV-grounded chat —
  styled as an inline interview transcript rather than a chat-bubble widget
  (see the comment at the top of `index.html` for why).
- **Floor 2 (work):** four project cards, each a placeholder for a
  standalone case study/tool page.

## Backend not wired up yet

The chat widget posts to `/api/chat`, which doesn't exist yet — on purpose.
A static file can't hold an API key safely, so the real Anthropic call has
to live server-side. Full spec for that endpoint, including the system
prompt to use, is in the comment block above `CV_SYSTEM_PROMPT` in
`index.html`. Short version:

- `POST /api/chat` — body `{ message, history }`
- calls `https://api.anthropic.com/v1/messages` server-side with
  `ANTHROPIC_API_KEY` from an environment variable (never sent to the
  browser), model `claude-sonnet-4-6`
- returns `{ reply: string }`

`CV_SYSTEM_PROMPT` in `index.html` is Noa's real CV plus a full voice/persona
spec (backstory, tone rules, a banned-words list to keep answers from
sounding AI-generated).
