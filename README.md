<p align="center"><a href="https://signalpirates.com/"><img src="assets/ship.webp" alt="Signal Pirates. A ship traced in gold circuitry sails between two radio beacons."></a></p>

# Signal Pirates

**Bleeding-edge AI, hardware hacking, rogue electronics**

Signal Pirates is a two-host podcast from DarkCode Labs and haKC Radio. Each edition opens with the lineup, then gives every subject its own chapter, sources and a practical idea. New episodes daily at 6:00 AM Central, including weekends. Expect primary sources, a useful build or measurement you can try, and a clear account of what is still unknown.

[Interactive listening room](https://signalpirates.com/) · [Signal Pirates on YouTube](https://www.youtube.com/playlist?list=PLcsvcy4yXo-k) · [YouTube Music](https://music.youtube.com/playlist?list=PLcsvcy4yXo-k) · [Archive updates](https://github.com/darkcodelabs/SignalPiratesShow/commits/main.atom)

<!-- episodes:start -->

## Episode archive

- [Episode 4: Operationalizing Earth Intelligence and Reasoning Frontiers](episodes/2026-12-17-signal-pirates-multi/README.md) (2026-12-17)
- [Episode 2: The Frontier Gap, Wet Labs, and Physical Pokes](episodes/2026-12-16-signal-pirates-multi/README.md) (2026-12-16)
- [Episode 1: Decisions API, Imager Privilege Splits, and Operational Guardrails](episodes/2026-12-15-signal-pirates-rundown/README.md) (2026-12-15)
- [Episode 3: Systems, Stacks, and Shared Busses](episodes/2026-12-14-signal-pirates-multi/README.md) (2026-12-14)

<!-- episodes:end -->

The [machine-readable catalog](catalog.json) lists every published edition. Each show has a permanent episode number. For example, call the MCP tool `edition` with `{"episode_number": 2}` for Episode 2 and its source notes. The listening room links each episode to its chapters, source cards, transcript when reviewed, and dated corrections. Select a chapter to seek, or open **Ask the Show** to search published evidence and explore six research lenses while playback continues.

## Take an episode into your own research

Open an episode folder and download its `README.md`, or choose **Copy full notes** on the episode page. The notes travel as one document with the episode ID, measured chapter times, claims, interpretation, sources, and open questions. The companion `episode.json` is suitable for scripts.

Paste the notes into your AI client with this question:

> Pick one subject. Which claim most affects the decision a listener could make? Quote its evidence, give the source ID and chapter time where available, distinguish the hosts' interpretation, and name one observation that could change the conclusion.

## Connect an MCP client

The public archive supports read-only Streamable HTTP at `https://mcp.signalpirates.com/mcp`. For Codex, add this entry to your user `config.toml`:

```toml
[mcp_servers.signal_pirates]
url = "https://mcp.signalpirates.com/mcp"
```

Ask your client to call `search` with `{"query":"hardware","limit":5}`. Use an ID from the results with `edition` for the complete record or `citations` for its sources. You can also compare editions, find build picks, check the watchlist, and trace corrections. A search of an empty archive returns zero matches.

### Listen and follow

[Connect your AI to Signal Pirates](https://signalpirates.com/connect/) for the server address and step-by-step ChatGPT setup.

Ask your AI to play the latest Signal Pirates or a numbered episode. The `play_episode` tool accepts an empty object for the latest air date or `{"episode_number":2}` for Episode 2. Tap Play in a compatible MCP Apps client. The card includes chapter links and a direct YouTube link if your client blocks the embedded player.

To follow future releases in a client that supports polling, ask it to call `follow_releases` once with `{}` and save `latest_cursor` on your device. Later, call it with that cursor, process each page, and save `next_cursor`. A corrected video keeps its episode number. Notification delivery and background checks depend on your client. You can also read the [public release feed](https://signalpirates.com/releases.json).

## Sources and corrections

The agenda lists the subjects. Each topic has a measured skip point, linked sources, a practical idea and a research prompt. Watchlist records what to revisit.

Published notes distinguish sourced facts from interpretation and link claims to their sources. Corrections carry a date and a link to the affected episode. To suggest a correction, include the episode ID, the claim, and a primary source in a [repository issue](https://github.com/darkcodelabs/SignalPiratesShow/issues).

<p><a href="https://www.youtube.com/channel/UCGQmy0JFCKVieoxKHljW8UA"><img src="assets/studio-logo.webp" width="128" alt="DarkCode Labs production channel"></a></p>
