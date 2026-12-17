# Episode 3: Systems, Stacks, and Shared Busses

2026-12-14

Published: 2026-12-17T02:48:46.736923+00:00. This is the actual publication timestamp, separate from the original edition date.

Historical reconstruction published late. The edition date labels the original source window, not an airing at 06:00. Original edition date: 2026-12-14.

What happens when our assumptions about silent defaults and shared hardware collide with field realities?

[Signal Pirates on YouTube](https://www.youtube.com/playlist?list=PLcsvcy4yXo-k)

[Watch the full episode](https://www.youtube.com/watch?v=Us94prPpwcU) | [Interactive chapters and sources](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/)

Skip intro: 00:20 (20 seconds). The fresh edition begins at this measured boundary.

## Chapters

- 0:00.000 to 0:20.000 | Intro | Intro | 

- 0:20.000 to 0:53.079 | Agenda | What is on the bench today? | S1, S2, S3, S4, S5, S6, S7, S8

- 0:53.079 to 2:05.319 | Topic | How did eighty-one government IIS servers get hit in half a day? | S1

- 2:05.319 to 3:06.839 | Topic | What did the Labor Department actually confirm about state unemployment hacks? | S2

- 3:06.839 to 4:29.639 | Topic | Why does uv throw out a broken wheel download instead of resuming it? | S3

- 4:29.639 to 5:26.359 | Topic | Why is Vite sitting on CISA's known exploited list? | S4

- 5:26.359 to 7:11.953 | Topic | How did asking a mesh radio for its status wipe out its battery reading? | S5

- 7:11.953 to 8:50.293 | Topic | Why were serial setup logs getting clipped over USB on ESP32? | S6

- 8:50.293 to 10:07.808 | Topic | Why did the SenseCAP screen stay black while the backlight turned on? | S7

- 10:07.808 to 10:58.208 | Topic | What should kernel testers run as Linux 7.4 hits rc7? | S8

- 10:58.208 to 11:22.018 | Watchlist | Where should teams focus their checks this week? | S1, S4, S5, S6, S7

## Subjects and agent context

### How did eighty-one government IIS servers get hit in half a day?

[Listen at 0:53.079](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/#t=53.079). Measured end: 2:05.319.

Evidence: S1

Idea: Audit internet-facing IIS servers, apply pending operating system updates, remove unnecessary features, and enforce ingress strictly through a web application firewall.

Agent prompt: Examine public system logs and firewall configurations for the specified web services. Detail any uncertain or missing perimeter boundaries and verify whether public access is routed exclusively through a WAF without accessing private internal files.

- Infrawatch reported eighty-one compromised U.S. government servers identified in under thirteen hours across ten state agencies and forty-five local bodies. [S1]

### What did the Labor Department actually confirm about state unemployment hacks?

[Listen at 2:05.319](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/#t=125.319). Measured end: 3:06.839.

Evidence: S2

Idea: Verify public agency advisories and service health portals for state unemployment infrastructure during federal criminal inquiries.

Agent prompt: Review dated official press releases and public portal statuses regarding state unemployment system operations. List reported status indications and any unresolved facts without asserting internal breach scope or private administrative details.

- The U.S. Department of Labor stated that cyberattacks targeted state-administered unemployment insurance systems and that no federal cyber infrastructure was compromised. [S2]

### Why does uv throw out a broken wheel download instead of resuming it?

[Listen at 3:06.839](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/#t=186.839). Measured end: 4:29.639.

Evidence: S3

Idea: Evaluate package download managers to verify that interrupted file downloads against weak or missing ETags restart cleanly from zero.

Agent prompt: Review the package manager release notes and HTTP specification compliance for caching. Identify what evidence distinguishes strong validators from weak ETags in resumed downloads, and highlight any unresolved failure conditions without reading local disk state.

- Astral's uv 0.13.15 restarts interrupted wheel downloads from the beginning if the original ETag is weak, missing, or altered. [S3]

### Why is Vite sitting on CISA's known exploited list?

[Listen at 4:29.639](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/#t=269.639). Measured end: 5:26.359.

Evidence: S4

Idea: Scan container builds and project dependencies for Vite instances and review vendor mitigation advisories against CISA KEV additions.

Agent prompt: Search public repositories and dependency manifests for affected Vite versions. Summarize official vendor guidance and state any uncertainty regarding exposure conditions without claiming access to private build systems.

- CISA added Vite vulnerability CVE-2026-140097 to the Known Exploited Vulnerabilities catalog on December 11, 2026. [S4]

### How did asking a mesh radio for its status wipe out its battery reading?

[Listen at 5:26.359](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/#t=326.359). Measured end: 7:11.953.

Evidence: S5

Idea: Ensure telemetry query protocols distinguish an empty request struct from an authentic zero-value measurement in node state stores.

Agent prompt: Analyze the protobuf message handler implementation for telemetry requests. Verify how null or unpopulated message fields are differentiated from legitimate zero-value sensor readings, citing commit notes while noting any unverified test coverage.

- In Meshtastic commit ca22ccb, a telemetry request with no fields set is no longer stored as the sender's own device metrics. [S5]

### Why were serial setup logs getting clipped over USB on ESP32?

[Listen at 7:11.953](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/#t=431.953). Measured end: 8:50.293.

Evidence: S6

Idea: Test serial output drivers under partial write conditions to prevent truncation of response buffers during USB CDC communication.

Agent prompt: Evaluate the serial logger and provisioning routines in the prerelease notes. Identify how buffer capacity constraints and task loops handle fragmented payloads, noting what testing remains unverified.

- ESPHome 2026.12.0b4 resolved truncated Improv responses over ESP32 USB CDC. [S6]

### Why did the SenseCAP screen stay black while the backlight turned on?

[Listen at 8:50.293](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/#t=530.293). Measured end: 10:07.808.

Evidence: S7

Idea: Enforce unified driver locking across shared I2C and SPI buses to prevent bus timeouts and display sleep/wake failures on composite hardware.

Agent prompt: Examine the hardware pinout and driver changes for the touch panel and radio interface. Detail how bus locking resolves timeout errors reported in field logs, and note any unverified fleet adoption metrics.

- In Meshtastic commit 1f8948, a field log showed expander reads and writes failing from boot with ESP_ERR_TIMEOUT on the SenseCAP Indicator. [S7]

- The SenseCAP Indicator's TCA9535 IO expander carries the ST7701 chip select and reset lines as well as the SX1262 chip select, reset, BUSY, and IRQ lines. [S7]

### What should kernel testers run as Linux 7.4 hits rc7?

[Listen at 10:07.808](https://signalpirates.com/episodes/2026-12-14-signal-pirates-multi/#t=607.808). Measured end: 10:58.208.

Evidence: S8

Idea: Validate kernel release candidate stability against regression test suites on spare staging hardware ahead of general availability.

Agent prompt: Inspect the recent commit logs for the kernel release candidate tag. Identify the scope of stabilization commits and state what hardware testing is required before considering deployment on test hardware.

- Linus Torvalds tagged Linux 7.4-rc7 on December 13, 2026. [S8]

## Facts

- Infrawatch reported eighty-one compromised U.S. government servers identified in under thirteen hours across ten state agencies and forty-five local bodies. [S1]
- The U.S. Department of Labor stated that cyberattacks targeted state-administered unemployment insurance systems and that no federal cyber infrastructure was compromised. [S2]
- Astral's uv 0.13.15 restarts interrupted wheel downloads from the beginning if the original ETag is weak, missing, or altered. [S3]
- CISA added Vite vulnerability CVE-2026-140097 to the Known Exploited Vulnerabilities catalog on December 11, 2026. [S4]
- In Meshtastic commit ca22ccb, a telemetry request with no fields set is no longer stored as the sender's own device metrics. [S5]
- ESPHome 2026.12.0b4 resolved truncated Improv responses over ESP32 USB CDC. [S6]
- In Meshtastic commit 1f8948, a field log showed expander reads and writes failing from boot with ESP_ERR_TIMEOUT on the SenseCAP Indicator. [S7]
- The SenseCAP Indicator's TCA9535 IO expander carries the ST7701 chip select and reset lines as well as the SX1262 chip select, reset, BUSY, and IRQ lines. [S7]
- Linus Torvalds tagged Linux 7.4-rc7 on December 13, 2026. [S8]

## Analysis

- Infrawatch recommends checking that an IIS server behind a web application firewall receives public web traffic only through that firewall. [S1]
- Because state workforce agencies operate independently, federal involvement remains limited to technical support and criminal investigation without indicating federal system breach. [S2]
- Treating weak ETags as sufficient validators for byte-range download resumption risks assembling corrupt wheel binaries from differing server responses. [S3]
- Adding a tool to the CISA catalog prompts immediate review of whether development-oriented servers are inadvertently reachable over untrusted networks. [S4]
- Failing to separate schema structure from data presence can cause empty query payloads to overwrite valid sensor telemetry in memory. [S5]
- Sharing a USB CDC channel across loggers and protocol handlers requires bounded draining to avoid dropped frame fragments. [S6]
- Running two independent I2C bus masters on the same physical bus causes collision timeouts that leave hardware expanders and downstream display resets unresponsive. [S7]
- Late-stage release candidates signal an essential phase for testing core platform stability rather than introducing feature changes. [S8]

## Actions

- Patch Windows Server systems, disable unused IIS features, and restrict IIS server ingress exclusively to trusted web application firewalls. [S1]
- Monitor official state workforce agency advisories and technical resources on Unemployment.gov for updates regarding service stability. [S2]
- Upgrade to uv 0.13.15 to ensure safe wheel validation and proper scoping of insecure host publishing flags. [S3]
- Review Vite deployments against vendor guidance to identify mitigations and restrict public internet accessibility. [S4]
- Update Meshtastic nodes once telemetry request filtering is incorporated into stable release builds. [S5]
- Benchmark ESPHome prerelease 2026.12.0b4 on non-production test devices to evaluate serial provisioning stability. [S6]
- Apply bus locking firmware updates for SenseCAP Indicator devices to prevent sleep/wake lockups caused by shared I2C and SPI lines. [S7]
- Execute automated regression and power cycle suites on spare testbeds using Linux 7.4-rc7. [S8]

## Open questions

- What specific remote exploitation vector was utilized in the NemesIIS campaign against IIS endpoints?
- Which specific state unemployment agencies experienced operational interruptions during the reported incident?
- How frequently did partial wheel downloads fail silent integrity checks prior to uv 0.13.15?
- What specific deployment scenarios leave Vite development servers vulnerable to remote exploitation under CVE-2026-140097?
- Will future Meshtastic revisions separate telemetry query types from data structures at the schema level?
- Does ESPHome 2026.12.0b4 resolve all USB CDC buffer stalls under heavy continuous logging loads?
- What proportion of deployed SenseCAP Indicator units experienced bus timeout lockups in the field?
- Are any unresolved driver regressions blocking the final Linux 7.4 release window?

## Topics

- Microsoft IIS
- uv
- Vite
- Meshtastic
- ESPHome
- Linux
- SenseCAP Indicator

## Picks

- Enforce strict WAF-only ingress filtering on all outward-facing IIS deployments. [S1]
- Deploy uv 0.13.15 across continuous integration pipelines to guarantee clean wheel artifact caching. [S3]
- Lock and synchronize all multi-peripheral I2C transactions through unified bus drivers on embedded Linux and RTOS devices. [S7]

## Watchlist

- Follow-up bulletins from state workforce agencies regarding service availability and investigation results. [S2]
- Vendor advisories and public patch releases related to Vite CVE-2026-140097. [S4]
- General availability announcement and final changelog for the Linux 7.4 release. [S8]

## Prompts

- Academic: Which result could an independent team reproduce?
- Operational: Which dependencies and versions affect deployment?
- Strategic: What new evidence would change the longer-term conclusion?
- Tactical: What small, reversible check would test the practical claim?
- Adversarial: Which reported risks apply to the stated threat model?
- Defense: How could a defender verify that a control works?

## Reviewed transcript

0:00.000 DJ: Signal Pirates.

0:04.150 Carter: First time here? Welcome. Everybody else, welcome back. I'm Carter. This is Signal Pirates from DarkCode Labs.

0:11.091 Abby: I'm Abby. Every day: AI, hardware hacks, rogue electronics, and something to try. Like and subscribe. Chapters and notes at Signal Pirates dot com.

0:20.000 Carter: First up today: Infrawatch catching eighty-one government IIS servers compromised in under thirteen hours, the Labor Department stepping in on state unemployment portal attacks, and Astral changing how uv resumes wheel downloads.

0:35.639 Abby: Then we've got Vite in the CISA catalog, Meshtastic battery readings, an ESPHome USB fix, a SenseCAP screen that stayed dark, and a Linux release candidate. First, what does Infrawatch recommend checking on a public IIS server?

0:53.079 Carter: Infrawatch reported that eighty-one U.S. government servers were compromised in under thirteen hours during a campaign linked to ARTEX exploiting a Microsoft IIS vulnerability known as NemesIIS.

1:07.239 Abby: The findings were shared with CISA and other defenders prior to publication. The targeting touched ten state agencies across ten states, including entities handling trauma care, emergency medical services, and environmental mapping for wildfires and floods, as well as a state legislature and a licensing regulator.

1:27.719 Carter: At the local level, forty-five bodies across twenty-four states were affected, spanning twenty-one cities, eighteen counties, four towns, a village, and a public authority. These systems run public portals for land records, document archives, and employee self-service.

1:46.439 Abby: For administrators managing exposed IIS environments, the immediate recommendation is to ensure Windows Server and hosted applications are patched, disable any unused IIS features, and enforce ingress so public web traffic is routed strictly through a web application firewall.

2:05.319 Carter: Cyberattacks have targeted state-administered unemployment insurance systems, prompting an active criminal investigation led by the U.S. Department of Labor Office of Inspector General alongside federal law enforcement partners.

2:19.799 Abby: The Department of Labor stated that no federal cyber infrastructure has been compromised or made vulnerable. Inspector General Anthony D'Esposito reported that investigators are still working to establish the full scope of these incidents and identify the perpetrators.

2:36.359 Carter: Securing those networks remains the responsibility of individual states, though the federal department is providing technical assistance and cybersecurity resources through the UI Integrity Center and Unemployment.gov.

2:51.159 Abby: Because impacts vary across jurisdictions, individuals and administrators should check their specific state workforce agency advisories and official portal updates directly to verify system status and report any suspicious activity.

3:06.839 Abby: Resuming an interrupted download feels like an obvious win right up until you notice that lowercase W and slash sitting in front of the ETag.

3:17.159 Carter: A weak validator. The spec only promises semantic equivalence, not that byte twelve thousand is the same byte twelve thousand across connections. If a proxy recompressed the stream or shifted an archive offset, sending a range header means you're blindly soldering two incompatible chunks together.

3:36.679 Abby: And with a Python wheel, you usually don't notice until the zip parser hits a garbage checksum at the very end. What caught my eye in uv's 0.13.15 release is how carefully they drew that line: they started accepting weak ETags to revalidate existing cached files without re-downloading them, but if an active wheel download gets cut off and the ETag was weak, missing, or changed, it scraps the partial file and restarts from byte zero.

4:06.519 Carter: Because cache revalidation only asks if the whole thing is still valid, while byte ranges demand absolute continuity. It makes me want to spin up a synthetic test server, simulate a dropped connection halfway through a wheel under a weak ETag, and see which package managers actually restart versus which ones splice the stream and leave you with broken installs.

4:29.639 Abby: CISA added a Vite vulnerability to the Known Exploited catalog on December 11th—CVE-2026-140097. The remediation deadline they set is December 14th.

4:44.119 Carter: A three-day turnaround leaves almost no buffer. Because Vite is so common in frontend toolchains and container build layers, finding every instance is often the hardest part.

4:56.039 Abby: The required action cites Binding Operational Directive 26-04 and forensic triage guidance. It instructs stakeholders to apply vendor mitigations, evaluate internet exposure, and discontinue use if patches or workarounds do not exist.

5:13.079 Carter: The practical move right now is auditing package manifests and running container scans specifically for Vite, then pulling the vendor advisory to verify your running version against their mitigation steps.

5:26.359 Carter: You ping a remote repeater across the ridge to check if its solar panel is keeping up, and the instant you ask, the map says you flatlined at zero percent battery.

5:36.839 Abby: Because you didn't just ask. To the receiving radio, your query arrived as a device metrics packet with zero fields filled in. So it politely saved that empty struct into your slot in its node database.

5:50.359 Carter: Default zeroes across the board. Airtime zero, battery zero. You killed your own status just by being curious.

5:59.073 Abby: And it wasn't just battery stats. In 2.8, querying a node for environment telemetry sent an empty EnvironmentMetrics packet. The receiver stored it, wiped your actual sensor history, and blanked you right off the screen.

6:13.713 Carter: The fix is a sixteen-byte guard checking if the incoming payload is empty before writing it to storage. And that sixteen-byte check immediately broke CI.

6:24.593 Abby: The rak4631 build was sitting at 751,992 bytes against a 752,000-byte budget. Exactly eight bytes of clearance. A two-line safety check pushed it over the edge.

6:41.153 Carter: Even though the app region has forty kilobytes of real flash left before the bootloader starts sweating. But wait—if you just check for an empty struct, what happens when a newer node sends a reading with only some future field you don't recognize yet?

6:57.073 Abby: That's why they didn't hand-roll field checks. The guard compares the whole variant against the zeroed scratch struct from ProtobufModule. If someone adds a barometer-plus field next year, an older node won't confuse your real reading for a ghost query.

7:11.953 Carter: USB CDC will look you dead in the eye, accept half your payload, and walk away like the transaction succeeded.

7:19.793 Abby: Because write returns the byte count that actually fit into the endpoint FIFO, not a promise. If the driver treats write as all-or-nothing, whatever didn't squeeze in just vanishes.

7:32.193 Carter: Which is exactly what Francesco Pace ran into on ESPHome. Native USB CDC on the ESP32 was truncating Improv serial responses mid-frame, leaving the provisioning host staring at an incomplete packet and timing out.

7:49.153 Abby: It hides during bench testing because hardware UARTs either take the whole small frame into a hardware FIFO or block until it drains. USB CDC depends entirely on the host's polling cadence and endpoint packet boundaries.

8:05.333 Carter: Switch from a CP2102 to an ESP32-S2 with native USB, and suddenly your state machine is getting sliced in half. We need to stop assuming serial transports are atomic.

8:19.173 Abby: We could inject a mock transport into the serial harness that caps every write call to half the requested length, regardless of buffer space.

8:28.053 Carter: A spiteful little shim that forces every single response to split across loop iterations. If the driver drops the tail or corrupts the next packet header, we fail the build right there.

8:40.133 Abby: And if the output driver already tracks an offset and drains the remainder on subsequent passes, the provisioning trace will stay clean even under synthetic host stalls.

8:50.293 Carter: You hit the button on the Indicator, the GPIO backlight lights up, and the screen stays pitch black.

8:57.333 Abby: After an hour?

8:58.933 Carter: Sometimes an hour, but the field log showed ESP_ERR_TIMEOUT from boot. LovyanGFX polled touch with its own I2C routine on the exact controller Wire was using for the expander.

9:15.278 Abby: The TCA9535 that toggles chip select and reset for both the display and the radio.

9:22.258 Carter: BUSY and IRQ too. And the panel's three-wire command interface shares SCK and MOSI directly with that SX1262.

9:33.228 Abby: So any background LoRa traffic during wake stomps display configuration unless you hold spiLock.

9:39.948 Carter: They routed touch through Wire and held spiLock across sleep and wake. The glass finally lights up reliably, only to reveal every tap is point-mirrored. PR 7660 had moved the 180-degree rotation into the ST7701 init registers instead of setRotation. The display turned, touch never saw it, and swipes have been landing in the opposite corner ever since.

10:07.808 Abby: Seven-point-four just hit rc7.

10:10.848 Carter: Which means Linus wants to believe the tree is quiet right before general availability.

10:16.368 Abby: And right before everyone who skipped the early candidates finally compiles it and starts screaming. I want to pull rc7 onto the spare staging boxes and hammer it with our regression suites.

10:28.528 Carter: If rc7 locks up under real load, you're babysitting serial consoles all evening.

10:34.768 Abby: That's why it goes on the spare hardware. If a regression suite panics the kernel now, we get a clean bisect while rc7 is still the target. If it survives, what would change your mind?

10:46.608 Carter: Finding zero silent page corruption after a night of storage fuzzing. Do that without throwing a single trace, and I might actually stop treating release candidates like live ordnance.

10:58.208 Carter: To close out: lock your IIS bindings exclusively to your reverse proxy subnet, and make sure nobody left a raw Vite development server exposed on an external IP.

11:09.968 Abby: And on the hardware side, watch out for shared I2C and SPI lines stepping on each other like we saw with the SenseCAP Indicator. The notes are at Signal Pirates dot com.

11:21.088 Carter: Talk soon.

## Sources

- [S1] ARTEX NemesIIS Campaign Compromised 81 U.S. Government Servers | Infrawatch (2026-12-11) <https://infrawatch.com/blog/artex-us-government-servers-nemesiis>. original_research, CSS meta[name="description"], meta[property="og:description"], p (retained public-impact paragraphs); document https://infrawatch.com/blog/artex-us-government-servers-nemesiis

- [S2] US Department of Labor issues statement on cyber incident targeting state unemployment insurance systems (2026-12-11) <https://www.dol.gov/index.php/newsroom/releases/osec/osec20261211-0>. agency_notice, CSS meta[name="description"], meta[property="og:description"], p (retained public-impact paragraphs); document https://www.dol.gov/index.php/newsroom/releases/osec/osec20261211-0

- [S3] Why getting a download right can mean starting over (2026-12-12) <https://github.com/astral-sh/uv/releases/tag/0.13.15>. release, JSON Pointer /body

- [S4] A Vite entry on the known exploited list (2026-12-12) <https://raw.githubusercontent.com/cisagov/kev-data/1f882a9b12d36d6d3d0d29e6b0a02ddba7b501cb/known_exploited_vulnerabilities.json>. commit, JSON Pointer /vulnerabilities/0

- [S5] Why asking a radio about its battery can make it look dead (2026-12-14) <https://github.com/meshtastic/firmware/commit/ca22ccb31a82adc0a566f3bddb49dd9388093d86>. merged, JSON Pointer /commit/message

- [S6] When a USB write only gets half the message across (2026-12-14) <https://github.com/esphome/esphome/releases/tag/2026.12.0b4>. prerelease, JSON Pointer /body

- [S7] The backlight wakes up. The screen does not. (2026-12-13) <https://github.com/meshtastic/firmware/commit/1f8948fa6335ab7eb4ed2db694b67d8df8d3a3af>. merged, JSON Pointer /commit/message

- [S8] Linux 7.4 reached rc7 (2026-12-13) <https://github.com/torvalds/linux/commit/0c2bc7e77f8a46125d6da37a048612fe7dd4be24>. commit, JSON Pointer /commit/message

- [S3] [Structured source](https://api.github.com/repos/astral-sh/uv/releases/tags/0.13.15), JSON Pointer /body

- [S5] [Structured source](https://api.github.com/repos/Meshtastic/firmware/commits/ca22ccb31a82adc0a566f3bddb49dd9388093d86), JSON Pointer /commit/message

- [S6] [Structured source](https://api.github.com/repos/esphome/esphome/releases/tags/2026.12.0b4), JSON Pointer /body

- [S7] [Structured source](https://api.github.com/repos/meshtastic/firmware/commits/1f8948fa6335ab7eb4ed2db694b67d8df8d3a3af), JSON Pointer /commit/message

- [S8] [Structured source](https://api.github.com/repos/torvalds/linux/commits/0c2bc7e77f8a46125d6da37a048612fe7dd4be24), JSON Pointer /commit/message
