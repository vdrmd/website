# Skills

Agent skills for working with VDR.md. These may move to their own repository later.

## vdrmd-author

An interactive skill that works with a seller to write the VDR.md files for a data room. It reads the documents in the room, plays back what it found for the seller to confirm, asks questions to fill gaps, takes background information that will not go in the room, then writes the root `VDR.md` and the nested `VDR.md` files to the specification.

```
vdrmd-author/
├── SKILL.md                   workflow and ground rules
└── references/
    ├── checklist.md           spec rules in authoring order, with requirement numbers
    ├── templates.md           root and nested file skeletons
    └── questions.md           what to ask, by area, and what background to ask for
```

### Using it

**Claude Code.** Copy or symlink the folder into a skills directory, then ask for VDR.md files or name the skill:

```sh
ln -s "$PWD/skills/vdrmd-author" ~/.claude/skills/vdrmd-author        # all projects
ln -s "$PWD/skills/vdrmd-author" .claude/skills/vdrmd-author          # this project only
```

**Other agents that read `SKILL.md` folders** (Codex and others following the Agent Skills layout): put the folder in that agent's skills directory.

**Any other agent or chat.** Give it `SKILL.md` as instructions and the three reference files as context, then point it at the data room.

The skill targets spec version `https://vdrmd.org/v/2026-09-draft`. When the spec changes, update `references/checklist.md` and the `Spec` lines in `references/templates.md`.
