# 👋 Hi, I'm Sudhanshu Chaudhary

**AI Engineer · Backend & Systems Architect.** I build multi-agent and RAG systems at work, and my own tools and apps outside it.

🌐 [Portfolio](https://sudh29-portfolio.pages.dev) · 📝 [Blog](https://liber-blogs.pages.dev/) · 🔗 [LinkedIn](https://linkedin.com/in/sudh29) · 📧 [Email](mailto:sudhanshuiet15@gmail.com)

---

## 🚀 Featured Projects

### 🏭 [Liber Content Factory](https://github.com/sudh29/liber_content_factory_system) · 🚧 In progress

A reusable multi-agent content pipeline on **Google ADK** and **Gemini 2.5 Flash**, with a generate → critique loop, guardrails, and human-in-the-loop review in a React dashboard. Built as a Google × Kaggle AI Agents capstone. [▶ Video walkthrough](https://www.youtube.com/watch?v=iAzrd1AmMMg)

```mermaid
flowchart LR
    P[Planner] --> D[Duplicate Detector] --> R[Ranker] --> S[Researcher] --> G[Generator]
    G --> V{Validator}
    V -- "revise (max 3)" --> G
    V -- pass --> O["Format → Media → Publish"]
```

### 🎵 [Liber Music Player](https://community.obsidian.md/plugins/liber-music-player)

An offline-first music player for **Obsidian** with synced lyrics and playlists, on desktop, Android, and iPad. [View code](https://github.com/sudh29/liber_music)

- Incremental rescan of 2,000 tracks: **~18.5 s → under 40 ms**
- **691 tests**, 98% line coverage
- Forked from [TracingOrigins/obsidian-music-player-plugin](https://github.com/TracingOrigins/obsidian-music-player-plugin) and substantially rebuilt

<a href="https://github.com/sudh29/liber_music"><img src="https://raw.githubusercontent.com/sudh29/liber_music/main/images/desktop.png" alt="Liber Music Player on desktop" width="800"></a>

### 🌐 Live Apps

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://liber-ratings.pages.dev/"><img src="https://liber-ratings.pages.dev/og-ratings.png" alt="Liber Ratings preview"></a><br>
      <b><a href="https://liber-ratings.pages.dev/">Liber Ratings</a></b><br>
      Explore movies, TV series, novels, and video games by year in an animated, ball-based UI.
    </td>
    <td width="50%" valign="top">
      <a href="https://liber-type.pages.dev/"><img src="https://liber-type.pages.dev/og-typing.png" alt="Liber Type preview"></a><br>
      <b><a href="https://liber-type.pages.dev/">Liber Type</a></b><br>
      A minimalist typing test with WPM, finger lessons, and real-time accuracy analytics.
    </td>
  </tr>
</table>

---

## ✍️ Writing

[**Liber Blogs**](https://liber-blogs.pages.dev/) includes a 29-part series on Claude and agentic engineering: a study guide built largely on Anthropic's official courses.

---

## 🛠️ Stack

- **AI:** Google ADK · Gemini · OpenAI · Ollama · RAG · Multi-agent systems
- **Backend:** Python · FastAPI · Django · PostgreSQL · MongoDB · Redis
- **Frontend:** React · TypeScript · Vite
- **Infra:** AWS · Terraform · Docker · Kubernetes
- **Exploring:** Rust · Mojo

---

## 📈 Contribution Activity

[![Sudhanshu's contribution graph](https://github-readme-activity-graph.vercel.app/graph?username=sudh29&theme=github-compact&area=true&hide_border=true)](https://github.com/sudh29)

---

## 💼 Background

- **Jorie AI:** Assistant Manager, Technology | Staff Engineer – AI/Full Stack (2026 – present); Technical Lead (2024 – 2026)
- **HCLSoftware:** Senior Software Engineer, 4G/5G SON (2021 – 2024)
- **Earlier:** Full-Stack Engineer at BSNL; Project Engineer at Wipro
- **Education:** M.Tech, IIT Delhi (GATE 2019 AIR 95) · B.Tech (Hons.), IET Lucknow

---

_“I enjoy building things that make humans more efficient — whether it's through automation, AI, or a better UI.”_
