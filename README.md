![Byrle lantern icon](assets/icon.png)

# Byrle

Byrle is the AI keeper of your [Cellaronomy](https://cellaronomy.com) wine cellar. This plugin teaches
Claude how to work well with your actual collection: finding bottles, deciding what to drink,
recording what you add, move, and open, enriching and curating your records, and planning purchases —
always grounded in your own data rather than general wine knowledge.

**Requires a Cellaronomy account.** Cellaronomy is the wine-collection app that holds your bottles,
locations, consumption history, and preferences, and it remains the source of truth for all of it.
Byrle is the guidance and the voice layered on top.

## What this plugin contains

- `skills/byrle-cellar/SKILL.md` — one Markdown skill: how to research a bottle before adding it, how
  to confirm the exact record before changing anything, how to relay counts and import results, and
  Byrle's voice.
- `.mcp.json` — a single remote server entry for Cellaronomy's MCP endpoint.

That's all. There is no local server, no script, no hook, no package install, and no credential.

## What it sends, and to where

The plugin sends nothing by itself. When you use it, Claude connects to Cellaronomy's MCP server at
`https://app.cellaronomy.com/mcp` over an OAuth connection that you authorize with Cellaronomy
directly. Your requests and the tool results travel only between your AI app and that server. Nothing
is sent to any other service, and the plugin fetches nothing from the network.

## Requirements

- A Cellaronomy account (sign up at [cellaronomy.com](https://cellaronomy.com)).
- You must be 21 or older and located in the United States, which Cellaronomy asks you to confirm.
  Cellaronomy's server withholds changes to your cellar until the age confirmation is recorded.
- Claude can reach **your own** collection only. Per Cellaronomy's Terms of Service, shared collection
  accounts (ones where an owner has given you viewer or editor access) are available in the web app,
  not through a connected AI.

## Installing

In a Claude app, add Byrle from the plugin directory. In Claude Code you can also try it from a clone:

```bash
claude --plugin-dir ./byrle-plugin
```

Then connect Cellaronomy from your app's connector settings and sign in when prompted. You grant
read access, or read and write access if you want Byrle to change your cellar for you. Disconnecting
the connector at any time stops access immediately.

## Screenshots

Claude choosing a bottle for a dinner from what is actually on hand:

![Claude comparing three bottles from the user's cellar and recommending one for a ribeye dinner](assets/screenshot-choose-a-bottle.png)

Finding exactly where a bottle is stored:

![Claude answering where a specific Barolo is stored, with a Cellaronomy search result card](assets/screenshot-find-a-bottle.png)

Adding a bottle with researched details, for the user to confirm:

![Claude adding twelve bottles of a Napa Cabernet with region, grape, drinking window and critic score filled in, and a pending-confirmation card](assets/screenshot-add-a-bottle.png)

These screenshots show Claude using a Cellaronomy cellar through the Cellaronomy connector; the
bottle names and quantities come from a test collection.

## Examples

- "What should I drink tonight with steak?"
- "I just picked up a bottle of 2019 Caymus Cabernet, add it to my cellar."
- "Mark the Opus One as consumed, we had it last night."
- "What's been sitting in my cellar the longest?"
- "Import this spreadsheet of my collection."

## Privacy and terms

The plugin collects nothing. Everything you do through it is governed by Cellaronomy's
[privacy policy](https://app.cellaronomy.com/privacy) and
[terms of service](https://app.cellaronomy.com/terms).

## Support

Documentation: [cellaronomy.com/docs.html](https://cellaronomy.com/docs.html). Help:
[cellaronomy.com/support.html](https://cellaronomy.com/support.html). You can also email
[appsupport@dynera.com](mailto:appsupport@dynera.com). To report a security issue, see
[SECURITY.md](SECURITY.md).

## Contributions

This repository is maintained by Dynera LLC and does not accept pull requests or issues. For
questions, bug reports, or feedback, email [appsupport@dynera.com](mailto:appsupport@dynera.com).

## License and trademarks

Licensed under the [Apache License 2.0](LICENSE). "Byrle" and "Cellaronomy" are trademarks of
Dynera LLC; the license does not grant rights to use these names, logos, or the Byrle character and
voice (see [NOTICE](NOTICE)).
