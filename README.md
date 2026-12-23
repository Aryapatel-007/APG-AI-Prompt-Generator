# APG: AI Prompt Generator

Turn a vague idea into a precise prompt in three steps: set your goal, refine it with AI, and generate the prompt.

**[Try it live](https://apg-ai-prompt-generator.vercel.app)**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel%20Functions-000000?logo=vercel&logoColor=white)
![Mistral AI](https://img.shields.io/badge/Mistral%207B-FA520F?logo=mistralai&logoColor=white)

The page is plain HTML and JavaScript with no build step. A Vercel serverless function calls the Mistral API, so the API key stays on the server and never reaches the browser.

## Project Structure

- `index.html`: home page
- `generator.html`: the three-step generator
- `api/generate.js`: serverless function that calls Mistral with the server-side key
- `api/health.js`: health check
- `package.json`: project metadata

## Requirements

- A Mistral API key
- A Vercel project (connected repo or Vercel CLI)

## Environment Variables

Set this in your Vercel project:

- `MISTRAL_API_KEY`: your Mistral API key

You can also create a local `.env` (not committed) and set `MISTRAL_API_KEY` when using `vercel dev`.

## Deployment (Vercel Dashboard)

1. Create a new Vercel project and import this repository.
2. In Project Settings → Environment Variables, add:
   - `MISTRAL_API_KEY` = `your-real-api-key`
   - Scope: Production, Preview (and Development if needed)
3. Deploy.

## Local Development (Vercel CLI)

```bash
npm i -g vercel
vercel login
vercel link
vercel env add MISTRAL_API_KEY development
vercel dev
```
