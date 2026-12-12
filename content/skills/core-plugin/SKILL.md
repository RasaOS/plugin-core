---
name: core-plugin
description: Call the core plugin from a brain — check it is running, use its interface, and read its secrets by name only. Template; a fork renames it <name>-plugin.
---

# core-plugin

How a brain uses this plugin. A plugin is code: the brain calls it, it does
not reason. (Template: a fork describes its real interface here.)

## Behavior contract

- Call the plugin through its declared interface (a function, an MCP tool, an HTTP endpoint). Don't reimplement what it does.
- Secrets are named, never read into the conversation or written to a file.
- If the plugin is not running, say so and stop. Don't fake its output.

## Process

1. Check that it is up (the fork names its health check: an endpoint, `rasa fn run <name>-status`, or an MCP ping).
2. Call it with the smallest request that does the job.
3. Report what it returned, with any error text verbatim.

## What NOT to do

- Don't put a token, URL with credentials, or key in a prompt, record or commit.
- Don't widen its scopes to get past an error; report the error.

## Done when

- The call succeeded and its result is reported, or the failure is reported with its exact error.
