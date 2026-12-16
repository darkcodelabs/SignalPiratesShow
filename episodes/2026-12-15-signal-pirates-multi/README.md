# A Phone Bot Checked Too Late. Who Uses the SerDia Updater?

2026-12-15

When did the phone bot check identity, and which machines need a SerDia inventory check?

[Signal Pirates on YouTube](https://www.youtube.com/playlist?list=PLcsvcy4yXo-k)

[Watch the full episode](https://www.youtube.com/watch?v=kWcme1kD-ok) | [Interactive chapters and sources](https://signalpirates.com/episodes/2026-12-15-signal-pirates-multi/)

Skip intro: 00:20 (20 seconds). The fresh edition begins at this measured boundary.

## Chapters

- 0:00.000 to 0:20.000 | Intro | Intro | 

- 0:20.000 to 0:34.623 | Agenda | The two stories today | S1, S2

- 0:34.623 to 1:36.119 | Topic | Did the identity check come before the disclosure? | S1

- 1:36.119 to 2:29.271 | Topic | Do we actually use the affected updater? | S2

- 2:29.271 to 2:42.024 | Watchlist | Where to find both sources | S1, S2

## Subjects and agent context

### Did the identity check come before the disclosure?

[Listen at 0:34.623](https://signalpirates.com/episodes/2026-12-15-signal-pirates-multi/#t=34.623). Measured end: 1:36.119.

Evidence: S1

Idea: Make ten pairs of fictional calls. Swap only the order of verification and disclosure. Count a false pass when the checker accepts the reversed call. This is a proposed experiment. [S1]

Agent prompt: Using S1, distinguish Ollive’s reported demo from the proposed order test. What does a false pass establish?

- In OpenAI’s December 14 customer story, Ollive flagged a demo call in which an agent shared a member ID before verifying the caller. Codex retrieved the relevant finding. After an identity check was added, the developer ran three simulated calls that passed. [S1]

### Do we actually use the affected updater?

[Listen at 1:36.119](https://signalpirates.com/episodes/2026-12-15-signal-pirates-multi/#t=96.119). Measured end: 2:29.271.

Evidence: S2

Idea: Check owned endpoint inventories for SerDia. Record known versions and update dates, compare them to dated vendor guidance, and mark missing facts as unknown. [S2]

Agent prompt: Using S2, separate what Microsoft observed from what an inventory of owned endpoints could establish. Which facts remain unknown?

- Microsoft reported on December 14 that a compromised SerDia diagnostic software updater delivered credential-stealing malware. Its investigation covered endpoints across hundreds of organizations. [S2]

## Facts

- In OpenAI’s December 14 customer story, Ollive flagged a demo call in which an agent shared a member ID before verifying the caller. Codex retrieved the relevant finding. After an identity check was added, the developer ran three simulated calls that passed. [S1]
- Microsoft reported on December 14 that a compromised SerDia diagnostic software updater delivered credential-stealing malware. Its investigation covered endpoints across hundreds of organizations. [S2]

## Analysis

- A log can contain both steps even when disclosure came first. The reported three calls do not tell us how the evaluator handles every reversed sequence. [S1]
- Microsoft’s report establishes why an inventory check is worthwhile. It does not establish that any particular listener uses the affected updater. [S2]

## Actions

- Make ten pairs of fictional calls. Swap only the order of verification and disclosure. Count a false pass when the checker accepts the reversed call. This is a proposed experiment. [S1]
- Check owned endpoint inventories for SerDia. Record known versions and update dates, compare them to dated vendor guidance, and mark missing facts as unknown. [S2]

## Open questions

- How often does the checker accept a fictional call with disclosure first? The episode proposes a test and reports no result. [S1]
- Which owned machines have SerDia, and which version and update dates can actually be verified? [S2]

## Topics

- Ollive AI
- SerDia

## Picks

- Make ten pairs of fictional calls. Swap only the order of verification and disclosure. Count a false pass when the checker accepts the reversed call. This is a proposed experiment. [S1]
- Check owned endpoint inventories for SerDia. Record known versions and update dates, compare them to dated vendor guidance, and mark missing facts as unknown. [S2]

## Watchlist

- Look for evidence beyond the three simulated calls reported in the demo. [S1]
- Keep the dated vendor guidance with the inventory result so it can be checked again. [S2]

## Prompts

- Academic: Which result could an independent team reproduce?
- Operational: Which dependencies and versions affect deployment?
- Strategic: What new evidence would change the longer-term conclusion?
- Tactical: What small, reversible check would test the practical claim?
- Adversarial: Which reported risks apply to the stated threat model?
- Defense: How could a defender verify that a control works?

## Reviewed transcript

0:00.000 DJ: Signal Pirates.

0:04.150 Host: Welcome to Signal Pirates. I'm Marcus. We pick through the day's tech stories and find something you can try for yourself.

0:11.308 Analyst: I'm Elena. Each story has its own chapter. Jump to the one you want, or stay for the rundown. Sources and build notes are at Signal Pirates dot com.

0:20.000 Host: First up, a phone bot that gave out a number too soon. Then, a busted software update.

0:26.290 Analyst: I want to see what the call log actually tells us. And on the update, there’s a pretty quick way to find out if the story even applies to you.

0:34.623 Host: OpenAI put out a customer story about Ollive on December fourteenth. There’s a demo call where the agent gives out a member ID before it checks who’s calling.

0:44.039 Analyst: Wait, go back. If I’m looking at the log, it still says they checked, right?

0:49.133 Host: It could. The question is when. In the demo, Ollive flagged the call. Codex pulled up the line where the number went out. A developer added an identity check, then tried three simulated calls. All three passed.

1:02.560 Analyst: Okay. I’d try one where the same two things happen the wrong way around. I don't need anybody’s real number for that.

1:09.998 Host: Yeah. Make up ten pairs. First call: check the caller, then give the fake number. Its twin has exactly the same lines in reverse order. Ask your checker the same question every time. Did we check first?

1:24.166 Analyst: If it passes the twin, that’s one it missed. That’s our proposed test, by the way. Those ten pairs aren’t the three calls in the demo. And finding it in a log won’t take that number back.

1:36.119 Analyst: The other thing I kept thinking about was this engine software. Microsoft reported on December fourteenth that a compromised updater for SerDia, a diagnostic tool for DEUTZ engines, delivered credential-stealing malware.

1:50.409 Host: Engine diagnostics? I’d have skimmed right past that. First thing I’d want to know is who around here even uses it.

1:57.056 Analyst: Exactly the question I’d ask. Microsoft says its investigation found affected endpoints across hundreds of organizations. That tells me how wide their investigation was. It doesn’t tell me whether a particular shop was hit.

2:11.060 Host: So I’d open the inventory for machines we own and look for SerDia. Write down what’s installed and when it last updated, if we know. Then compare that to the dated vendor guidance.

2:21.975 Analyst: And if nobody knows what’s on the service laptop, leave that as unknown. An empty spreadsheet cell isn’t much of an all-clear.

2:29.271 Host: I’d like to see more than those three calls. And I’d keep the vendor’s update notice with that inventory check so the next person knows what we compared.

2:36.632 Analyst: Visit Signal Pirates dot com for both sources and the chapter links. Talk soon.

## Sources

- [S1] Ollive AI keeps agents in check with the Decisions API and Codex (2026-12-14) <https://openai.com/business/customer-stories/ollive-ai-decisions-api>

- [S2] Agentic offensive framework used in software supply chain attack affecting hundreds (2026-12-14) <https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/>
