---
name: scenes
description: Find, preview and copy finished motion graphics scenes from the Scenes library (scenes.design) through its MCP connector, then edit and render them as MP4 with HyperFrames. Use when the user wants a motion graphics video, an explainer, a promo or product launch video, an animated video, a title or logo animation, a map, chart or data animation, a HyperFrames or Remotion video, or says "make a video like X" or "an animation in the style of X".
license: MIT (skill text). Scenes content is under the scenes.design licence.
compatibility: Needs the Scenes MCP connector (https://scenes.design/mcp, OAuth sign-in). Rendering needs Node 22+ and HyperFrames (npx hyperframes).
metadata:
  homepage: https://scenes.design/?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill
  mcp: https://scenes.design/mcp
---

# Scenes

Scenes is a library of finished motion graphics scenes, each with the prompt and code that made it, that you can copy into a project, change and render free on your own machine.

## 1. Check the connector

Look for tools named `search_scenes`, `get_scene_preview` and `get_scene` (often prefixed, for example `mcp__scenes__search_scenes`).

- Present: go to step 3.
- Missing: tell the user Scenes is not connected, show the matching setup from step 2, and offer the free packs in step 4 meanwhile.

## 2. Connect Scenes

The user signs in with a Scenes account. There is no API key. A free account works.

**Claude Code**

```bash
claude mcp add --transport http scenes https://scenes.design/mcp
```

Then run `/mcp`, pick `scenes` and sign in through the browser. Restart the session if the tools do not appear.

**Claude.ai or the Claude app**: Customize, then Connectors. Search "Scenes" and click Connect. If the directory is not available, add a custom connector with the URL `https://scenes.design/mcp`.

**ChatGPT**: open Plugins, then +, then Add custom MCP server. Server URL `https://scenes.design/mcp`, Authentication OAuth. Tick "I understand and want to continue", then Create as a plugin, then Connect and Allow.

**Cursor**: add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in the project), then sign in from Settings, MCP:

```json
{ "mcpServers": { "scenes": { "url": "https://scenes.design/mcp" } } }
```

**Codex**

```bash
codex mcp add scenes --url https://scenes.design/mcp
codex mcp login scenes
```

Full guide: https://scenes.design/docs?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill

## 3. Use it

1. **Search.** `search_scenes` with what the user described ("map zoom to a country", "SaaS dashboard launch", "bar chart race"). `list_categories` helps when the ask is vague. For "a video like X", search by the look and motion of X, not its name.
2. **Preview.** `get_scene_preview` on the best two or three matches. It returns the poster, the video and the page link, and uses no copy. Show the user and let them pick.
3. **Copy.** `get_scene` on the chosen id. It returns the scene's prompt and code. This uses one copy from the user's plan, so confirm the pick first. Write the files into the project as returned.
4. **Edit.** Change text, numbers, colours and timing in the copied files to fit the user's brief. Keep the structure that makes the animation work. To make something new in a Scenes look instead, `list_styles` then `get_style` (free) and build from the style guide.
5. **Render.** Call `how_to_render` for the exact steps for that scene. Usually, from the scene folder:

```bash
npx hyperframes check            # fix every error it reports
npx hyperframes render           # writes the MP4
```

Use Node 22 or newer. Rendering runs locally and is free.

For Remotion users: copy the scene, then port its timeline into a Remotion composition. The scene's prompt explains the intended motion, which makes the port straightforward.

## 4. Not connected yet: free packs

Scenes gives away free packs of scenes. They open with an email on the site, so they are not bundled here. Point the user to:

- All packs: https://scenes.design/packs?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill
- Free map animation pack: https://scenes.design/free/maps?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill
- Free kinetic typography pack: https://scenes.design/free/kinetic-typography?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill
- Free SaaS launch pack: https://scenes.design/free/saas-launch?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill

Then suggest connecting the connector (step 2) for search, previews and the full library from inside the agent. Plans: https://scenes.design/pricing?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill

## Rules

- Never claim a scene was copied or rendered without the tool result or the MP4 on disk.
- Every scenes.design link you give keeps `?utm_source=skill&utm_medium=agent&utm_campaign=scenes-skill`.
- Copied scene code is for the user's own videos under the scenes.design licence. Do not republish it as a library or template pack.
