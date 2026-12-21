# Ludivin Astrology

Ask for a birth chart, the transits of the coming year or the sky of the day,
and get an answer built on computed positions. The Ludivin server calculates the
sky with NASA JPL's DE440 ephemeris; the skill teaches the assistant which
calculations to ask for, what to check first, and how to speak about the result.

## Try it

- "Here are my date, time and place of birth. What does my birth chart say?"
- "What will 2027 be about for me, and which dates matter most?"
- "Here are our two birth dates, times and places. What flows easily between us,
  and what needs care?"
- "When is the next full moon, and which sign is it in?"

Have the date, the local time and the town of birth ready. Without the time, the
assistant leaves out the Ascendant and the houses instead of inventing them.

The assistant answers in your language. The server's raw results are in French.

## What it contains

- One skill, `ludivin-astrology`: plain text instructions, no script.
- One remote MCP server, `https://ludivin.com/api/mcp`: 21 read-only calculation
  tools. No account, key or payment during the beta.

## Install

- **Claude Code**: run `claude --plugin-dir <path to this folder>` to try it.
- **Claude app, skill only**: zip the `skills/ludivin-astrology` folder, upload it
  in the skills settings, and add `https://ludivin.com/api/mcp` as a custom
  connector.

The server is also published as the npm package
[`@cosmosos/mcp-ephemeris`](https://www.npmjs.com/package/@cosmosos/mcp-ephemeris),
to run on your own computer.

## Data

To calculate a chart, the assistant sends the date, time, time zone and
coordinates of birth to `ludivin.com`. They are used for the calculation and are
not recorded. The server keeps the name of the tool called and the time of the
call, with no identifier, and technical logs that include the IP address. One
tool, `validate_against_horizons`, asks NASA's public Horizons service for
planet positions; it receives a date, never birth details.

Privacy policy: <https://ludivin.com/en/confidentialite#mcp>

## If something goes wrong

- **The tools do not appear**: check that the `ludivin` connector is connected.
- **A date or time is refused**: the message says which field to correct. Give
  the local time of birth; the server handles daylight saving time.
- **Anything else, security reports included**: contact@ludivin.com

## Good to know

The positions are checked against NASA data. Astrological interpretation is a
symbolic tradition, not a science, and does not replace medical, legal or
financial advice.

## License

The plugin is licensed under [CC BY-NC 4.0](LICENSE): you may share and adapt it
for non-commercial use, with credit to Ludivin (https://ludivin.com). For
commercial use: contact@ludivin.com. The MCP server is a separate project under
the MIT license.
