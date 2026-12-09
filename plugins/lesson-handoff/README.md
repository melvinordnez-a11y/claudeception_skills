# Lesson Handoff

Sometimes Claude makes assumptions or carries through with instructions it believes are implicit that lead to wildly different results than what was expected. This plugin makes it so when something like that happens, you can have it analyze its own decision making process and correct it. The plugin works best if you are specific with what went wrong and where, and what you would have wanted it to respond to the prompt with.

## How it works

1. **Claude does something weird.** Tell it what went wrong and what you wanted instead.
2. **It figures out why** and writes a note for the next Claude. You just get the short version.
3. **Paste that note into a new chat.** Claude adds the fix to the skill that needed it, and you look it over before it saves.

## Real example

I asked Claude to turn my notes into an email, and it added its own flourishes. I told it:

> that's not how I talk at all

Now my email skill has this rule in it:

> No jokes or flourishes of yours.

That's the kind of fix this makes: one annoying moment, one small rule, and I shouldn't have to say it again.

## Install

**In the Claude app**

1. Download [`lesson-handoff.zip`](lesson-handoff.zip) and leave it zipped.
2. In Claude, go to **Settings > Capabilities** and turn on code execution and file creation.
3. Open **Plugins** in the sidebar, click **Add**, then **Upload plugin**, and pick the zip.

If your sidebar says **Customize** instead, go to **Customize > Skills**, click **+**, then **Create skill**, then **Upload a skill**.

**In Claude Code**

```
claude plugin marketplace add melvinordnez-a11y/claudeception_skills
claude plugin install lesson-handoff@claudeception-skills
```

Made by Melvin Ordoñez, with the help of Claude.
