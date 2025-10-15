# Be Bold – Post Your Thoughts!

Turn your ideas into standout LinkedIn posts.

This is a ready-to-deploy Next.js app (Next 13 + Tailwind) that generates LinkedIn-style posts.
Features included:
- Dropdown default prompts + custom prompt input
- AI-powered generation using OpenAI (server-side)
- Copy to clipboard, Post to LinkedIn (share URL), Character count
- Session history for generated posts
- Tailwind CSS styling, responsive UI
- Ready for deployment to Vercel

## Quick local setup
1. Copy `.env.local.example` to `.env.local` and set `OPENAI_API_KEY`.
2. Install deps: `npm install`
3. Run locally: `npm run dev` and open http://localhost:3000

## Deploy to Vercel
1. Push this project to GitHub.
2. Import repo into Vercel (https://vercel.com/new).
3. In Vercel Project Settings -> Environment Variables, add `OPENAI_API_KEY`.
4. Deploy. Vercel auto-detects Next.js.

