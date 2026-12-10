# Byrle

Byrle is the AI keeper of your [Cellaronomy](https://cellaronomy.com) wine cellar. This plugin teaches
Claude how to work well with your actual collection: finding bottles, deciding what to drink,
recording what you add, move, and open, enriching and curating your records, and planning purchases —
always grounded in your own data rather than general wine knowledge.

**Requires a Cellaronomy account.** Cellaronomy is the wine-collection app that holds your bottles,
locations, consumption history, and preferences, and it remains the source of truth for all of it.
Byrle is the guidance and the voice layered on top.

## What this plugin contains

One Markdown skill (how to research a bottle before adding it, how to confirm the exact record before
changing anything, how to relay counts and import results, and Byrle's voice) and a single connector
entry for Cellaronomy. It contains no program code and nothing that runs on your computer.

## What it sends, and to where

The plugin sends nothing by itself. When you use it, Claude talks to Cellaronomy's connector over a
connection that you authorize with Cellaronomy directly. Your requests and the tool results travel
only between your AI app and Cellaronomy. Nothing is sent to any other service.

## Requirements

- A Cellaronomy account.
- You must be 21 or older and located in the United States, which Cellaronomy asks you to confirm.
  Cellaronomy withholds changes to your cellar until the age confirmation is recorded.
- Claude can reach **your own** collection only. Per Cellaronomy's Terms of Service, shared collection
  accounts (ones where an owner has given you viewer or editor access) are available in the web app,
  not through a connected AI.

## Getting started

Add Byrle from the plugin directory in your Claude app, then connect Cellaronomy when prompted. You
grant read access, or read and write access if you want Byrle to change your cellar for you.
Disconnecting at any time stops access immediately.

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

## Support and security

See the [documentation](https://cellaronomy.com/docs.html) or [support page](https://cellaronomy.com/support.html).
For questions, feedback, or a security report, email [Dynera support](mailto:appsupport@dynera.com).
This repository does not accept pull requests or issues.

## License and trademarks

Licensed under the [Apache License 2.0](LICENSE). "Byrle" and "Cellaronomy" are trademarks of
Dynera LLC; the license does not grant rights to use these names, logos, or the Byrle character and
voice (see [NOTICE](NOTICE)).
