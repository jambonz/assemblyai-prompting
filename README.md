# assemblyai-test

A jambonz test app for AssemblyAI's `autogeneratePrompt` feature using the v3 streaming API with the `u3-rt-pro` speech model.

The app asks a series of questions (medications, addresses, spelled names, dates, emails, vehicle info, confirmation codes) and uses AssemblyAI's auto-generated prompts to bias the recognizer toward the expected answer type for each question.

## Prerequisites

- Node.js
- A running jambonz instance configured with AssemblyAI STT credentials

## Usage

```bash
npm install
node app.js
```

The app listens on port 3000 for incoming jambonz WebSocket connections. Configure a jambonz application to point to `ws://<host>:3000`.
