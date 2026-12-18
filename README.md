# jane-street-marketplace

A Claude Code plugin marketplace with one plugin, `jane-street`. The plugin contains the
`socratic-tutor` skill from [janestreet/agent_skills](https://github.com/janestreet/agent_skills).

This is an unofficial repackaging. Jane Street does not make or endorse it. The skill is copied
without changes under the MIT license (see `plugins/jane-street/LICENSE.md`).

## Install

```
/plugin marketplace add reereeginger/reereeginger-agent-marketplace
/plugin install jane-street@jane-street-marketplace
```

Then ask Claude to "teach me <topic>".

## Layout

```
.claude-plugin/marketplace.json
plugins/jane-street/
  .claude-plugin/plugin.json
  LICENSE.md
  skills/socratic-tutor/SKILL.md
```
