---
name: scavio-setup
description: Use when Scavio is not connected yet, when a Scavio tool says the connection is not authorized, or when the user asks how many Scavio credits they have left.
---

# Connect Scavio

## Sign in

This plugin connects to `https://mcp.scavio.dev/grokbuild` and signs in with
your Scavio account in the browser. There is no API key to copy.

1. Open **Customize** (or **Settings -> MCP**) and find the `scavio` server.
2. Click **Connect**. A browser window opens on scavio.dev.
3. Sign in or create a free account, then click **Authorize**.
4. Back in the app, the server shows its tools.

## Check it works

Call `get_usage`. It returns the plan, the remaining credit balance and the
credits used this period, and costs nothing.

## Not authorized

If a tool returns "The Scavio connection is no longer authorized", disconnect
the `scavio` server in Customize and connect it again, then retry the call.

## Out of credits

If a tool says the account has no credits left, the request was not run. The
user can add credits from the dashboard at https://scavio.dev.
