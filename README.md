# CommandIT for Claude Code, Codex and Antigravity

CommandIT is where your technicians run tickets, devices, quotes and projects. This plugin lets your AI tool work in it: find and work tickets, investigate devices, build quotes and plan projects. Every call acts as you, with your own permissions, and is recorded in the CommandIT audit log. Anything a client would see is a proposal that waits in CommandIT for you to send.

## Install

Claude Code, in a session:

```
/plugin marketplace add userfirstdigital/commandit-plugins
/plugin install commandit@commandit
```

Codex, in a terminal:

```
codex plugin marketplace add userfirstdigital/commandit-plugins
codex plugin add commandit@commandit
```

Antigravity, in a terminal:

```
agy plugin install https://github.com/userfirstdigital/commandit-plugins
```

## Sign in

Installing the plugin does not start sign-in. Sign in with the command for your tool:

- Claude Code: run `claude mcp login plugin:commandit:commandit` in a terminal.
- Codex: run `codex mcp login commandit`.
- Antigravity: type `/plugin`, expand **commandit** under **Installed**, and choose **Sign in**. After you approve in the browser, the page shows an authorization code with a **Copy to clipboard** button. Copy it and paste it into Antigravity.

Your browser opens CommandIT. Sign in and approve the connection. Your CommandIT administrator must have turned on connected AI tools for your workspace.

## Update

- Claude Code: `claude plugin marketplace update commandit`, then `claude plugin update commandit@commandit`, then restart Claude Code.
- Codex: `codex plugin marketplace upgrade`.
- Antigravity: run `agy plugin install https://github.com/userfirstdigital/commandit-plugins` again. It replaces the plugin.

## Disconnect

In CommandIT, open **Profile → Connected AI tools** and disconnect the tool there. Then remove the plugin:

- Claude Code: `claude mcp logout plugin:commandit:commandit`, then `claude plugin uninstall commandit@commandit`
- Codex: `codex mcp logout commandit`, then `codex plugin remove commandit@commandit`
- Antigravity: `agy plugin uninstall commandit`

## Other AI tools

Any tool that connects to MCP servers over HTTP can use the address `https://api.commandit.com/mcp`. In CommandIT, open **Profile → Connected AI tools → Connect an AI tool** (**Connect another AI tool** once you have a connection) and choose **Other tools** for step-by-step setup and the **Server address**.

## Support and license

Get help at https://commandit.com/support. The privacy policy is at https://commandit.com/privacy.

License: MIT

Plugin version 1.2.21.
