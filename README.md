# Ludivin astrology skill

A skill that teaches an AI assistant to use the Ludivin ephemeris MCP server
well: which tools to call, what to check before calling them, and how to speak
about the result. The sky is computed by the server, never guessed.

It needs the server: remote `https://ludivin.com/api/mcp`, or local
`npx -y @cosmosos/mcp-ephemeris`.

## Install

- **Claude Code**: copy the `ludivin-astrology` folder into `~/.claude/skills/`.
- **Claude app**: zip the `ludivin-astrology` folder and upload it in the skills settings.

## License

The skill is licensed under [CC BY-NC 4.0](ludivin-astrology/LICENSE.txt): you
may share and adapt it for non-commercial use, with credit to Ludivin
(https://ludivin.com). For commercial use: contact@ludivin.com.

The MCP server is a separate project under the MIT license.
