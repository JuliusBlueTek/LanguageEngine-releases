# LanguageEngine

**A private language tutor that runs entirely on your own computer.**

Talk or type with a friendly panda tutor in the language you're learning. It answers, gently corrects
you, and speaks its replies out loud. Everything — the AI model, the voice, your conversations — stays
on your PC. No account, no subscription, no cloud.

![Chatting with the tutor in Spanish](screenshots/chat.png)

## What it does

- **Conversation practice.** Chat about anything — your day, your interests, a trip you're planning.
  The tutor follows your lead, matches your level and only stretches it a little.
- **Speak or type.** Hold the mic button and talk: the tutor hears your speech directly, not just a transcript.
- **Hear the answers.** Replies are read aloud by a local voice (several voices to choose from).
- **A tutor with moods.** The panda reacts to the conversation — praise, jokes, a gentle correction.
- **Remembers you.** The tutor keeps short notes about you between chats, so it can pick up where you left off.
- **Many languages.** Spanish, English, French, German, Italian, Portuguese, Russian, Arabic, Hindi,
  Korean, Indonesian, Japanese, Chinese and more — with spoken replies in all of them.
- **The app speaks your language.** The whole interface is translated into 16 languages.
- **Profiles.** Everyone on the PC gets their own profile: their own panda outfit, settings and memory.
- **Fully offline after setup.** Your conversations never leave your computer.

| First start | Options |
|---|---|
| ![One-time model download](screenshots/download.png) | ![Options panel](screenshots/options.png) |

## Download & install

1. Go to the [latest release](https://github.com/JuliusBlueTek/LanguageEngine-releases/releases/latest)
   and download `LanguageEngine_<version>_x64-setup.exe`.
2. Run it. It installs for your user only (no administrator rights needed).
   Windows may show a SmartScreen warning because the app is new and not yet code-signed:
   click **More info → Run anyway**.
3. On first start the app downloads its AI model files once (about **7.6 GB**). After that it works offline.

The app checks for updates when it starts, and you can also check in **Options → Updates**.
Updates install with one click.

## Requirements

- Windows 10 or 11, 64-bit
- A graphics card with Vulkan support and **about 8 GB of video memory** (NVIDIA, AMD or Intel).
  Integrated graphics work but are very slow.
- About **10 GB of free disk space** for the app and its models

## This is an alpha

Expect rough edges. If something breaks, the status dot in the top right turns red and an error
appears in the chat. Bug reports and ideas are welcome in
[Issues](https://github.com/JuliusBlueTek/LanguageEngine-releases/issues).

---

## Release notes

### v0.2.0

- **Profiles.** A profile screen at launch (while the models load in the background) with a portrait of
  each person's customized panda. Each profile keeps its own languages, voice, outfit, progress and memory.
  Rename or delete a profile, or clear the tutor's memory, from Options.
- **Japanese and Chinese voices.** Spoken replies now work natively in Japanese and Chinese too
  (a small Japanese dictionary, about 43 MB, is downloaded once with the other files).
- **Interface in 16 languages**, with a first-run window to pick your language and the one you are learning.
- **Expressive voice.** The voice follows the panda's mood (cheerful, tender, calm, excited…).
  New options: turn expressive voice off, and **Slow speech** for easier listening.
- **Memory between chats**, with a button to clear it.
- **More reliable moods:** the tutor's replies always carry a mood, and common synonyms are understood.
- **Simpler first-run download screen**; the microphone list now appears while models download.
- Options layout fixed for long languages such as German.
- **Input safeguards:** messages are limited to 2,000 characters, profile names are cleaned, and typed
  text can't fake the model's control markers.
- Credits now include the Japanese dictionary and text-analysis library.

### v0.1.0 — first alpha

- Conversation tutor powered by a local Gemma model running on our own Vulkan inference engine
  (about 50 tokens/s on a recent NVIDIA laptop GPU), with direct speech input.
- Local text-to-speech with 8 voices, faster than real time.
- Animated panda tutor with moods and a wardrobe.
- Memory between chats: the tutor keeps short notes about you.
- Every tutor reply carries a mood, so the panda always reacts.
- Simple first-run setup: one button downloads the model files (with resume and checksum verification).
- Options: languages, voice and microphone, voice precision (8-bit / 16-bit / 32-bit), updates, debug logging.
- Automatic update check with one-click install.
