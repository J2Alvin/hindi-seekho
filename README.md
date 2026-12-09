# Hindi Seekho 2.0 (Lite) · बोलो, खेलो, सीखो

Learn spoken Hindi by talking your way through a story. Hindi Seekho is a single-file web app: open the page and start talking.

**Live site:** https://j2alvin.github.io/hindi-seekho/

## The story: *Bulbul ka Raaz*

You've just moved to Delhi for a job at Jugaad Labs. A green Indian parrot called **Mittu** decides to adopt you and follows you everywhere. Across 8 chapters you talk with auto drivers, landladies, colleagues, shopkeepers, wedding aunties and more, and you slowly uncover a mystery: who is **Bulbul**, and why do notes keep appearing under your door?

| # | Chapter |
|---|---|
| 1 | नया शहर · New City |
| 2 | पहला दिन · First Day |
| 3 | दोस्त और बाज़ार · Friends & Markets |
| 4 | दिल की बात · Matters of the Heart |
| 5 | मुसीबत · Trouble |
| 6 | शादी में स्वागत · The Big Fat Wedding |
| 7 | दफ़्तर की राजनीति · Office Politics |
| 8 | बुलबुल का राज़ · Bulbul's Secret |

The chapters get harder as you go, from beginner (A1) to advanced (C2). Each scene gives you a character to talk to, a mission and a set of objectives to complete.

## Features

- **Story mode:** chapters of conversation scenes with missions, objectives and an AI character who stays in role.
- **Talk mode:** stand-alone conversation challenges such as debates, a pressure interview, bargaining, a landlord standoff and a nosy relative.
- **Mittu's check:** a two-minute placement test that picks your starting chapter. You can also start from the beginning or jump to any chapter.
- **Speak or type:** use your microphone, and hear replies read aloud with adjustable speech speed.
- **Script toggles:** switch between Devanagari (अ), romanization (abc) and English translations (EN).
- **Gendered forms:** characters address you as he/him or she/her, and the Hindi grammar matches.
- **High fives:** Mittu high-fives you with a wing (with a squawk and confetti) when you complete a scene.
- **Trophies** for streaks, combos, chat milestones and solving the mystery.
- **Free roam** setting to unlock every chapter and scene.
- **Light and dark** themes.

## AI setup

Conversations are powered by an AI model:

- **On claude.ai** the app uses Claude with no key needed.
- **Anywhere else** (such as the GitHub Pages site), open **Settings → AI model** and enter your own API key. The key is stored only in your browser.

| Provider | Speed | Hindi quality | Cost |
|---|---|---|---|
| Google Gemini | Fast (Gemini 3.5 Flash-Lite, with automatic fallback) | Very good | Free tier, or pay per use |
| Groq | Very fast | Fair (open models make more grammar slips) | Free tier, or pay per use |
| Anthropic Claude | Fast | Very good | Pay per use |
| OpenAI | Fast | Good | Pay per use |
| OpenRouter | Depends on the model | Depends on the model | Some models are free |

**Gemini fallback chain.** With Gemini, replies come from **Gemini 3.5 Flash-Lite**. If it's busy (rate limit or overload), too slow (no answer within 12 seconds) or not offered for your key, **Gemini 3.1 Flash-Lite** answers instead, and then **Gemma 4 31B**. A busy model is skipped for a minute so later replies don't wait on it, and a short notice tells you when a fallback answered. The key check shows which models in the chain your key can use.

**Character voices (Gemini TTS).** With a Gemini key, every character speaks in their own voice through **Gemini 3.8 Flash-Lite TTS** (`gemini-3.8-flash-lite-tts`): Raju, Sharma Aunty, Kabir, Dadi and the rest each have a prebuilt Gemini voice and a delivery style, set in `CHARACTER_VOICES` in `index.html`. The **Slower** buttons ask Gemini to speak very slowly and clearly. Each line is generated once and replayed from memory, and every new line uses your key's quota. If Gemini voice fails or hits its quota, the device's Hindi voice reads the line instead. Switch it off in Settings → Voice and text.

For faster replies, leave **Smarter partner** (Settings → Voice and text) switched off.

**Key check.** "Test only" and "Save and connect" check a key in two steps, each with a time limit: (1) the provider accepts the key, (2) a model sends a test reply. If a step fails, you see an error code, the reason and what to do:

| Code | Meaning |
|---|---|
| E01 | No key entered |
| E02 | Key belongs to a different provider (for example an OpenRouter key under Gemini) |
| E03 | Couldn't connect to the provider |
| E04 | Timed out (15 s for step 1, 30 s for step 2) |
| E05 | Key rejected |
| E06 | Rate limit or quota reached |
| E07 | No credit or billing on the account |
| E08 | Model not available for this key |
| E09 | Provider-side error |
| E10 | Reply not in the format the app needs |
| E11 | Other provider error |

## Your data

Progress is saved in your browser's local storage. Use **Settings → Progress → Back up / Restore** to move it to another device.

> **Upgrading from 1.x:** version 2.0 saves progress and API keys under new names, so earlier progress and keys don't carry over. Enter your API key again in Settings.

## Credits

- **Mittu's calls** (`sounds/mittu-*.mp3`) are short clips cut from [Halsbandsittich.ogg](https://commons.wikimedia.org/wiki/File:Halsbandsittich.ogg), a recording of rose-ringed parakeets in Cologne, released into the public domain under **CC0** on Wikimedia Commons. Mittu plays these instead of text-to-speech when he pops up or talks.
- Icons are simple line icons inline in `index.html`, drawn for this app in the style of [Lucide](https://lucide.dev) (ISC licence); the flame follows Lucide's.

## Running locally

There is no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

Microphone input needs a secure context: either `localhost` or HTTPS.
