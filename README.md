<div align="center">

# 🎓 Student AI Skills

**Reusable instructions that make Claude do one study task the same way, every time.**

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Made for: Claude](https://img.shields.io/badge/Made%20for-Claude-blueviolet)
![Skills](https://img.shields.io/badge/Skills-2-blue)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

</div>

---

## 📖 About

Students repeat the same prompts again and again: summarize notes, prepare for exams, write posts. This repo turns those repeated jobs into **skills**: small text files with clear steps that Claude follows. Write the instructions once, then reuse them whenever you need. It saves time and gives consistent results.

## 🧰 Skills

| Skill | What it does | Example |
|-------|--------------|---------|
| 📝 **[notes-summary](./notes-summary)** | Turns class notes into a short summary, key terms and likely exam questions | [See example](./notes-summary/examples/notes-summary-example.md) |
| 💼 **[linkedin-post](./linkedin-post)** | Turns notes, a project, a blog or an achievement into a LinkedIn post with 3 hooks, hashtags, a call to action, and gap and AI-line checks | [See example](./linkedin-post/examples/linkedin-post-example.md) |

## 🚀 How to use

1. 📂 Open the skill folder you want (for example `linkedin-post`).
2. 📄 Open the `SKILL.md` file and copy all of its text.
3. 💬 Start a new chat in Claude and paste the text.
4. 📋 Paste your notes, project details or article below it.
5. ✅ Send, and Claude will follow the skill steps.

## ✨ Why these skills are different

- **No made-up facts:** missing details are marked as gaps, not guessed.
- **Natural writing:** the LinkedIn skill flags lines that sound like AI.
- **You stay in control:** it asks for your language and tone first.
- **Real examples:** every skill has an input and output example inside its own folder.

## 🗂️ Repo structure

```
student-ai-skills/
├── linkedin-post/
│   ├── examples/
│   │   └── linkedin-post-example.md
│   └── SKILL.md
├── notes-summary/
│   ├── examples/
│   │   └── notes-summary-example.md
│   └── SKILL.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

Each skill lives in its own folder with its `SKILL.md` and an `examples/` folder, so you can copy one skill and take its example with it.

## 🤝 Contributing

Have an idea for a new study skill? Read [CONTRIBUTING.md](./CONTRIBUTING.md), then open an issue or send a pull request.

## 📜 License

This project is licensed under the **MIT License**. You are free to use, copy and modify it.

## 🔗 Repo link

👉 https://github.com/AAmmar2005/student-ai-skills

---

<div align="center">

⭐ If this helped you, give the repo a star!

</div>
