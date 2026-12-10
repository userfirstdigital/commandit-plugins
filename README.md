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

The browser opens CommandIT. Sign in and approve the connection. Your CommandIT administrator must have turned on connected AI tools for your workspace. If Codex did not open the sign-in when you installed the plugin, run `codex mcp login commandit`.

## Update

- Claude Code: `claude plugin update commandit@commandit`, then restart Claude Code.
- Codex: `codex plugin marketplace upgrade commandit`, then `codex plugin remove commandit@commandit` and `codex plugin add commandit@commandit`.
- Antigravity: `agy plugin uninstall commandit`, then `agy plugin install https://github.com/userfirstdigital/commandit-plugins`.

## Disconnect

In CommandIT, open **Profile → Connected AI tools** and disconnect the tool there. Then remove the plugin:

- Claude Code: `claude plugin uninstall commandit@commandit`
- Codex: `codex plugin remove commandit@commandit`
- Antigravity: `agy plugin uninstall commandit`

## Other AI tools

Any tool that connects to MCP servers over HTTP can use the address `https://api.commandit.com/mcp`. In CommandIT, open **Profile → Connected AI tools → Connect an AI tool** (**Connect another AI tool** once you have a connection) and choose **Other tools** for step-by-step setup and the **Server address**.

Plugin version 1.0.1.
