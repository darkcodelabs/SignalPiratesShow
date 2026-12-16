<p align="center"><a href="https://signalpirates.com/"><img src="assets/ship.webp" alt="Signal Pirates. A ship traced in gold circuitry sails between two radio beacons."></a></p>

# Signal Pirates

**Bleeding-edge AI, hardware hacking, rogue electronics**

Signal Pirates is a two-host podcast from DarkCode Labs and haKC Radio. Each edition follows one question from the first signal to the evidence behind it. Expect primary sources, a useful build or measurement you can try, and a clear account of what is still unknown.

[Interactive listening room](https://signalpirates.com/) · [Signal Pirates on YouTube](https://www.youtube.com/playlist?list=PLcsvcy4yXo-k) · [YouTube Music](https://music.youtube.com/playlist?list=PLcsvcy4yXo-k) · [Archive updates](https://github.com/darkcodelabs/SignalPiratesShow/commits/main.atom)

## Episode archive

<!-- episodes:start -->

## Episode archive

- [What should builders measure before trusting a local agent stack?](episodes/2026-12-15-signal-pirates/README.md) (2026-12-15)

<!-- episodes:end -->

The [machine-readable catalog](catalog.json) lists every published edition. The listening room links each episode to its chapters, source cards, transcript when reviewed, and dated corrections. Select a chapter to seek, or open **Ask the Show** to search published evidence and explore six research lenses while playback continues.

## Take an episode into your own research

Open an episode folder and download its `README.md`, or choose **Copy full notes** on the episode page. The notes travel as one document with the episode ID, measured chapter times, claims, interpretation, sources, and open questions. The companion `episode.json` is suitable for scripts.

Paste the notes into your AI client with this question:

> Which claim most affects the answer to the episode's central question? Quote its evidence, give the source ID and chapter time where available, distinguish the hosts' interpretation, and name one observation that could change the conclusion.

## Connect an MCP client

The public archive supports read-only Streamable HTTP at `https://mcp.signalpirates.com/mcp`. For Codex, add this entry to your user `config.toml`:

```toml
[mcp_servers.signal_pirates]
url = "https://mcp.signalpirates.com/mcp"
```

Ask your client to call `search` with `{"query":"hardware","limit":5}`. Use an ID from the results with `edition` for the complete record or `citations` for its sources. You can also compare editions, find build picks, check the watchlist, and trace corrections. A search of an empty archive returns zero matches.

## Sources and corrections

Intercept introduces the question. Signal Intelligence checks the reporting, Below Deck examines the mechanism, and Workbench turns it into a practical test. Watchlist records what to check next. Dead Reckoning revisits earlier conclusions when evidence changes.

Published notes distinguish sourced facts from interpretation and link claims to their sources. Corrections carry a date and a link to the affected episode. To suggest a correction, include the episode ID, the claim, and a primary source in a [repository issue](https://github.com/darkcodelabs/SignalPiratesShow/issues).

<p><a href="https://www.youtube.com/channel/UCGQmy0JFCKVieoxKHljW8UA"><img src="assets/studio-logo.webp" width="128" alt="DarkCode Labs production channel"></a></p>
