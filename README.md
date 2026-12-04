# Ranger MCP server

[![mcptry](https://mcptry.com/badge/io.github.alexvesely18-dot/ranger)](https://mcptry.com/servers/io.github.alexvesely18-dot/ranger)

Ranger's MCP server lets an AI assistant answer trip questions about US public land with live data: which campgrounds are near a place and whether they can be reserved, which trails are worth hiking nearby, and whether fire, smoke, river levels, weather, closures or air quality affect a spot right now. It is a hosted server run by [Ranger](https://www.try-ranger.com). There is nothing to install, and every tool is read-only.

This repository holds the server's registry metadata (`server.json`) and this README. The server's code is not here.

## Endpoint

- URL: `https://www.try-ranger.com/mcp`
- Transport: Streamable HTTP
- Authentication: none

## Add it to a client

Claude Code:

```sh
claude mcp add --transport http ranger https://www.try-ranger.com/mcp
```

Claude Desktop or claude.ai: open Settings, then Connectors, choose "Add custom connector", and paste the URL above.

Other clients that read an `mcpServers` config:

```json
{
  "mcpServers": {
    "ranger": {
      "type": "http",
      "url": "https://www.try-ranger.com/mcp"
    }
  }
}
```

## Tools

- `find_campgrounds`: finds campgrounds within a radius of a coordinate across federal, state and private land, with whether each is reservable and a booking link.
- `find_trails`: finds named hiking trails within a radius of a coordinate, with distance, elevation gain and route shape where known.
- `check_conditions`: checks live conditions at a coordinate (wildfire perimeters, river levels against seasonal normals, weather advisories for the next 7 days, park closures and alerts, air quality) and returns a 0 to 100 Trip Safety Score. It reports what was checked and what is unknown separately, so a missing warning is never presented as an all-clear.

## Registry

Listed in the official MCP Registry as `io.github.alexvesely18-dot/ranger`.
