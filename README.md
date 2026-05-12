# IMTAI — Your Smart Multilingual AI Advisor

A self-hosted, Lovable-independent version of the IMTAI app.  
AI is powered entirely by **OpenRouter** — no Lovable dependency needed.

## Setup

1. **Install dependencies**
   ```bash
   npm install
   # or
   bun install
   ```

2. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env and add your OPENROUTER_API_KEY
   ```

3. **Run dev server**
   ```bash
   npm run dev
   ```

4. **Build for production**
   ```bash
   npm run build
   ```

## Deployment

This version is prepared for **Vercel** with **Nitro**.

1. Connect the repository or upload the project to Vercel.
2. Keep the build command as `npm run build`.
3. Vercel will detect the Nitro output and serve the app with its server functions.
"# imtai-adviso" 
