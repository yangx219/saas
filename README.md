# MediNotes Pro

MediNotes Pro turns free-text consultation notes into a visit summary, follow-up actions, and a patient-friendly email draft for review. It is a portfolio demo intended for fictional records.

**[Live demo](https://gjbvn6ytzdjtlqnp7iaggqllbm0ghqom.lambda-url.eu-west-3.on.aws/)**

## What it does

- Signs users in with Clerk and verifies their session token on the FastAPI backend.
- Streams structured drafts from the OpenAI API to the browser using Server-Sent Events (SSE).
- Shows a clear message when AI credits run out, preserves the notes in the form, and stops automatic retries.

## Architecture

Next.js (Pages Router) and Tailwind CSS provide the UI. A multi-stage Docker build exports the frontend as static assets and packages it with FastAPI, which serves both the pages and the API. Amazon ECR stores the image, and AWS Lambda runs it with the Lambda Web Adapter and a response-streaming Function URL.

## Run locally

With Docker running, set `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` in your shell and create a local `.env` file with `CLERK_JWKS_URL` and `OPENAI_API_KEY`. Keep credentials out of Git.

```bash
docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="$NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY" \
  -t consultation-app .
docker run --rm -p 8000:8000 --env-file .env consultation-app
```

Open [localhost:8000](http://localhost:8000), sign in, and submit a fictional consultation. Use `/health` to check service availability. Live draft generation requires available OpenAI API credits.

## Acknowledgment

Built from Ed Donner’s [AI Engineer in Production course](https://github.com/ed-donner/production) and extended with quota-specific error handling.
