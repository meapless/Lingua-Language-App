# Lingua

Lingua is a mobile app for learning Spanish, French or German by talking with an AI teacher.

You choose a language and open a lesson. The teacher joins a live voice call, introduces a few words, asks you to say them back, and corrects you as you go. What you both say appears on the screen as captions.

I built it in June 2026 as a learning project, to practise mobile development and live voice. It follows a set of step-by-step build prompts, which are in `prompts/`.

## What works

- Sign up and sign in by email, or with Google, Facebook or Apple
- 23 lessons across the three languages, grouped into units
- Live voice lessons with the AI teacher, with captions
- Hold-to-speak, or an open microphone

## What is not finished

- The Chat tab is an empty page.
- The points, the daily streak and the scores on the teacher screen are sample values. The app does not measure your speaking yet.

## How a lesson works

```mermaid
flowchart LR
  A["Phone app"] --> B["App server routes"]
  B --> C["Voice call (Stream)"]
  B --> D["Python agent"]
  D --> E["Gemini"]
  D --> C
  A --> C
```

The app asks its own server routes to create the call, so the secret keys never reach the phone. The server also sends the lesson's words and goals to a Python agent. The agent joins the call as the teacher and uses Gemini to listen and speak. When you leave the screen, the call and the agent both stop.

## Built with

- React Native, Expo, Expo Router and TypeScript
- NativeWind for styling, and Zustand for saved choices
- Clerk for accounts
- Stream for voice calls, with Vision Agents and Gemini for the teacher
- PostHog for usage events

## Run it

You need Node.js, pnpm, Android Studio, Python 3.12 or newer and [uv](https://docs.astral.sh/uv/). You also need accounts with Clerk, Stream and Google AI Studio. PostHog is for usage events.

1. Install the packages.

   ```bash
   pnpm install
   ```

2. Create a `.env` file in the main folder with these names and your own values:

   ```env
   EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=
   CLERK_SECRET_KEY=
   STREAM_API_KEY=
   STREAM_API_SECRET=
   AGENT_SERVER_URL=http://localhost:8000
   EXPO_PUBLIC_POSTHOG_API_KEY=
   EXPO_PUBLIC_POSTHOG_HOST=
   ```

3. Copy `vision-agent/.env.example` to `vision-agent/.env` and fill it in. Then start the teacher:

   ```bash
   cd vision-agent
   uv run agent.py serve
   ```

4. In a second terminal, build and open the app:

   ```bash
   pnpm android
   ```

Expo Go won't work, because the voice calls need native code.

## Where things are

| Folder | What it holds |
|---|---|
| `src/app/` | Screens and server routes |
| `src/data/` | Languages, units and lessons |
| `src/hooks/` | The voice call for a lesson |
| `vision-agent/` | The Python teacher |
| `prompts/` | The build prompts I followed |
