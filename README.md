<div align="center">

# 🌌 Star Notes

**An offline-first, AI-assisted notebook for lectures, voice notes, and flash study material.**

[![Status](https://img.shields.io/badge/status-pre--alpha-orange?style=flat-square)](#-project-status)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](#-tech-stack)
[![Offline First](https://img.shields.io/badge/offline-first-1f6feb?style=flat-square)](#-offline-first-by-design)
[![AI](https://img.shields.io/badge/AI-optional-8A2BE2?style=flat-square)](#-ai-note-enhancement)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](LICENSE)

[Features](#-what-star-notes-does) · [Screenshots](#-screenshots) · [How It Works](#-how-it-works) · [Tech Stack](#-tech-stack) · [Roadmap](#-roadmap)

</div>

---

Most note-taking apps today are one of three things:

- 💸 subscription traps,
- ☁️ cloud-dependency simulators,
- or glorified text boxes that call rounded corners “innovation.”

**Star Notes is being built differently** — a study-focused notebook that feels intelligent, customizable, and genuinely useful for students. Your notes, recordings, and processing stay on your device by default; the cloud is an option, never a requirement.

---

## 📸 Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <img src="img/Star%20Notes.jpeg" width="220" alt="Star Notes note editor" />
      <br />
      <sub><b>Notes</b> — capture, format, and organize your thoughts</sub>
    </td>
    <td align="center" width="33%">
      <img src="img/StarKnows.jpeg" width="220" alt="StarKnows AI study assistant" />
      <br />
      <sub><b>StarKnows</b> — turn raw notes into study-ready material</sub>
    </td>
    <td align="center" width="33%">
      <img src="img/StarRecords.jpeg" width="220" alt="StarRecords lecture recording and transcription" />
      <br />
      <sub><b>StarRecords</b> — record lectures and keep them linked to notes</sub>
    </td>
  </tr>
</table>

> [!NOTE]
> These screenshots reflect active development. The UI is evolving and may look different in the next build.

---

## ✨ What Star Notes Does

| | Feature | What it means for you |
| :-- | :-- | :-- |
| 🎙️ | **Offline speech-to-text** | Transcribe lectures and voice notes locally with `whisper.cpp` — no connection required. |
| 🧠 | **AI note enhancement** | Optional summaries, structured notes, key concepts, and titles when you want a helping hand. |
| 📚 | **Flash notes** | Compress long lectures into quick-review cards for revision sessions. |
| 🎨 | **Deep customization** | Themes, layouts, and CSS snippets for people who like their workspace to feel like theirs. |
| 🔒 | **Privacy-first** | Local storage is the default. Cloud AI is opt-in, not baked in. |
| ⚡ | **Fast and local** | Built for snappy editing and low-friction capture, even on modest hardware. |

---

## 🎙️ Offline Speech-to-Text

Star Notes uses [`whisper.cpp`](https://github.com/ggerganov/whisper.cpp) for on-device transcription, with support planned for:

- 🇬🇧 English
- 🇮🇳 Hindi
- 🔀 Mixed-language conversations

### How It Works

```text
Audio
  ↓
Offline Transcription (whisper.cpp)
  ↓
Optional AI Cleanup
  ↓
Structured Notes
  ↓
Flash Notes & Study Material
```

Recordings are chunked for near-live transcription, so you can keep writing while the lecture is still happening.

---

## 🧠 AI Note Enhancement

AI is an **optional assistant**, not the product. When enabled, it can help with:

- concise summaries
- structured lecture notes
- flash notes and study guides
- key-concept extraction
- automatic title generation

Powered by the **Gemini API** — bring your notes, get structure back, keep everything local unless you choose otherwise.

---

## 🎨 Customization Without the Chaos

Star Notes experiments with CSS snippets, theme injection, customizable layouts, and experimental UI tweaks.

Because a theme system without guardrails eventually turns the app into unreadable cyberpunk soup. Safety valves include:

- **Reset Theme** — one tap back to sanity
- **Disable Snippets** — instantly bypass custom CSS
- **Experimental Mode warnings** — know what you're getting into

---

## 🌍 Offline-First by Design

Core functionality is intended to work fully offline:

- note editing
- recording
- transcription
- local storage

No account wall. No “sync required” popup. Cloud AI remains optional.

---

## ⚙️ Tech Stack

| Layer | Technology |
| :-- | :-- |
| App | Android (Java / Kotlin) |
| STT Engine | `whisper.cpp` |
| AI Processing | Gemini API (optional) |
| UI Engine | WebView + HTML/CSS |
| Storage | Local-first |
| Native Layer | JNI + NDK |

### Architecture

```text
Android App
   ↓
Audio Recorder
   ↓
whisper.cpp
   ↓
Transcript Engine
   ↓
Optional AI Structuring
   ↓
Structured Notes
   ↓
Customizable UI Engine
```

---

## 🚀 Roadmap

**Now**

- Note capture and local organization
- Recording and transcript workflow
- AI-assisted note structuring

**Next**

- Deeper `whisper.cpp` integration
- Flash-note generation from lectures
- Timestamped, audio-linked transcripts
- A safer, more capable theme and snippet system

**Later**

- Semantic search
- Speaker detection
- Theme and snippet sharing
- Community study-assistant workflows
- Low-internet / fully offline study packs

---

## 🧩 Who It's For

- 🎓 Students recording dense lectures
- 📝 Anyone who writes notes faster than they can organize them
- 🧠 Learners who revise with flashcards
- 🔒 People who want AI without handing over their entire notebook
- 🌐 Users in low-connectivity environments

---

## 🎨 Philosophy

> Notes should help people think better, not just store text.

Which sounds obvious until you look at half the productivity apps roaming the earth like confused spreadsheets.

---

## 🚧 Project Status

**Pre-Alpha / Experimental** — core systems are under active development.

Things may change rapidly, break unexpectedly, or be redesigned entirely at 2 AM after one “better idea.” Such is the sacred ritual of software development. 🔥

If the UI explodes after importing CSS, the AI summarizes entropy as “vibes,” or transcription completely misunderstands your professor — that is currently part of the research experience. 🫠

---

## 🤝 Contributing

Star Notes is an early-stage project, and thoughtful feedback is welcome:

1. Open an issue to report a bug or propose a feature.
2. Keep discussions focused on offline-first, student-friendly note-taking.
3. If you contribute code, match the existing structure and keep changes scoped.

---

## 📄 License

Released under the [GNU General Public License v3.0](LICENSE).

<div align="center">

**Built for students who’d rather understand the lecture than fight their notes app.**

⭐ Star the repo if Star Notes looks useful to you.

</div>
