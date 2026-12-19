# Writing Modes

[intro: Melvin's words go here: what these are and why he made them]

Three skills, at three levels of seriousness:

- **academic-mode**: "just the general."
- **academic-paper**: "like scribe but downgraded, so scribe light."
- **scribe**: "the most rigorous one because it's for art and shippable stuff."

academic-paper and scribe both build on academic-mode, so install it too.

## Install

**In the Claude app**

1. Download [`academic-mode.zip`](academic-mode.zip), plus [`academic-paper.zip`](academic-paper.zip) and/or [`scribe.zip`](scribe.zip). Leave them zipped.
2. In Claude, go to **Settings > Capabilities** and turn on code execution and file creation.
3. Open **Plugins** in the sidebar, click **Add**, then **Upload plugin**, and pick a zip. Do it once per zip.

If your sidebar says **Customize** instead, go to **Customize > Skills**, click **+**, then **Create skill**, then **Upload a skill**.

**In Claude Code**

```
claude plugin marketplace add melvinordnez-a11y/claudeception_skills
claude plugin install writing-modes@claudeception-skills
```

Made by Melvin Ordoñez, with the help of Claude.
