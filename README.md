# AI Web Development Comparison Research

A comprehensive research project comparing how 9 different AI models implement the same web development prompt: creating "Whispers of Time" - an interactive storytelling webpage.

## 🎯 Project Overview

This research evaluates AI models based on:
- **Responsiveness** - Mobile compatibility and layout adaptation
- **Audio Implementation** - Sound effects and ambient audio
- **Animations** - Visual effects and transitions
- **Code Quality** - Clean, maintainable code structure
- **Accessibility** - Support for reduced motion and screen readers
- **Browser Compatibility** - Cross-browser functionality

## 📊 AI Models Tested

1. **Claude** (Anthropic)
2. **ChatGPT** (OpenAI)
3. **Gemini** (Google)
4. **DeepSeek** (DeepSeek AI)
5. **Qwen** (Alibaba Cloud)
6. **Grok** (xAI)
7. **Kimi** (Moonshot AI)
8. **Perplexity** (Perplexity AI)
9. **GLM** (Zhipu AI)

## 🏆 Key Findings

### Audio Performance
- **Working Audio**: Gemini (best), GLM, Claude, Kimi
- **Broken Audio**: DeepSeek (404), Perplexity (truncated base64), Grok (empty base64), Qwen (silent), ChatGPT (CDN risk)

### Responsiveness
- **Excellent**: Grok, GLM, Kimi
- **Failed**: Claude, ChatGPT, Gemini (typewriter `white-space: nowrap` breaking mobile layouts)
- **Issues**: Perplexity (text contrast problems)

### Code Quality
- **Cleanest**: Grok (290 lines, zero dependencies)
- **Most Feature-Rich**: Kimi (650+ lines, 5+ libraries)
- **Most Comprehensive**: Perplexity (830 lines with accessibility)

### Winner
**GLM** - The only implementation with fully working responsiveness AND functional audio

### Runner-up
**Kimi** - Excellent responsive design, working audio, rich animations with proper accessibility features

## 📁 Project Structure

```
├── index.html              # Main research comparison page
├── ANALYSIS.md            # Detailed 50+ page technical analysis
├── AI/
│   ├── claude.html        # Claude implementation
│   ├── gpt.html          # ChatGPT implementation
│   ├── gemini.html       # Gemini implementation
│   ├── deepseek.html     # DeepSeek implementation
│   ├── qwen.html         # Qwen implementation
│   ├── grok.html         # Grok implementation
│   ├── kimi.html         # Kimi implementation
│   ├── perplexity.html   # Perplexity implementation
│   └── glm.html          # GLM implementation
└── README.md             # This file
```

## 🚀 Getting Started

1. Clone the repository:
```bash
git clone https://github.com/mahdiebene/r-X2.git
```

2. Open `index.html` in your browser to view the research comparison page

3. Navigate to individual AI implementations in the `AI/` folder

4. Read `ANALYSIS.md` for detailed technical findings

## 🔍 Research Methodology

Each AI model received the **identical prompt** to create:
- An interactive storytelling webpage about "Whispers of Time"
- Chapters representing different times of day (Dawn, Morning, Midday, Twilight, Midnight)
- Smooth animations and transitions
- Ambient audio
- Responsive design for all devices
- Color palette transitioning from warm to cool tones

The implementations were evaluated through:
1. Code inspection
2. Mobile device testing
3. Audio functionality verification
4. Browser compatibility checks
5. Accessibility testing

## 📈 Critical Insights

1. **Media Queries ≠ Responsive**: Having `@media` queries doesn't guarantee mobile functionality
2. **Typewriter Trap**: `white-space: nowrap` in typewriter effects breaks mobile layouts
3. **Base64 Audio Pitfalls**: Embedded audio can be truncated or empty despite looking correct in code
4. **CDN Dependencies**: External libraries introduce failure points (ChatGPT's Tone.js)
5. **Testing is Essential**: Code inspection alone misses real-world failures

## 🛠️ Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Animations)
- JavaScript (Vanilla JS, Canvas API, Web Audio API)
- External Libraries: Tone.js, anime.js, typed.js, p5.js (varies by AI)

## 📝 License

This is a research project for educational purposes.

## 🤝 Contributing

This is a completed research study. The implementations are preserved as-is to maintain research integrity.

## 📧 Contact

For questions about this research, please open an issue in the repository.

---

**Research Date**: October 2025  
**Researcher**: Comparative AI Analysis Study
