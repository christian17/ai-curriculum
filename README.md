# The AI Developer Curriculum

> Four short courses to take a working developer — Salesforce, web, or AWS background — from *curious about AI* to *shipping AI features in production*.

**🔗 Live site:** `https://yourusername.github.io/ai-curriculum/` *(replace with your URL after publishing)*

---

## About

A free, self-paced learning path for developers who already ship code and want to add AI to their toolkit — without wading through hours of hype videos or paying for bootcamps that go stale every six months.

Each lesson links to a free YouTube video from a known instructor, distills the key takeaways into a few practical bullet points, and ends with a short multiple-choice knowledge check. Progress is tracked locally in your browser.

Built for working developers. No prior AI experience required.

---

## Courses

| # | Course | Status | Lessons | Time |
|---|--------|:------:|:-------:|:----:|
| 01 | **AI Coding Assistants** — Claude Code, Cursor, Copilot, Amazon Q | ✅ Available | 5 | ~3h |
| 02 | **Salesforce + AI** — Einstein, Prompt Builder, Agentforce | 🔒 Coming soon | 5 | ~3h |
| 03 | **AI on AWS** — Bedrock, Knowledge Bases, Agents, AgentCore | 🔒 Coming soon | 5 | ~3h |
| 04 | **Web Apps + LLMs** — APIs, RAG, function calling, MCP | 🔒 Coming soon | 5 | ~3h |

**Total:** 20 lessons · ~12 hours · $0

---

## Quick start

### Open locally

Clone or download this repo, then double-click `index.html`. Everything runs in your browser — no build step, no install, no server.

```bash
git clone https://github.com/yourusername/ai-curriculum.git
cd ai-curriculum
open index.html   # macOS
# or just double-click the file
```

### Publish on GitHub Pages (free)

1. Fork or create your own repo with these files
2. Go to **Settings → Pages**
3. Under **Source**, pick the `main` branch and `/ (root)` folder
4. Save — your site will be live at `https://yourusername.github.io/your-repo-name/` within a minute

### Other free hosting options

Drag-and-drop the folder to any of these for an instant URL:

- **Netlify Drop** — [app.netlify.com/drop](https://app.netlify.com/drop)
- **Vercel** — [vercel.com](https://vercel.com)
- **Cloudflare Pages** — [pages.cloudflare.com](https://pages.cloudflare.com)

For an AWS-native deploy: upload to an S3 bucket with static website hosting enabled, then put CloudFront in front for HTTPS.

---

## Project structure

```
ai-curriculum/
├── index.html                            # Landing page (course portal)
├── ai-coding-assistants-course.html      # Course 01
├── salesforce-ai-course.html             # Course 02 (coming soon)
├── ai-on-aws-course.html                 # Course 03 (coming soon)
├── web-apps-llms-course.html             # Course 04 (coming soon)
└── README.md
```

Each course is a single self-contained HTML file with embedded CSS and JavaScript. No frameworks, no dependencies, no build step.

---

## How it works

**Architecture:** Static HTML, vanilla JS, Google Fonts. Each lesson stores a list of questions, options, and correct answers in a JavaScript array — the quiz logic checks your answer, shows feedback, and marks the lesson complete when you score 2/3 or better.

**Why no iframes for YouTube?** YouTube blocks iframe embeds from `file://` origins (i.e. when you open the HTML file directly from your filesystem). To keep the course working both locally and online, lessons use clickable thumbnail cards that open the video on YouTube in a new tab. Once hosted on a real `https://` domain, you can switch back to embedded players if you prefer.

**Progress tracking:** Lesson completion is held in memory during your session. Refreshing the page resets progress. *(A persistent version using `localStorage` could be added later.)*

---

## Adding a new course

1. Copy `ai-coding-assistants-course.html` as your starting point
2. Edit the `lessons` array near the bottom — each entry has a video ID, title, description, key takeaways, and quiz questions
3. Rename and save in the project root
4. In `index.html`, change the corresponding course card from `<div class="course-card coming-soon">` to `<a class="course-card available" href="./your-new-course.html">` and update the status pill

---

## Credits

Lesson videos are linked to (not hosted by) the original creators on YouTube. Course material, quiz questions, and design are original.

Built with [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif), [Newsreader](https://fonts.google.com/specimen/Newsreader), and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) — all open-source via Google Fonts.

---

## License

MIT — fork it, remix it, build your own curriculum.
