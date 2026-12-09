# Marketing Skills for AI Agents

> **Status: 🚧 Work in Progress**  
> This repository is actively being built. Skills are being added and refined. Contributions and feedback are welcome.

---

A public collection of marketing skills for AI agents — compatible with **Claude**, **Gemini CLI**, and **ChatGPT**.

Each skill is a structured framework that guides an AI agent through a specific marketing process, producing consistent, actionable outputs.

---

## 📁 Structure

```
marketing-skills-toolkit/
├── README.md
├── CONTRIBUTING.md
├── brand_context/          (skill-context: brand and project reference)
├── platform_knowledge/     (skill-platform-knowledge: platform rules and limits)
└── skills/
    ├── social_copywriter/  (SKILL.md, references/, assets/, evals/)
    ├── positioning/        (planned)
    ├── segmentation/       (planned)
    └── targeting/          (planned)
```

---

## Compatibility

| Platform       | How to use                                                |
| -------------- | --------------------------------------------------------- |
| **Claude**     | Place skill folders in your project's `skills/` directory |
| **Gemini CLI** | Copy skill folders into `~/.gemini/skills/`               |
| **ChatGPT**    | Not available yet (a system prompt is planned)            |

---

## 📚 Available Skills

| Skill          | Description                                            | Status         |
| -------------- | ------------------------------------------------------ | -------------- |
| `social_copywriter` | Write platform-ready posts, threads, carousels and captions in your brand voice (needs `brand_context` and `platform_knowledge`) | ✅ Available |
| `positioning`  | Define a clear market position using proven frameworks | 🚧 Coming soon |
| `segmentation` | Identify and structure audience segments               | 🚧 Coming soon |
| `targeting`    | Evaluate and select the right segments to pursue       | 🚧 Coming soon |

---

## 🤝 Contributing

Want to add a skill or improve an existing one? Read the [CONTRIBUTING.md](./CONTRIBUTING.md) first — all contributions start with opening an issue.

---

## 📌 Roadmap

- [ ] STP Process (Segmentation, Targeting, Positioning)
- [ ] More skills are coming

---

_Built for marketers using AI agents._
