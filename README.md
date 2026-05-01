<div align="center">

<img src="https://img.shields.io/badge/Smart%20Note-AI%20Powered-8FAF8C?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMyAySDZhMiAyIDAgMCAwLTIgMnYxNmEyIDIgMCAwIDAgMiAyaDEyYTIgMiAwIDAgMCAyLTJWOXoiLz48cG9seWxpbmUgcG9pbnRzPSIxMywyIDEzLDkgMjAsOSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIxLjUiLz48L3N2Zz4=" alt="Smart Note">

# 📝 Smart Note

**AI-powered note-taking app with Thai & English support**

*Organize · Summarize · Translate · Collaborate*

[![Web App](https://img.shields.io/badge/Web-Live%20App-4CAF50?style=flat-square&logo=html5&logoColor=white)](index.html)
[![Android APK](https://img.shields.io/badge/Android-Download%20APK-3DDC84?style=flat-square&logo=android&logoColor=white)](SmartNote.apk)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Claude AI](https://img.shields.io/badge/Powered%20by-Claude%20AI-orange?style=flat-square)](https://anthropic.com)
[![GitHub stars](https://img.shields.io/github/stars/st3rs/smart-note-app?style=flat-square)](https://github.com/st3rs/smart-note-app/stargazers)

<br/>

![Smart Note Screenshot](https://via.placeholder.com/800x450/FBF8F3/8FAF8C?text=Smart+Note+%E2%80%94+AI+Note+Organizer)

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🤖 AI Assistant
- **Auto Summarize** — Condense long notes instantly
- **Smart Translation** — 8 languages including Thai, English, Japanese, Chinese, Spanish, French, German, Korean
- **Chat with Notes** — Ask questions about your content
- **Auto Tagging** — AI suggests relevant hashtags

</td>
<td width="50%">

### 📝 Note Editor
- **Markdown Support** — Bold, italic, headings, lists, checkboxes
- **Live Preview** — Toggle between edit and rendered view
- **Export PDF** — Print-ready formatted export
- **Word Count** — Live line, word, and character stats

</td>
</tr>
<tr>
<td width="50%">

### 🗂️ Organization
- **Categories** — Work, Personal, Learning, Food
- **Smart Search** — Filter notes instantly
- **Pin Notes** — Keep important notes at the top
- **Grid & List Views** — Choose your layout

</td>
<td width="50%">

### 🎨 Customization
- **11 Themes** — Parchment, Rose, Slate, Forest, Lavender, Midnight, Peach, Ocean, Mocha, Sakura, Lemon
- **Font Size** — Adjustable via Tweaks panel
- **Sidebar Width** — Flexible layout control
- **Bilingual UI** — Thai 🇹🇭 + English 🇬🇧

</td>
</tr>
</table>

---

## 🎨 Themes

<div align="center">

| 🍵 Parchment | 🌹 Rose | 🌊 Slate | 🌿 Forest | 💜 Lavender |
|:---:|:---:|:---:|:---:|:---:|
| Warm & cozy | Soft & romantic | Cool & focused | Fresh & natural | Calm & dreamy |

| 🌙 Midnight | 🍑 Peach | 🐚 Ocean | ☕ Mocha | 🌸 Sakura | 🍋 Lemon |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Dark & elegant | Warm & bright | Clear & open | Rich dark | Delicate | Fresh & energetic |

</div>

---

## 🚀 Quick Start

### Web App (Recommended)

Just open `index.html` in any modern browser — no installation needed.

```bash
git clone https://github.com/st3rs/smart-note-app.git
cd smart-note-app
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or serve it locally:

```bash
npx serve .
# → http://localhost:3000
```

### Android App

1. Download [`SmartNote.apk`](SmartNote.apk)
2. On your Android device, go to **Settings → Security → Unknown Sources** → Enable
3. Transfer the APK to your device and tap to install
4. Open **Smart Note** from your app drawer

> **Note:** Requires Android 5.0 (Lollipop) or higher

```bash
# Install via ADB (developer mode)
adb install SmartNote.apk
```

---

## 📱 Screens

```
Login ──────────────────► Onboarding ──────────────────► Home
  (Email / Google / Apple)   (Feature showcase)          │
                                                          │
                    ┌─────────────────────────────────────┘
                    ▼
               Note Editor
               ├── Toolbar (Format · Preview · AI · Save · Translate · PDF)
               ├── Markdown Editor / Preview
               ├── Translation Banner (inline result)
               ├── AI Panel (right sidebar)
               │   ├── ✨ Summarize
               │   ├── 🌐 Translate
               │   ├── 🎤 Voice-to-Text
               │   ├── 💬 Chat with Note
               │   └── 🏷️ Auto Tags
               └── Status Bar (word count · cloud sync)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18 + Babel (JSX) |
| **Styling** | Pure CSS with CSS Variables (11 themes) |
| **Fonts** | Playfair Display + Plus Jakarta Sans |
| **AI** | Claude API (`window.claude.complete`) |
| **Android** | Native WebView (API 21+) |
| **Build** | aapt + javac + dalvik-exchange + apksigner |
| **Distribution** | Single-file HTML + signed APK |

---

## 🤖 AI Integration

Smart Note integrates with **Claude AI** for all intelligent features. The app uses `window.claude.complete()` when available (inside Claude Design / Claude Code environments), with graceful fallback mock responses otherwise.

To connect your own Claude API key:

```javascript
// In index.html, the AI calls use:
window.claude?.complete(prompt)

// You can override this with your own API client:
window.claude = {
  complete: async (prompt) => {
    const response = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: {
        'x-api-key': 'YOUR_API_KEY',
        'anthropic-version': '2023-06-01',
        'content-type': 'application/json',
      },
      body: JSON.stringify({
        model: 'claude-sonnet-4-6',
        max_tokens: 1024,
        messages: [{ role: 'user', content: prompt }]
      })
    });
    const data = await response.json();
    return data.content[0].text;
  }
};
```

---

## 📁 Project Structure

```
smart-note-app/
├── index.html          # Complete web app (single file, 66KB)
├── SmartNote.apk       # Android APK (signed, 33KB)
├── project/
│   ├── Smart Note.html # Original design prototype
│   └── tweaks-panel.jsx
├── chats/              # Design conversation transcripts
│   ├── chat1.md
│   └── chat2.md
└── README.md
```

---

## 🌟 Feature Roadmap

- [ ] Real-time collaboration
- [ ] Cloud sync (Firebase / Supabase)
- [ ] iOS app (via Capacitor)
- [ ] Widget for quick note entry
- [ ] Reminder notifications
- [ ] Voice recording (Web Audio API)
- [ ] Image attachments
- [ ] Export to DOCX / Notion / Obsidian

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

```bash
git clone https://github.com/st3rs/smart-note-app.git
cd smart-note-app
# Edit index.html — no build step needed
# Open in browser to test
```

---

## 📄 License

MIT © 2026 [ST3R Git](https://github.com/st3rs)

---

<div align="center">

Made with ♥ using **Claude AI** · Designed in **Claude Design**

⭐ Star this repo if you find it useful!

</div>
