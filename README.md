# Hindi Seekho 2.0 (Lite) · बोलो, खेलो, सीखो

Learn spoken Hindi by talking your way through a story. Hindi Seekho is a single-file web app: open the page and start talking.

**Live site:** https://j2alvin.github.io/hindi-seekho/

## The story: *Bulbul ka Raaz*

You've just moved to Delhi for a job at Jugaad Labs. A golden Indian street dog called **Royal** decides to adopt you and follows you everywhere. Across 8 chapters you talk with auto drivers, landladies, colleagues, shopkeepers, wedding aunties and more, and you slowly uncover a mystery: who is **Bulbul**, and why do notes keep appearing under your door?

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
- **Royal's check:** a two-minute placement test that picks your starting chapter. You can also start from the beginning or jump to any chapter.
- **Speak or type:** use your microphone, and hear replies read aloud with adjustable speech speed.
- **Script toggles:** switch between Devanagari (अ), romanization (abc) and English translations (EN).
- **Gendered forms:** characters address you as he/him or she/her, and the Hindi grammar matches.
- **High fives:** Royal high-fives you (with a bark and confetti) when you complete a scene.
- **Trophies** for streaks, combos, chat milestones and solving the mystery.
- **Free roam** setting to unlock every chapter and scene.
- **Light and dark** themes.

## AI setup

Conversations are powered by an AI model:

- **On claude.ai** the app uses Claude with no key needed.
- **Anywhere else** (such as the GitHub Pages site), open **Settings → AI model** and enter your own API key for Anthropic (Claude), OpenAI or Google Gemini. The key is stored only in your browser.

## Your data

Progress is saved in your browser's local storage. Use **Settings → Progress → Back up / Restore** to move it to another device.

> **Upgrading from 1.x:** version 2.0 saves progress and API keys under new names, so earlier progress and keys don't carry over. Enter your API key again in Settings.

## Running locally

There is no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

Microphone input needs a secure context: either `localhost` or HTTPS.
