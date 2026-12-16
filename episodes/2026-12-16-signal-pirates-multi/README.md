Recording withdrawn by the owner. A replacement recording is in preparation.

# Episode 2: Tracking Targets, Mineral Sensors, and Agent Workflows

2026-12-16

How do recent developments in mineral track detection, agentic video segmentation, enterprise agent adoption, and local runtime updates reshape technical workflows?

[Signal Pirates on YouTube](https://www.youtube.com/playlist?list=PLcsvcy4yXo-k)

[Watch the full episode](/) | [Interactive chapters and sources](https://signalpirates.com/episodes/2026-12-16-signal-pirates-multi/)

Skip intro: 00:20 (20 seconds). The fresh edition begins at this measured boundary.

## Chapters

- 0:00.000 to 0:20.000 | Intro | Intro | 

- 0:20.000 to 1:02.892 | Agenda | What's on the bench today? | S1, S2, S3, S4

- 1:02.892 to 2:06.510 | Topic | Can natural crystals underground spot dark matter from blazars? | S1

- 2:06.510 to 3:04.008 | Topic | Can a video model fix its own tracking mistakes as it watches? | S2

- 3:04.008 to 4:06.349 | Topic | Why is the corporate gap in agent token usage getting so wide? | S3

- 4:06.349 to 4:48.042 | Topic | What actually changed under the hood in Ollama 0.40.21? | S4

- 4:48.042 to 5:06.669 | Watchlist | Where are we keeping our eyes next? | S1, S2, S3, S4

## Subjects and agent context

### Can natural crystals underground spot dark matter from blazars?

[Listen at 1:02.892](https://signalpirates.com/episodes/2026-12-16-signal-pirates-multi/#t=62.892). Measured end: 2:06.510.

Evidence: S1

Idea: Model blazar-boosted particle spectra in paleomaterials as a candidate theoretical probe rather than a deployed sensor system.

Agent prompt: Summarize the paleodetector methodology for blazar-boosted dark matter in arXiv:2612.16850v1. Explicitly identify model assumptions, simulation bounds, and uncertainties in track-length spectra. Do not assume or request access to unpublished laboratory data.

- The research by Fei-Fei Li and coauthors calculates blazar-boosted dark matter fluxes from BL Lacertae and TXS 0506+056 using olivine target simulations. [S1]

- Simulations in the paper indicate paleodetectors could improve sensitivity to dark matter-proton scattering cross sections by one to five orders of magnitude over PandaX-4T limits. [S1]

### Can a video model fix its own tracking mistakes as it watches?

[Listen at 2:06.510](https://signalpirates.com/episodes/2026-12-16-signal-pirates-multi/#t=126.51). Measured end: 3:04.008.

Evidence: S2

Idea: Introduce an inspect-and-reconsider memory loop to video tracking agents to prevent early assignment errors from persisting across frames.

Agent prompt: Analyze the ReSight framework from arXiv:2612.25148v1. Detail the specific tool primitives available to the agent during video tracking, the constraints on rewriting past frames, and the reported benchmark metrics on ReasonVOS and MeViS. Note areas of empirical uncertainty without assuming access to external codebases.

- ReSight achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS without task-specific training. [S2]

- In a controlled ReasonVOS study with Qwen3-VL-8B, allowing the agent to intervene after initial selection provided a 7.5 percentage point J&F gain over open-loop propagation. [S2]

### Why is the corporate gap in agent token usage getting so wide?

[Listen at 3:04.008](https://signalpirates.com/episodes/2026-12-16-signal-pirates-multi/#t=184.008). Measured end: 4:06.349.

Evidence: S3

Idea: Audit internal multi-agent workflows against governance boundaries before expanding autonomous tool access.

Agent prompt: Extract the enterprise AI adoption metrics reported by OpenAI in their December 2026 report, specifically the definition of frontier firms versus typical firms and token shares from agentic products. List the cited corporate case examples alongside documented methodology updates and limitations.

- OpenAI reported that agentic products accounted for 76% of enterprise output tokens in late November 2026, up from 38% six months earlier. [S3]

- Frontier firms in the top decile generated 8.1 times more output tokens per active user than median typical firms in November 2026. [S3]

### What actually changed under the hood in Ollama 0.40.21?

[Listen at 4:06.349](https://signalpirates.com/episodes/2026-12-16-signal-pirates-multi/#t=246.349). Measured end: 4:48.042.

Evidence: S4

Idea: Conduct an isolated runtime verification of Ollama v0.40.21 and Qwen4-35B-A3B prior to production deployment.

Agent prompt: List the explicit changelog modifications in Ollama v0.40.21, including CUDA architecture presets, backend dependency bumps, and documentation changes. State what is confirmed in the release note and what runtime behavior remains unverified.

- Ollama version 0.40.21 added support for Qwen4-35B-A3B, bumped llama.cpp to b12973, and added sm120 support for CUDA on Windows on Arm. [S4]

## Facts

- The research by Fei-Fei Li and coauthors calculates blazar-boosted dark matter fluxes from BL Lacertae and TXS 0506+056 using olivine target simulations. [S1]
- Simulations in the paper indicate paleodetectors could improve sensitivity to dark matter-proton scattering cross sections by one to five orders of magnitude over PandaX-4T limits. [S1]
- ReSight achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS without task-specific training. [S2]
- In a controlled ReasonVOS study with Qwen3-VL-8B, allowing the agent to intervene after initial selection provided a 7.5 percentage point J&F gain over open-loop propagation. [S2]
- OpenAI reported that agentic products accounted for 76% of enterprise output tokens in late November 2026, up from 38% six months earlier. [S3]
- Frontier firms in the top decile generated 8.1 times more output tokens per active user than median typical firms in November 2026. [S3]
- Ollama version 0.40.21 added support for Qwen4-35B-A3B, bumped llama.cpp to b12973, and added sm120 support for CUDA on Windows on Arm. [S4]

## Analysis

- Paleodetector research remains an exploratory simulation framework; observational sensitivity gains depend heavily on background suppression models holding true in ancient mineral samples. [S1]
- ReSight's results indicate that maintaining explicit written memory and delaying final segmentation decisions significantly mitigates compounding tracking drift in multimodal systems. [S2]
- The enterprise token gap highlights diverging operational patterns, though high token volume in agentic tools does not automatically ensure proportional productivity gains across non-technical roles. [S3]
- Ollama's update shows steady expansion into specialized architectures like Windows on Arm while keeping pace with upstream llama.cpp engine refactors. [S4]

## Actions

- Evaluate mineral track simulation models strictly as candidate literature hypotheses rather than confirmed physical detections. [S1]
- Test agentic reconsider loops and editable scratchpads on long-horizon visual perception tasks where target ambiguity changes over time. [S2]
- Establish explicit governance boundaries and human approval checkpoints before provisioning multi-agent systems with write permissions. [S3]
- Run Ollama v0.40.21 in an isolated staging environment to validate hardware compatibility and API schema updates before fleet rollout. [S4]

## Open questions

- How reliably can ancient olivine samples be extracted and analyzed without introducing background track contamination?
- What is the latency and compute overhead of multi-turn agent reconsider loops when scaling to high-framerate real-time video?
- Will enterprise agent usage translate into verifiable cost savings or deliver diminishing returns as token counts climb?
- How does Qwen4-35B-A3B inference speed and memory footprint compare against existing 30B-class models on local developer workstations?

## Topics

- Qwen4-35B-A3B
- Codex
- Paleodetectors
- Referring Video Object Segmentation
- Agentic Workflows

## Picks

- The ReSight paper for demonstrating how tool-based self-correction can improve computer vision tasks without retraining foundation models. [S2]
- Ollama v0.40.21 for continuing to lower the barrier for running newly published model architectures locally. [S4]

## Watchlist

- Long-term tracking benchmarks testing whether agentic memory systems remain robust over multi-hour video streams. [S2]
- Enterprise security and governance standards addressing autonomous agentic execution in software repositories and enterprise databases. [S3]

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

0:20.000 Carter: Twenty seconds in, here's our run. We start with ancient olivine crystals tracking blazar-boosted dark matter, then ReSight giving video models a way to change their minds on an object, OpenAI's telemetry showing top firms pulling away on agent tokens, and the Ollama 0.40.21 release.

0:40.859 Abby: The fun parts here are seeing whether natural minerals beat huge cryotanks in theoretical bounds, whether a video tracker actually benefits from keeping written notes as frames roll by, how companies like Asana and BNY are really burning tokens, and what changed under the hood for local Ollama rigs so you can test if it breaks your workflow.

1:02.892 Carter: A new paper by Fei-Fei Li and coauthors looks at paleodetectors, specifically natural olivine rocks buried underground, to see if they recorded blazar-boosted dark matter over millions of years.

1:16.255 Abby: They modeled jets from blazars like BL Lacertae and TXS 0506+056, calculating flux with both elastic and deep-inelastic scattering. Because those boosted particles would hit with massive kinetic energy, their simulations show distinct long damage tracks in the mineral lattice where typical background noise drops off.

1:38.389 Carter: Their simulation numbers claim sensitivity to dark matter-proton scattering could jump by one to five orders of magnitude past PandaX-4T limits.

1:48.536 Abby: Keep in mind this is theoretical modeling rather than an excavated rock in hand. If you work with particle simulations, a concrete exercise you can try right now is pulling their track-length spectrum assumptions and checking how electronic stopping shifts across different mineral lattice densities.

2:06.510 Carter: Next up is ReSight. Instead of locking in an object mask on frame one and blindly propagating it, they gave a multimodal model tools to inspect frames, edit masks, and write editable notes about uncertainty.

2:21.089 Abby: It lets the model mark a target as absent or plan a future check. But here is the catch: it cannot rewrite past frames it already emitted. It only steers subsequent frames.

2:33.256 Carter: Wait, go back. If I'm looking at the log, it still says they checked, right?

2:38.789 Abby: Yeah, it records the inspection timestamp in memory, but the log cannot undo the bad masks already rendered. Even with that limitation, on ReasonVOS that reconsider loop gave an absolute 7.5 percentage point gain over sticking with the first pick. If you build video pipelines, try giving your tracking prompt a small rolling scratchpad to log target confidence before committing downstream labels.

3:04.008 Carter: OpenAI put out numbers on enterprise adoption showing the top ten percent of companies generate 8.1 times more output tokens per user than median firms as of November 2026.

3:16.803 Abby: They say 76 percent of enterprise output tokens now come from agentic products like Codex, ChatGPT Work, and Dots. In engineering, Asana reported using parallel Codex agents to finish a test migration in two weeks that was originally slated for five years.

3:35.069 Carter: Wait, a vendor report showing token spikes does not mean business value jumped by the same multiple.

3:41.673 Abby: Spot on. Token volume is just meter consumption. BNY reported cutting contract review time by 75 percent across 3,000 vendor agreements, but that relied on explicit policy boundaries. If your team wants to expand agent tooling, an immediate practical check is establishing human approval checkpoints on any service that writes code or signs off on documents.

4:06.349 Carter: Ollama tagged v0.40.21. The marquee headline is model support for Alibaba's Qwen4-35B-A3B.

4:16.876 Abby: Under the hood, they bumped llama.cpp to build b12973, added sm120 CUDA presets for Windows on Arm, and added documentation for the licenses field in the show API.

4:30.781 Carter: So this is steady maintenance rather than a breaking architectural overhaul.

4:35.800 Abby: Exactly. A safe operational test before updating developer rigs is spinning up the new build in an isolated container and hitting the show API to verify your model pull behavior and memory footprints.

4:48.042 Carter: Checking our radar, defense and strategic threat feeds provided no eligible public items this cycle, so we're keeping those bins open until concrete reports show up.

4:58.269 Abby: We'll see if those agent scratchpads hold up when longer videos test memory limits. The notes are at Signal Pirates dot com. Talk soon.

## Sources

- [S1] Fei-Fei Li and coauthors: Probing Blazar-Boosted Dark Matter with Paleodetectors (2026-12-10) <https://arxiv.org/abs/2612.16850v1>

- [S2] ReSight: Agentic Tracking for Referring Video Object Segmentation (2026-12-15) <https://arxiv.org/abs/2612.25148v1>

- [S3] AI use is accelerating. So is the gap between companies. (2026-12-15) <https://openai.com/index/enterprise-ai-in-2027>

- [S4] Ollama v0.40.21 (2026-12-04) <https://github.com/ollama/ollama/releases/tag/v0.40.21>
