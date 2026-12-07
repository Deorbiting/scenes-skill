# Scenes skill

An Agent Skill that lets Claude Code, Codex, Cursor and other agents find, preview, copy and render finished motion graphics from [Scenes](https://scenes.design/?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill) through its MCP connector.

Ask for "an explainer video", "a product launch promo", "a map zoom to Lisbon" or "a HyperFrames video" and the agent searches the library, shows previews, copies the scene you pick, edits it to your brief and renders an MP4 on your machine.

## Install

**Claude Code plugin** (skill + connector in one step):

```
/plugin install scenes --marketplace Deorbiting/scenes-skill
```

Or `/plugin marketplace add Deorbiting/scenes-skill`, then `/plugin install scenes@scenes`. Then `/mcp`, pick `scenes`, sign in.

**Any agent**, with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Deorbiting/scenes-skill
```

Add `-g` to install for every project, or `-a claude-code` (or `codex`, `cursor`) to pick one agent.

By hand, for Claude Code:

```bash
git clone https://github.com/Deorbiting/scenes-skill /tmp/scenes-skill
cp -r /tmp/scenes-skill/skills/scenes ~/.claude/skills/scenes
```

For Codex use `~/.agents/skills/scenes`, for Cursor `~/.cursor/skills/scenes`. The folder must be named `scenes` to match the skill name.

## Connect Scenes

The skill uses the Scenes MCP connector. In Claude Code:

```bash
claude mcp add --transport http scenes https://scenes.design/mcp
```

Then `/mcp`, pick `scenes`, sign in. Setup for Claude.ai, ChatGPT, Cursor and Codex is in [SKILL.md](skills/scenes/SKILL.md) and the [Scenes docs](https://scenes.design/docs?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill).

No connector yet? The skill points you to the [free packs](https://scenes.design/packs?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill).

## License

The skill and plugin text (SKILL.md, README.md, .claude-plugin) is MIT. Scenes content you get through the connector or the site is under the [scenes.design licence](https://scenes.design/licence?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill). See [LICENSE](LICENSE).
