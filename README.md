# SantaShuffle

A database-free Secret Santa generator built with Next.js, TypeScript and Resend.

## Local development

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

Set `RESEND_API_KEY` and `RESEND_FROM_EMAIL` in `.env.local` to enable real email delivery.

## Resend setup

1. Create a Resend account and API key.
2. Verify a sending domain in Resend.
3. Set `RESEND_FROM_EMAIL` to an address on that domain.
4. Restart the development server after changing environment variables.

## Vercel deployment

1. Import the repository in Vercel.
2. Add `RESEND_API_KEY` and `RESEND_FROM_EMAIL` as environment variables.
3. Deploy. No database or external storage is required.

## Privacy and delivery behavior

Participant names and emails are stored only in browser `sessionStorage`. Generated assignments remain in application memory and are not stored in `localStorage` or URLs. Reset clears session data. Closing the browser or restarting a serverless instance may require starting a new event.

The API uses an in-memory sending lock and idempotency strategy for the active server process. Persistent exactly-once delivery is not guaranteed across serverless restarts.
# secretsanta
