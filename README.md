# agent-skills

A Claude Code plugin marketplace by tell-k.

```
/plugin marketplace add tell-k/agent-skills
/plugin install digesta@tell-k
/plugin install sciolist@tell-k
```

- The marketplace name is `tell-k` (`agent-skills` is reserved in Claude Code and cannot be used)
- The skills are standard Agent Skills, so they also work with other agents (Codex, Cursor, …) via the [skills CLI](https://github.com/vercel-labs/skills):

```
npx skills add tell-k/digesta
npx skills add tell-k/sciolist
```

## Plugins

- **[digesta](https://github.com/tell-k/digesta)**
  - Turns a meeting or study-session recording and its transcript into minutes, a graphic recording, and a digest video (built for Japanese meetings)
- **[sciolist](https://github.com/tell-k/sciolist)**
  - Turns source material (PDFs, slides, documents, images, web pages) into a series of narrated explainer videos and a page for watching, searching and taking notes (built for Japanese)
  - Requires digesta, which builds the videos
