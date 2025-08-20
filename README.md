# Claude Code on Vercel Sandbox

## Overview
This repository demonstrates how to run Claude Code on Vercel Sandbox.

## Vercel Sandbox

Vercel Sandbox is an ephemeral compute primitive designed to safely run untrusted or user-generated code on Vercel. It supports dynamic, real-time workloads for AI agents, code generation, and developer experimentation.

**Key Features:**
- Execute untrusted or third-party code securely.
- Build dynamic, interactive experiences (e.g., AI-powered UI builders, language playgrounds).
- Test backend logic in isolation with access to logs, file edits, and live previews.
- Run a development server to test your application.

Vercel Sandbox is available in **Beta** on [all plans](https://vercel.com/docs/plans).

For more details, see the [Vercel Sandbox documentation](https://vercel.com/docs/vercel-sandbox).

## Dependencies
- Node.js (LTS)
- Vercel CLI

## Setup Instructions

1. **Install Vercel CLI**  
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel**  
   ```bash
   vercel login
   ```

3. **Link your project to your local repo**  
   ```bash
   vercel link
   ```

4. **Pull the latest environment variables**  
   ```bash
   vercel env pull
   ```
   This will pull `VERCEL_OIDC_TOKEN` which is needed for Vercel sandbox.

5. **Set up ANTHROPIC_API_KEY**  
   Add your Anthropic API key to your environment variables.  
   You can add it to your `.env.local` file:
   ```
   ANTHROPIC_API_KEY=your-key-here
   ```

## Running the Code

After completing the setup, run the following command to start the application:

```bash
node --env-file .env.local ./index.js
```
<img width="3002" height="492" alt="2025-08-20 at 09 23 42@2x" src="https://github.com/user-attachments/assets/3102cd26-f94d-4d50-840e-eab2d256d48d" />

## Documentation

For more details, see the [Vercel Sandbox documentation](https://vercel.com/docs/vercel-sandbox).

## Credits
- Based on https://x.com/RhysSullivan/status/1956826761951666387
