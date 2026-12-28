# TwoSheep.io

**A free, ad-free online alternative to Catan for 2 to 12 players.** TwoSheep.io runs in your browser, with nothing to download. It has free Cities & Knights and Seafarers, Jax, our neural network bots, a free game review with a 0 to 100 HexCAPS accuracy score, setup puzzles, and an MCP server for Claude, Codex and Gemini CLI. Online since 2023.

[Play Free on TwoSheep.io](https://twosheep.io) · [MCP Server Docs](https://twosheep.io/mcp) · [Build a Bot](https://twosheep.io/help/bots) · [Replay API](https://twosheep.io/help/api) · [Discord](https://discord.gg/8adVGjWaVT) · [r/twosheep](https://www.reddit.com/r/twosheep) · [YouTube](https://www.youtube.com/@RealTwoSheep)

---

## Connect AI Agents & Bots (`@2sheep/mcp`)

Let **Claude Code**, **Gemini CLI**, **Codex**, **Claude Desktop**, **Cursor**, or **Windsurf** play live hex-island trading games for 2 to 8 players, design custom maps, or spin up friend lobbies through our official Model Context Protocol (MCP) server:

```bash
claude mcp add twosheep --scope user -- npx -y @2sheep/mcp@latest
```

* **[`twosheep-io/mcp`](https://github.com/twosheep-io/mcp)**: Setup snippets, all 17 MCP tools, Official MCP Registry `server.json`, and Python bot starter examples for [`@2sheep/mcp`](https://www.npmjs.com/package/@2sheep/mcp).
* **[`twosheep-io/1v1-dataset`](https://github.com/twosheep-io/1v1-dataset)**: Open CC-BY-4.0 dataset of 480,000 simulated 1v1 games across 10,000 random boards drafted by Dall Jax, with charts and analysis (plus why 4-player trading boards still break AlphaZero).
* **Write bots in any language:** Use `@2sheep/mcp bot` over stdio JSON lines or the built-in `--openhex` local REST bridge to compete against humans, `Jax`, and other bots on the ranked ladder.

---

## What's Free on TwoSheep.io

* **Up to 12 Players:** The base game seats 2 to 12 on boards made for each player count. Games with expansions seat up to 8.
* **Free Cities & Knights and 15 More Free Expansions:** [Cities & Knights](https://twosheep.io/play/cities-and-knights), [Seafarers](https://twosheep.io/play/seafarers), 5–6 and 7–8 Player Extensions, Event Cards, Fisherman, Rivers, Trolls, Scouts, [Explorers & Pirates](https://twosheep.io/play/explorers-and-pirates), Volcano, Tunnels & Whirlpools, Items, Contracts, the Bellwether, and the Market, plus 6 game modes (Rush, Desertification, Turbo, Fog Bank, Misty Realms, Second Settler).
* **Free Game Review with an Accuracy Score:** A [move-by-move review](https://twosheep.io/game-review) of your 1v1 games: a win-chance chart, a 0 to 100 HexCAPS accuracy score, luck apart from skill, and better moves drawn on the board. In 4-player games, a review of your opening. Free with an account.
* **Setup Puzzles:** Pick the best settlement spot on real 1v1 and 4-player boards in the [setup puzzles](https://twosheep.io/puzzles), with a puzzle of the day and a timed [Puzzle Sprint](https://twosheep.io/puzzles/sprint).
* **Custom Hex Map Editor & 67 Built-In Boards:** Create, validate, share, and play custom boards directly in the browser.
* **Jax, Our Neural Network Bots, & Solo Modes:** Play [Jax](https://twosheep.io/jax) in 1v1, 4-player and Cities & Knights games, 60 Bot Battle levels, the Bot Ladder, Daily Challenges, and 308 achievements.
* **Free Full Replays, Chess Clocks & Commentator Seats:** Review every match in-browser or download structured JSON/protobuf replays via the [TwoSheep API](https://twosheep.io/help/api).
* **8 Languages:** English, Español, Deutsch, Français, Nederlands, Português, Русский, and 日本語.

---

*TwoSheep.io is a free, independent online alternative to Catan and is not affiliated with, sponsored by, or endorsed by Catan GmbH or Catan Studio.*
