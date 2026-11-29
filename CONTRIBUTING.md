# Contributing

Thanks for helping to grow Student AI Skills! Adding a new skill takes about 10 minutes.

## How to add a skill

1. Fork this repo, or use **Add file** if you have access.
2. Create a new folder with a short, lowercase name (for example `assignment-planner`).
3. Inside it, add a `SKILL.md` file using the structure below.
4. Inside the same folder, create an `examples/` folder and add one real example as `<skill-name>-example.md`.
5. Add your skill to the table in `README.md`, with a link to its example.
6. Open a pull request and describe what the skill does in one line.

## Folder layout for a skill

```
your-skill/
├── examples/
│   └── your-skill-example.md
└── SKILL.md
```

## SKILL.md structure

Every skill should have:

- A header with `name` and `description` (the description says **when** to use it).
- **When to use**
- **Steps**
- **Output format**
- **Rules**

## Good skill checklist

- [ ] It solves one job, not ten.
- [ ] The steps are clear enough that anyone could follow them.
- [ ] It never asks Claude to invent facts.
- [ ] It has a real example in its own `examples/` folder.
- [ ] It contains no passwords, personal data, or copied notes.
