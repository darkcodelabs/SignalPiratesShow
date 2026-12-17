# Episode 1: Decisions API, Imager Privilege Splits, and Operational Guardrails

2026-12-15

Published: 2026-12-17T02:39:34.039016+00:00. This is the actual publication timestamp, separate from the original edition date.

Historical reconstruction published late. The edition date labels the original source window, not an airing at 06:00. Original edition date: 2026-12-15.

How do runtime verification, defensive separation, and fast physical solvers change operational risk across autonomous and critical systems?

[Signal Pirates on YouTube](https://www.youtube.com/playlist?list=PLcsvcy4yXo-k)

[Watch the full episode](https://www.youtube.com/watch?v=JiZEz6-JBUg) | [Interactive chapters and sources](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/)

Skip intro: 00:20 (20 seconds). The fresh edition begins at this measured boundary.

## Chapters

- 0:00.000 to 0:20.000 | Intro | Intro | 

- 0:20.000 to 0:55.655 | Agenda | What are we breaking down today? | S1, S2, S3, S4, S5, S6, S7, S8

- 0:55.655 to 2:49.833 | Topic | Why does step ordering break conversational agent privacy? | S1

- 2:49.833 to 3:20.553 | Topic | Why did Raspberry Pi Imager kick root out of its interface? | S2

- 3:20.553 to 3:48.716 | Topic | How did attackers use an engine diagnostic updater to spread? | S3

- 3:48.716 to 5:02.494 | Topic | What does operational containment look like during a nuclear lab incident? | S4

- 5:02.494 to 6:39.614 | Topic | How does conversation paging stop model re-evaluations on Mac? | S5

- 6:39.614 to 8:39.534 | Topic | Can neural networks untangle power grid bottlenecks in milliseconds? | S6

- 8:39.534 to 10:51.954 | Topic | Can robot arms learn manipulation tasks without offline datasets? | S7

- 10:51.954 to 13:15.474 | Topic | What does a million real-world clinical AI scans teach us? | S8

- 13:15.474 to 13:35.554 | Watchlist | What are we keeping an eye on next? | S1, S2, S3, S4, S5, S6, S7, S8

## Subjects and agent context

### Why does step ordering break conversational agent privacy?

[Listen at 0:55.655](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/#t=55.655). Measured end: 2:49.833.

Evidence: S1

Idea: Propose an isolated test measuring whether rule-checking APIs catch out-of-order agent behaviors on synthetic conversation logs.

Agent prompt: Evaluate the synthetic dialogue records against specified sequence rules using strict boundary assertions, noting any ambiguous phrasing or uncertain compliance decisions without accessing external corporate systems.

- Ollive AI reported that its system built with OpenAI's Decisions API achieved 8% higher accuracy in a customer pilot comparing rule evaluations against the customer's internal baseline. [S1]

### Why did Raspberry Pi Imager kick root out of its interface?

[Listen at 2:49.833](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/#t=169.833). Measured end: 3:20.553.

Evidence: S2

Idea: Inspect desktop utility deployment profiles to verify that disk-writing operations isolate privileged tasks into dedicated helper binaries.

Agent prompt: Review local installer configurations and packaging scripts to determine if disk-writing helpers execute under unprivileged user contexts, highlighting any unverified permissions or missing boundary conditions.

- Raspberry Pi Imager 2.1.0 decouples privileged disk device input-output into a dedicated rpi-imager-writer helper process across Linux, Windows, and macOS. [S2]

### How did attackers use an engine diagnostic updater to spread?

[Listen at 3:20.553](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/#t=200.553). Measured end: 3:48.716.

Evidence: S3

Idea: Frame a defensive threat hypothesis auditing industrial diagnostic updater binaries and startup script registries against dated vendor notices.

Agent prompt: Query internal system inventories for versions and scheduled tasks matching the DEUTZ SerDia update tool, flagging matching file hashes or registry modifications while noting any gaps in endpoint visibility.

- Microsoft observed the updater for SerDia diagnostic software writing beacons and startup scripts to customer devices beginning in early December 2026. [S3]

### What does operational containment look like during a nuclear lab incident?

[Listen at 3:48.716](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/#t=228.716). Measured end: 5:02.494.

Evidence: S4

Idea: Establish clear operational criteria distinguishing precautionary service shutdowns from confirmed system compromises during critical infrastructure incidents.

Agent prompt: Draft an incident tracking checklist based on public agency notices that records operational downtime separate from confirmed data exfiltration, marking unresolved verification statuses clearly.

- UKAEA closed selected Microsoft services and suspended standard IT user access as a precautionary response to an ongoing cyber incident. [S4]

### How does conversation paging stop model re-evaluations on Mac?

[Listen at 5:02.494](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/#t=302.494). Measured end: 6:39.614.

Evidence: S5

Idea: Evaluate the memory and disk footprint tradeoffs of conversation paging mechanisms in local model inference workflows.

Agent prompt: Analyze local runtime storage limits and checkpoint expiration policies for MLX chat sessions, reporting disk retention thresholds and potential eviction risks based on available system resources.

- Ollama version 0.40.22 introduced an MLX conversation paging mechanism that bounds disk cache to 10% of the filesystem and expires inactive sessions after 24 hours. [S5]

### Can neural networks untangle power grid bottlenecks in milliseconds?

[Listen at 6:39.614](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/#t=399.614). Measured end: 8:39.534.

Evidence: S6

Idea: Test physics-informed differentiable solvers against synthetic grid topologies to evaluate millisecond power rerouting suggestions.

Agent prompt: Compare simulated transmission line overload metrics produced by neural power flow solvers against baseline linear programming results, recording discrepancies in physical constraint satisfaction.

- In synthetic transmission network tests with 29 phase-shifting transformers, CANOS-PST reduced total line overloads by 31% while executing orders of magnitude faster than conventional methods. [S6]

### Can robot arms learn manipulation tasks without offline datasets?

[Listen at 8:39.534](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/#t=519.534). Measured end: 10:51.954.

Evidence: S7

Idea: Benchmark concurrent gradient stepping during real-time human teleoperation to evaluate policy convergence times from uninitialized weights.

Agent prompt: Measure task completion percentages and cumulative human intervention time for mid-episode policy updates using a simulated bimanual environment, disclosing initial seed variations and baseline sample counts.

- Live imitation achieved 88% to 100% success on seven bimanual robot tasks within 17 to 40 minutes of system startup starting from randomly initialized weights. [S7]

### What does a million real-world clinical AI scans teach us?

[Listen at 10:51.954](https://signalpirates.com/episodes/2026-12-15-signal-pirates-rundown/#t=651.954). Measured end: 13:15.474.

Evidence: S8

Idea: Assess clinical workflow integration requirements when transitioning screening models from batch lab benchmarks to point-of-care clinic visits.

Agent prompt: Identify required clinical handoffs and nurse screening protocols for rapid on-site fundus image interpretation, documenting assumptions regarding patient referral adherence and infrastructure constraints.

- Google reported that partner clinics across India, Thailand, and Australia have conducted over one million diabetic retinopathy screenings using licensed research models. [S8]

## Facts

- Ollive AI reported that its system built with OpenAI's Decisions API achieved 8% higher accuracy in a customer pilot comparing rule evaluations against the customer's internal baseline. [S1]
- Raspberry Pi Imager 2.1.0 decouples privileged disk device input-output into a dedicated rpi-imager-writer helper process across Linux, Windows, and macOS. [S2]
- Microsoft observed the updater for SerDia diagnostic software writing beacons and startup scripts to customer devices beginning in early December 2026. [S3]
- UKAEA closed selected Microsoft services and suspended standard IT user access as a precautionary response to an ongoing cyber incident. [S4]
- Ollama version 0.40.22 introduced an MLX conversation paging mechanism that bounds disk cache to 10% of the filesystem and expires inactive sessions after 24 hours. [S5]
- In synthetic transmission network tests with 29 phase-shifting transformers, CANOS-PST reduced total line overloads by 31% while executing orders of magnitude faster than conventional methods. [S6]
- Live imitation achieved 88% to 100% success on seven bimanual robot tasks within 17 to 40 minutes of system startup starting from randomly initialized weights. [S7]
- Google reported that partner clinics across India, Thailand, and Australia have conducted over one million diabetic retinopathy screenings using licensed research models. [S8]

## Analysis

- Enforcing sequence-level regulatory checks across LLM agent dialogues prevents unredacted data leakage that cannot be remedied by post-hoc user identification. [S1]
- Isolating raw block device writing into an ephemeral privileged daemon preserves desktop accessibility layers while restricting attack surface on host operating systems. [S2]
- Software supply chain intrusions leveraging trusted vendor diagnostic updaters bypass typical edge defenses by executing script redelivery via established administrative channels. [S3]
- Instituting manual workarounds and precautionary network isolation during containment allows physical research facilities to remain safe while forensic assessments conclude. [S4]
- Disk paging for local model context windows alleviates repetitive compute overhead when juggling large multi-turn sessions across constrained system memory. [S5]
- Physics-constrained machine learning models offer millisecond grid topology adjustments, yet live deployment depends on coordinating heterogeneous substation controls beyond standalone PSTs. [S6]
- Applying policy parameter updates concurrently with human intervention bypasses lengthy offline data gathering pipelines for physical manipulation tasks. [S7]
- Real-world healthcare utility hinges on operationalizing immediate on-site reporting to support patient referral adherence rather than focusing purely on algorithmic classification accuracy. [S8]

## Actions

- Verify conversational compliance by validating order-of-operation constraints in synthetic agent interaction tests before exposing live customer databases. [S1]
- Test imaging workflows with the rpi-imager-writer helper to confirm elevated permissions are only prompted when starting a physical write. [S2]
- Inspect endpoint startup folders and group policy script directories for indicators associated with the DeutzUpdateTool diagnostic update path. [S3]
- Consult official UKAEA incident communication channels to confirm system availability status before relying on remote administrative portals. [S4]
- Review MLX cache parameters in Ollama configuration files to ensure conversation checkpoint paging matches local disk quotas. [S5]
- Perform offline simulations with synthetic grid datasets to assess whether automated switch configurations adhere to strict power flow physical limits. [S6]
- Evaluate live teleoperation learning loops on baseline robotic manipulation benchmarks to quantify wall-clock time saved versus offline pretraining. [S7]
- Audit clinical workflow handoffs to ensure point-of-care AI screening outputs route high-risk findings directly to specialist consultation queues. [S8]

## Open questions

- How reliably do rule-checking APIs generalize across unstructured, multi-speaker customer service transcripts with ambiguous intent?
- Will industrial software updaters adopt cryptographically signed payload verification standards to curtail persistent supply chain abuse?
- Can concurrent online robot policy updates remain stable when human corrections introduce noisy or conflicting trajectories?

## Topics

- Decisions API
- Raspberry Pi Imager
- SerDia Diagnostic Updater
- UKAEA Cyber Containment
- Ollama MLX Paging
- CANOS Grid Routing
- Live Imitation Policy
- Diabetic Retinopathy Screening

## Picks

- Formal CARE specifications paired with the Decisions API to enforce verifiable conversation sequencing in agent deployments. [S1]
- The rpi-imager-writer architecture for isolating low-level block storage writing outside primary UI runtime boundaries. [S2]
- Concurrent mid-episode weight deployment in live imitation to achieve physical bimanual policy mastery within minutes. [S7]

## Watchlist

- Adoption of zero-copy shared memory rings and privilege separation across developer disk flashing utilities. [S2]
- Vendor patch timelines and hunting telemetry for compromised diagnostic software update channels. [S3]
- Integration of differentiable AC power flow solvers into real-time transmission grid control rooms. [S6]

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

0:20.000 Carter: We've got eight things lined up. First is Ollive AI using OpenAI's Decisions API to flag when healthcare bots blab private IDs too early. Then Raspberry Pi Imager stripping root out of its main app, and Microsoft tracking an agentic campaign that hijacked DEUTZ engine updaters.

0:39.015 Abby: We've also got the UK Atomic Energy Authority's precautionary IT restrictions, Ollama's inactive chats, DeepMind's simulated grid routing, a robotics preprint about learning from live interventions, and Google's account of its eye-screening research.

0:55.655 Abby: In a healthcare call, reading out an insurance member ID before confirming who is on the line cannot be undone by verifying them two minutes later.

1:05.513 Carter: That sequence failure was the core of Ollive AI's recent demonstration. Mohit Goyal, their co-founder and CTO, framed it around liability: if an automated agent discloses protected records to the wrong person, the provider owns that exposure.

1:23.033 Abby: They are using their CARE specification alongside OpenAI's Decisions API, plugged into logging tools like Langfuse and Braintrust, to evaluate each conversation turn against regulatory limits and customer contracts.

1:37.673 Carter: In that demo, the system caught the disclosure at the fourth turn. Then a developer pulled that flag into Codex, patched the prompt to enforce caller verification first, and ran three simulated calls to confirm the fix held.

1:52.713 Abby: Goyal also reported a pilot where translating a client's internal checks into this setup yielded an eight percent improvement in evaluation accuracy over the client's existing baseline, surfacing several potential compliance violations.

2:07.433 Carter: Three simulated runs and a single pilot claim are still very narrow proof points for production liability, especially where conversational phrasing varies widely.

2:18.073 Abby: If a team wants to evaluate whether an API-based monitor reliably catches temporal order errors, a clean experiment would be to generate a benchmark of synthetic conversation transcripts with controlled step-order swaps, specifically placing sensitive disclosures before and after simulated credential checks.

2:37.513 Carter: If the rule evaluator misses out-of-order disclosures in those synthetic logs at anything above a zero percent tolerance, relying on it as a gate for compliance guarantees would be premature.

2:49.833 Carter: Raspberry Pi Imager no longer needs its whole interface to run as administrator. A helper handles the actual write to the card.

2:58.793 Abby: On Linux, Imager itself refuses to run as root from a file or folder another user could change. The helper has a separate timeout. It exits if no client connects within thirty seconds.

3:11.673 Carter: That gives me two things to check when a write fails: where I launched Imager from, and whether I reached the write step that starts the helper.

3:20.553 Abby: Field Effect first reported the campaign involving the SerDia diagnostic updater. Microsoft described initial beacons on December second and wider distribution on December third.

3:32.233 Carter: Which shop machines had the software in the first place? That's where I'd start.

3:37.276 Abby: I'd compare those machines' update histories with the dated indicators. The report describes theft across the campaign. It takes local evidence to say what happened on any one workstation.

3:48.716 Carter: The United Kingdom Atomic Energy Authority has cut user access to its IT systems and taken several Microsoft services offline following a cyber security incident that began last week.

4:02.494 Abby: UKAEA states that the incident is contained and that recovery work has been underway since Friday, December 11th, across its sites in Culham, South Yorkshire, West Burton, and Cumbria. Operational activities remain safe, with staff relying on non-IT procedures for in-person tasks while the full scope of the disruption is evaluated.

4:25.854 Carter: The authority emphasizes that cutting user access and closing cloud services were precautionary steps recommended by external guidance to protect systems during recovery. However, the precise nature of the compromise and the timeline for restoring access have not yet been disclosed.

4:45.054 Abby: For security teams managing critical infrastructure, this reinforces the need for predefined operational criteria that separate containment shutdowns from confirmed compromises, ensuring physical site safety can continue without dependency on enterprise IT.

5:02.494 Abby: Ollama's MLX runtime is doing virtual memory swap for conversation checkpoints now.

5:08.254 Carter: Wait, actual paging? So when I unload a model or restart the daemon, I don't have to sit there listening to my laptop fans scream while it re-ingests thirty thousand tokens of prompt history?

5:20.734 Abby: It writes the state to disk, expires it after twenty-four hours, and caps itself at ten percent of the filesystem while keeping at least five percent free.

5:30.174 Carter: Which sounds reasonable until you look three paragraphs down the release notes, where they added DeepSeek V4.1 Flash on Apple hardware. Multimodal MoE, one-million-token window, minimum three hundred gigs of VRAM. Recommending a five-hundred-and-twelve-gig Mac Studio.

5:50.574 Abby: Paging a deep context checkpoint from a three-hundred-gigabyte MoE onto an internal SSD would chew through flash write cycles faster than a torrent client.

6:00.494 Carter: I mean, fuck, at what context length does reading serialized cache off NVMe even beat just re-evaluating the prompt on unified memory? If I have a twenty-thousand-token buffer, sequential disk read plus deserialization might actually lose to MLX prompt processing.

6:19.534 Abby: That's measurable. Take a synthetic prompt, scale it from four thousand to a hundred thousand tokens on an M-series box, and record the crossover point where disk restore latency drops below re-compute time. If prompt re-eval stays faster past thirty thousand tokens, the paging defaults are burning NAND for nothing.

6:39.614 Carter: Seventeen billion dollars in U.S. grid congestion last year, and Europe burned nearly nine billion euros doing the exact same thing: paying expensive generators to throttle up on one side of a bottleneck and curtail clean power on the other, just because a transmission wire is running hot.

6:58.814 Abby: Because alternating current doesn't behave like packet routing. Power distributes according to the physics of the entire network at once. If an operator wants to steer juice onto empty neighboring lines using phase-shifting transformers or substation switches, traditional AC optimizers are two to three orders of magnitude too slow to search those combinatorial trees while the dispatch clock is ticking.

7:24.334 Carter: So DeepMind embedded a differentiable power flow solver directly inside a graph neural network. That yields CANOS-PST for phase angles and CANOS-Switch for substation topology. In realistic simulations, they spit out physically valid routing predictions in milliseconds instead of waiting on iterative solvers.

7:45.294 Abby: And against the synthetic ARPA-E competition grids, the performance holds: CANOS-PST cut line overloads by thirty-one percent, matching the accurate benchmark, while CANOS-Switch hit twenty-one percent, doubling the fast heuristic. But look at the seam. They trained them completely separately. One touches transformers, one flips switches. In an actual control room, you never adjust phase angles in a silo while another desk reroutes busbars.

8:15.454 Carter: Right, so that's the obvious experiment. Pull the public ARPA-E synthetic grid models, wire the differentiable flow solver into a unified action space, and test co-optimizing switch states and phase shifters on the same bottleneck. If joint search blows past the millisecond budget or gets trapped in unstable local minima, we'll know immediately why they kept them apart.

8:39.534 Abby: Forget collecting fifty demonstrations, saving them to disk, and running overnight batch training. A team just strapped an operator into a bimanual teleop rig, initialized a policy with purely random weights, and started updating parameters mid-trajectory.

8:55.774 Carter: Wait, mid-episode? The robot acts, the human intervenes, and the very next query pulls freshly stepped weights while the gripper is still moving?

9:05.614 Abby: Every single query gets the latest weights. They call it live imitation. Across nine real-world bimanual tasks, it reached eighty-eight to a hundred percent success on seven of them within seventeen to forty minutes from cold power-on.

9:21.314 Carter: Seventeen minutes from uninitialized silicon to reliable bimanual manipulation? That is offensively direct. We spend weeks curating offline demonstration datasets, and half the time the bottleneck was just the training pipeline taking a nap between rollouts.

9:38.754 Abby: On three of their four comparison tasks, it hit high success before the prior methods even finished offline pretraining to begin online learning. And when live imitation did go head-to-head on wall-clock time, it beat prior human-in-the-loop and RL setups by twelve to twenty-five percentage points.

9:57.234 Carter: What happens when you can't teleoperate smoothly enough to correct a bad move in real time?

10:03.074 Abby: That was their limit. On the two hardest tasks, human corrections were too tricky, so they had to use the live imitation data to seed residual reinforcement learning—still zero offline pretraining, but it took up to an hour to reach sixty-three to sixty-nine percent.

10:20.754 Carter: I want to benchmark this on our bimanual setup. Hook the leader arms up, run concurrent gradient steps from pure noise, and see where the stability boundary is. If the policy latency stays low enough that you don't feel the weight update shudder through the rig, there's no reason to ever train offline again.

10:40.514 Abby: If you don't tune that step size, you're not an expert demonstrator—you're just acting as a human shock absorber for gradient explosions.

10:48.914 Carter: I'll keep a thumb hovering over the e-stop.

10:51.954 Abby: Diabetic retinopathy puts over four hundred million people at risk of preventable, irreversible blindness, and more than half of them live in the Asia-Pacific region, where eye specialists are in critically short supply. Ten years after Google Research published their 2016 JAMA paper, their licensed model has crossed one million clinical screenings across India, Thailand, and Australia.

11:16.834 Carter: The 2016 benchmark showed a convolutional neural network trained on one hundred twenty-eight thousand images could detect referable diabetic retinopathy on par with fifty-four ophthalmologists across nearly twelve thousand validation scans. But that was in a controlled setting. Google noted in Nature Medicine that scaling through partners like Aravind Eye Care System and Rajavithi Hospital showed real-world usefulness hinges on partnerships, workflows, and trust.

11:48.194 Abby: Because the operational change happens right in the exam room. In these deployments, a nurse takes a fundus photograph and the software flags signs of disease during that same appointment rather than weeks later. Google notes that immediate referral could potentially result in better patient adherence, while letting specialists spend their time on patients who require treatment.

12:11.314 Carter: The administrative friction doesn't disappear just because the inference is fast, though. Dr. Paisan Ruamviboonsuk at Rajavithi Hospital noted that while primary teams across Thai regions now have hands-on experience, the next essential step for sustainability is integrating the screening tool directly into nationwide Hospital Information Systems. Without that, you risk fragmenting patient records.

12:38.354 Abby: If a health informatics team wants to assess whether a point-of-care screening pipeline is actually ready for deployment before putting it in front of patients, what is a safe way to test that?

12:49.794 Carter: They could run a simulated clinic workflow using public retinal image datasets paired with synthetic patient queues in a staging environment, measuring the end-to-end transit time from image capture to an automated referral alert in the sandbox electronic health record. If the simulation still requires primary staff to manually bridge disconnected systems, the clinical bottleneck hasn't actually been solved.

13:15.474 Carter: We're keeping an eye on whether industrial tool vendors start signing and isolating their update pipelines, and watching how fast local inference engines follow Ollama into bounded disk paging.

13:27.874 Abby: Remember that diagnostic updater showed why blind trust hurts. The notes are at Signal Pirates dot com. Talk soon.

## Sources

- [S1] Ollive AI keeps agents in check with the Decisions API and Codex (2026-12-14) <https://openai.com/business/customer-stories/ollive-ai-decisions-api/>. vendor_report, HTML paragraphs 1-21 (excluding navigation and footer)

- [S2] Raspberry Pi Imager v2.1.0 (2026-12-14) <https://github.com/raspberrypi/rpi-imager/releases/tag/v2.1.0>. release, JSON Pointer /body

- [S3] Agentic offensive framework used in software supply chain attack affecting hundreds | Microsoft Security Blog (2026-12-14) <https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/>. vendor_report, CSS p (retained affected-product and mitigation sentences)

- [S4] Temporary IT disruption: 15 December update | UKAEA Fusion Energy (2026-12-15) <https://www.ukaea.org/news/incident-update-15/>. agency_notice, CSS meta[name="description"], meta[property="og:description"], p (retained public-impact paragraphs); document https://www.ukaea.org/news/incident-update-15/

- [S5] https://github.com/ollama/ollama/releases/tag/v0.40.22 (2026-12-05) <https://github.com/ollama/ollama/releases/tag/v0.40.22>. release, JSON Pointer /body

- [S6] https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (2026-12-11) <https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/>. vendor_report, HTML paragraphs 1-16 (excluding navigation and footer)

- [S7] https://arxiv.org/abs/2612.16126v1 (2026-12-10) <https://arxiv.org/abs/2612.16126v1>. preprint, CSS blockquote.abstract

- [S8] https://research.google/blog/10-years-from-a-landmark-paper-to-one-million-ai-eye-screenings/ (2026-12-11) <https://research.google/blog/10-years-from-a-landmark-paper-to-one-million-ai-eye-screenings/>. vendor_report, HTML paragraphs 1-21 (excluding navigation and footer)

- [S2] [Structured source](https://api.github.com/repos/raspberrypi/rpi-imager/releases/tags/v2.1.0), JSON Pointer /body

- [S5] [Structured source](https://api.github.com/repos/ollama/ollama/releases/tags/v0.40.22), JSON Pointer /body
