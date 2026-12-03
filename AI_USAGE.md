# AI Usage Documentation

This project uses Google's Gemini API to generate written content from user prompts and selected writing options.

## Prompt inputs
The interface collects writing context such as topic, audience, purpose, tone, desired length, keywords, and output format. These inputs are combined into a prompt for the model.

## Review generated content
AI output can be inaccurate or incomplete. Review and fact-check all claims, statistics, citations, and advice before publishing. Do not submit confidential or sensitive information.

## Privacy and API architecture
This is a client-side demonstration. Prompts are sent from the browser to Google's Gemini API. Do not assume generated content or prompts are private from the AI provider; review the provider's current terms and privacy documentation.

## API key safety
A key embedded in browser JavaScript can be inspected by visitors. The public repository uses a placeholder only. For production, move API requests to a backend or serverless function and store the key in server-side environment variables. Revoke any key that has been committed publicly.
