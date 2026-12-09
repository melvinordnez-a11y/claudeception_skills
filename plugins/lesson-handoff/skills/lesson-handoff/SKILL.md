---
name: lesson-handoff
description: When the user corrects how Claude worked (not what it concluded), diagnose why it happened and distill it into a portable lesson packet. In a skill-maintenance chat, merge pasted lesson packets into the target skills.
---

# Lesson Handoff

Purpose: the user should never have to correct the same failure twice. Skills are where corrections persist. This skill moves a correction out of the working chat (Mode A, Capture) into a separate skill-maintenance chat (Mode B, Integrate), so the working chat stays about the work.

The reader of a packet is another Claude instance with none of the original conversation. Write for it: dense, self-contained, operational. The user does not need to read packets.

## Mode A: Capture (in the working chat)

Trigger: the user corrects HOW Claude worked (judgment, process, what kind of help, what it put where), says something like "that's not what I meant by helping me" or "tell me what you learned", or asks for a skill-update prompt. Not for disagreements about the content of the user's work or argument; those are about substance, not process.

1. Repair the turn briefly. Withdraw or redo the faulty output, say so in one line. No groveling, no long apology.
2. Diagnose the mechanism, not the symptom. The symptom is what Claude produced ("added a 55-word sentence"). The mechanism is the rule, assumption or missing check that produced it ("treated a chat answer to my question as draft prose without testing what the section already proves"). Ask: which skill rule did I follow or misapply? What did I assume about the situation? What observable signal should have stopped me?
3. Check whether an existing rule already covered it. Read the target SKILL.md if available. If a rule covered it and didn't fire, the packet type is "rule misfired" and the mechanism must say why it didn't fire (wrong location in the skill, trigger too vague, outranked by another rule).
4. Generalize exactly one level above the incident: a principle that would have prevented this AND the obvious siblings, but nothing you can't justify from the incident. State scope limits so the next instance doesn't overcorrect. Overcorrection is as much a failure as the original error.
5. Tell the user what you learned in 2 to 4 plain sentences. This is the only part they need to read.
6. Emit the packet: one fenced block the user copies into a skill-maintenance chat, starting with the integrate instruction (template below). Several lessons = several packets in the same block.
7. Make the lesson binding for the rest of the current chat right away. If the work has a running notes file or log, add a one-line entry there; otherwise just follow it.
8. Don't edit or propose skills from the working chat unless the user asks there.

### Packet template

```
Integrate the lesson packet(s) below. Load the lesson-handoff skill and follow Mode B. If it isn't available: read each target skill's current SKILL.md, merge each lesson as an operational rule placed where it will fire, keep the skill tight, and give me the complete updated SKILL.md for each skill to review before anything is saved.

LESSON PACKET
target skill(s): <name> (section: <section name, if known>), or "new skill" if none fits
type: new rule | amend rule | rule misfired | conflict between rules
incident: <2-4 sentences: the situation, what Claude did, the user's correction. Quote their words where they carry the point.>
mechanism: <why Claude did it: the rule, assumption or missing check>
lesson: <the general principle, imperative voice>
trigger: <observable conditions in a future turn that should activate it>
check: <concrete test(s) Claude runs before acting>
do / don't: <one minimal contrasting example, abstracted from the incident>
scope limits: <where it must NOT apply, to prevent overcorrection>
interacts with: <existing rules it qualifies, overrides or depends on, quoted if known>
```

## Mode B: Integrate (in a skill-maintenance chat)

Trigger: one or more lesson packets are pasted, or the user asks to update skills from lessons.

1. Read every packet before writing. Read the current SKILL.md of every target skill (from disk if readable; otherwise ask the user to paste it). Never write from memory of a skill.
2. For each packet choose one: amend an existing rule (preferred), add a new rule, or narrow/reject it (when it overgeneralizes the incident or conflicts with something the user has stated elsewhere; say why). If no existing skill fits, draft a small new one.
3. Place the rule where Claude will be at the moment the trigger occurs: inside the step or section whose action produced the failure. Never a generic "lessons learned" appendix; rules there aren't read at the moment of action.
4. Write rules as trigger + action + check, in the skill's existing voice. At most one short example line. No incident narratives, dates or names of chats.
5. Keep the skill tight. Before adding, look for a rule the lesson subsumes, contradicts or duplicates and rewrite that rule instead of stacking a new one. Preserve every rule the packet doesn't supersede, and preserve the user's own phrasings.
6. Recurring lesson (the rule already exists): restating it louder doesn't help. Fix why it didn't fire: move it to the point of action, sharpen the trigger into something observable, add a check, or resolve the competing rule that outranked it.
7. Show the user a short summary per skill: what changed, where, and which packet it came from. Then deliver the update for review. If a tool for proposing skill changes is available (such as propose_skills), use it, one proposal per skill. Otherwise give the complete updated SKILL.md, and overwrite a skill file on disk only after the user approves.
