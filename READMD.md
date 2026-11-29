# LabourMitra

Voice-first web app that helps daily-wage workers in India find jobs by speaking, and lets contractors post jobs by voice.

## Run (one command)

    docker compose up

Then open http://localhost:3000 in Chrome and allow the microphone.

No secret keys or .env file needed. Voice recognition uses the browser's built-in Web Speech API (Chrome needs internet for it).

## Try it

- Pick a language (Hindi, Marathi, English).
- Tap the mic and say: "I'm a mason in Pune, I need work today".
- Say "call", "next job" or "repeat".
- Tap "Post job" and say: "I need 3 painters tomorrow in Kothrud, 700 rupees a day".