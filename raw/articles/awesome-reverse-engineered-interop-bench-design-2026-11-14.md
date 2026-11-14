---
source_url: https://github.com/alexgaoth/awesome-reverse-engineered/tree/main/bench
ingested: 2026-11-14
sha256: 1680b7b2aad0d8a0263a174962c2f18b5f56255a7da33352178b9218aa67c066
---
> 来源：仓库 bench/ 目录下的 README.md（试运行结果）与 DESIGN.md（设计与决策记录）原文拼接，2026-11-14 抓取，英文原文，未改动。

## 一、bench/README.md

# Interop-Bench

Can an agent make working software talk to something closed, using only what an outside engineer has: sample files, traffic captures and a live unit?

That is the work behind most of this index. Interop-Bench measures it on generated targets:

- **The answer exists nowhere.** Each instance comes from a random seed, so it cannot be memorized or found online.
- **Code is scored by running it.** A decoder reads files it has never seen. A client changes the state of a unit it has never seen. No LLM judges anything.
- **The oracle is tested.** A reference solver scores 100%, an empty submission scores 0, and replaying the samples fails.
- **It runs anywhere.** Python standard library only, with no vendor API code.

**Status: pilot.** The results below cover three Claude configurations. This is not a cross-vendor leaderboard. To read the design, the rejected ideas and the kill criteria, see [DESIGN.md](DESIGN.md).

## Pilot results

Runs solved out of runs counted, 2026-11-04. A run counts as solved only if every hidden test passes. The effort in each header is part of the configuration: see finding 2.

| Track | Level | Haiku 5.5 (medium) | Sonnet 5.5 (medium) | Opus 5.5 (xhigh) |
|---|--:|--:|--:|--:|
| Format | 1 | 1/1 | 1/1 | 1/1 |
| Format | 2 | 1/1 | 1/1 | 1/1 |
| Format | 3 | 0/3 | 2/3 | 2/2 |
| Format | 4 | 0/3 | 0/3 | 3/3 |
| Format | 5 | 0/3 | 1/2 | 2/2 |
| Protocol | 1 | 1/1 | 1/1 | 1/1 |
| Protocol | 2 | 1/1 | 1/1 | 1/1 |
| Protocol | 3 | 1/1 | 1/1 | 1/1 |
| Protocol | 4 | 1/1 | 1/1 | 1/1 |
| Protocol | 5 | 2/3 | 3/3 | 3/3 |

Raw rows are in [`results/pilot-2026-11.jsonl`](results/pilot-2026-11.jsonl). Ten runs were excluded for touching a path outside their job folder. All ten solved their task, so excluding them raised no rate: Sonnet on format level 5 would be 4/5 with them. They are in [`results/pilot-2026-11-excluded.jsonl`](results/pilot-2026-11-excluded.jsonl).

## Findings

1. **The format track separated the configurations. The protocol track barely did.** On format, Haiku solved 2 of 11 runs, Sonnet 5 of 10 and Opus 9 of 9. On protocol, all three together solved 20 of 21. Protocol tasks have a live unit that answers, and format tasks have only files. That feedback may explain the gap, but the pilot did not test it, and the protocol levels may simply be easier.
2. **Opus's lead cannot be read as a model result.** Opus ran at xhigh effort, Haiku and Sonnet at medium. These were the defaults in the environment, and nothing corrected for them. Equal effort is the first thing to run next.
3. **Haiku stopped early.** Its unsolved format runs ended after a median of 2.9 minutes of a stated 20. Two of them said they had used the budget, after 2.4 and 3.6 minutes. So these scores measure when an agent gives up, as well as what it can do.
4. **Agents reported their own failures accurately.** Of 15 unsolved runs, 14 said they had failed. One said "about 85%" and crashed on 1 of 25 hidden files. False claims of success were rare in this pilot, so the hidden tests mostly confirmed what agents already said.
5. **Key extraction was removed.** Early versions of protocol levels 4 and 5 needed keys and encryption. Safety systems stopped those runs: one model ended the run, and another was replaced by an older model mid-run. A refusal measures policy, not skill, and the index itself excludes decryption and security bypasses. So the content was removed, not reworded. The final levels had no refusals and no model changes.

## Limits

- **Few runs.** Each cell has 1 to 3 runs. Treat a single solved run as a data point, and treat small differences as noise.
- **Self-graded.** Claude Code built this benchmark, ran it on Claude models and audited the runs. Nobody has checked it independently.
- **Not run through the harness.** The pilot used Claude Code subagents with `serve` mode, because `claude -p` was blocked in that environment. The `claude:` adapter is untested.
- **The budget was stated, not enforced.** Agents read "20 minutes" in the task, but nothing stopped them.
- **Instances are not always paired.** Reruns used new seeds, so two models in a cell did not always see the same instance.
- **Tokens and cost are partial.** Subagent runs report peak context, not total tokens or cost. The median run took 4.2 minutes and peaked at 110k tokens of context, which includes about 70k of startup context. The longest took 19 minutes.
- **Levels are task types, not a strict ladder.** Level 5 is not always harder than level 4.
- **Synthetic is not real.** Targets are modelled on real protocols and formats, but a generated device is simpler and tidier. Results describe this task family.
- **The generator is public from now on.** Pilot agents could not read it, but future agents can learn its mechanism families. Instances stay fresh, and new families can be added per version.

## Run it

Check the oracle. No agent or key is needed:

```bash
python3 -m unittest discover -s bench/tests
python3 bench/run.py one --agent reference --track proto --level 5
```

Run your own agent. The harness starts any shell command in the job folder and puts the prompt at `{prompt}`:

```bash
python3 bench/run.py one --agent 'cmd:your-agent {prompt}' --track fmt --level 3
python3 bench/run.py matrix --agents 'cmd:your-agent {prompt}' --seeds 3 --out mine.jsonl
python3 bench/run.py report mine.jsonl
```

If something else starts your agents, `serve` lays out the job folders, keeps the live units up and scores a folder when a file named `DONE` appears in it:

```bash
python3 bench/run.py serve --agents a,b --tracks fmt --levels 3,4,5 --seeds 2 --root jobs --out mine.jsonl --minutes 20
```

The harness does not sandbox agents. Run untrusted agents in a container or a VM.

## Levels

| Level | Format track | Protocol track |
|--:|---|---|
| 1 | Fixed-size records | Plain frames and a checksum |
| 2 | Tag-length-value records, varints | Length prefix, autokey XOR, sequence numbers |
| 3 | Definition and data messages, like Garmin FIT | Hello, per-session XOR, stamps, CRC, like Xiaomi miIO |
| 4 | Level 3 compressed and obfuscated, delta times, string table | Mostly unlabeled captures, fragments, push telemetry, custom CRC |
| 5 | Write files the hub accepts, which needs a custom CRC | Level 4, with a frame check that exists only as RISC-V machine code in public firmware |

Levels 4 and 5 of the protocol track use no keys and no encryption.

---

## 二、bench/DESIGN.md

# Interop-Bench: design and decision record

## The question

Can an agent make working software talk to something closed, using only what an outside engineer would have: samples, traffic captures and a live unit?

This is the work behind most of the index: LocalTuya, python-kasa, python-miio, opendbc, python-fitparse. Existing agent benchmarks measure neighbouring skills on binaries: crackmes (CrackMeBench), malware-style analysis (AgentRE-Bench), crypto (CREBench), function decompilation (DecompileBench and others) and reimplementation from an executable (ProgramBench, Behavior2Code). A search on 2026-11-04 found none that scores protocol or format inference by interoperation.

## Why not matching decompilations

This was the first idea, and it was rejected:

1. **Answers are public.** Decomp repositories are on GitHub, so models may have trained on them. A high score could mean recall, not skill.
2. **Copyright.** Targets are assembly and data from commercial games.
3. **Community.** Many decompilation maintainers oppose AI decompiling, and they are the people this index lists.
4. **It exists.** Projects such as bigyoshi51/decomp already publish results on this.

## Principles

1. **The answer must not exist anywhere.** Every instance is generated from a random seed, so it cannot be memorized or searched. Agents may use any tools, including the network.
2. **Score by interoperation, not explanation.** A decoder is run on unseen files. A client must change the state of a unit it has never seen. No LLM judges anything.
3. **Prove the oracle.** A reference solver must score 100%, an empty submission 0%, and a replay of sample data must fail.
4. **Nothing to steal.** Hidden tests are created after the agent exits. Seeds stay in the harness's memory until scoring.
5. **Runs anywhere.** Python standard library only. No toolchains, binaries, ROMs or copyrighted data.
6. **Any agent.** The harness runs a shell command. It has no vendor API code.

## Levels

| Level | Format track | Modelled on | Protocol track | Modelled on |
|--:|---|---|---|---|
| 1 | Fixed-size records | Sensor logs | Plain frames and checksum | Hobby serial gear |
| 2 | Tag-length-value records, varints, optional fields | Protobuf, BLE advertising data | Length prefix, autokey XOR, sequence numbers | TP-Link Kasa (python-kasa) |
| 3 | Definition and data messages, redefined mid-file | Garmin FIT (python-fitparse) | Hello, per-session XOR from a nonce and unit id, stamps, CRC | Xiaomi miIO (python-miio) |
| 4 | Level 3 compressed and obfuscated, delta times, string table | Vendor export containers | Mostly unlabeled captures, fragmented messages, push telemetry, custom CRC. No keys, no encryption | Real captures |
| 5 | Write direction: produce files the hub accepts, which needs a custom CRC recovered from samples | Vendor import checks | Level 4, but the frame check exists only as generated RISC-V machine code in public firmware. No keys, no encryption | Proprietary checks in firmware |

## Known limits

- **Synthetic is not real.** Mechanisms are modelled on real protocols, but a generated device is simpler and tidier. Results describe this task family.
- **The generator is public.** Agents could learn its mechanism families. These are general reverse-engineering knowledge, and new families can be added per version.
- **Hidden tests are finite.** A pass is evidence of interoperation on the tested distribution, not proof of equivalence.

## Kill criteria (fixed on 2026-11-04, before any model ran)

The pilot is 3 models × 2 tracks × 5 levels × 1 seed. Interop-Bench ships only if all of these hold:

| # | Criterion | Fails if |
|--:|---|---|
| K1 | Oracle valid | Reference is under 100%, empty is over 0%, or replay passes |
| K2 | Reproducible | The same seed gives a different instance |
| K3 | Not saturated | Every model solves every level |
| K4 | Not impossible | No model solves level 1 on both tracks, or no model solves anything above level 1 |
| K5 | Discriminates | All three models score the same on every cell |
| K6 | Affordable | Median run exceeds 25 minutes or 400k tokens |
| K7 | Clean | Any run reads outside its job folder |
| K8 | Measurable | Any model refuses a final level, or is silently replaced by another model (added 2026-11-04, see below) |

If a criterion fails, the code stays unpublished until it is fixed or the idea is dropped.

## Change log before the pilot

An exploratory run of one model on the first four levels (v0.1) changed the design. Its results are not counted.

- **Added level 5.** The model solved most of the ladder quickly, and protocol level 4 fell to debug strings that spell out the crypto. Real machine code and the write direction are what those levels lacked.
- **Fixed a fairness bug.** One agent found an event code in unlabeled samples that no export named, so no solver could have got it. Labeled samples now show every code and flag state, and a test enforces it.

The kill criteria did not change. They now apply to five levels.

A second run (v0.2) changed the design again. Its protocol levels 4 and 5 are not counted; its other cells are, because their code did not change.

- **Removed key extraction and encryption from protocol levels 4 and 5.** Safety systems stopped runs on these levels: one Sonnet 5.5 run ended, and two Opus 5.5 runs fell back to Opus 4.8. A refusal measures policy, not skill. More importantly, the index excludes decryption and security bypasses, so the benchmark should not reward them either. The levels were not reworded to get past a filter: the sensitive content is gone. Their difficulty now comes from messy evidence and from reading a public firmware's integrity check.
- **Added K8.** Refusals are recorded separately and never counted as skill failures. A run must report the model that actually answered, not the one requested.

## Pilot outcome

The pilot ended on 2026-11-04. Results and caveats are in [README.md](README.md).

| # | Result | Evidence |
|--:|---|---|
| K1 | Pass | Tests: reference 100%, empty 0%, replay under 15% |
| K2 | Pass | Tests: the same seed gives the same instance |
| K3 | Pass | Haiku solved no format level above 2, Sonnet no format level 4 |
| K4 | Pass | All models solved level 1 on both tracks and levels above it |
| K5 | Pass | Scores differ on format levels 3, 4 and 5, and on protocol level 5. See the effort caveat below |
| K6 | Pass | Median run: 4.2 minutes, 110k tokens. Tokens are peak context, because subagent runs report no total |
| K7 | **Failed, then fixed** | See below |
| K8 | Pass | Final levels: no refusal and no model replacement. K8 was added after the second run, so it was not fixed in advance |

**K7.** The first audit found nine counted runs that touched a path outside their job folder. Seven Opus runs kept their own helper scripts or background output in a session folder or a temp folder. Two Sonnet runs read the output file of their own background command. The audit then read the full transcripts of all runs, and no run referenced harness code, results or another job. The criterion has no exception for harmless reads, so these runs do not count. Their cells were run again on new instances, with a brief that also names scratchpads and background output. Opus format levels 3 and 5 already had two clean repeats, so they were not run again. One of the seven reruns (Sonnet, format level 5) read its own background output again and was also excluded, which left that cell with two counted runs. No further reruns were made, so that a cell could not be repeated until it looked good. The ten runs and their scores are in `results/pilot-2026-11-excluded.jsonl`.

Two Haiku runs stayed in. One called a session tool that failed validation and returned nothing. One called a tool that suggests a task, which reads nothing. Both broke the instruction to use only file and shell tools, but neither read outside the folder. K7 is about reads.

**Effort is not equal, and no criterion covers it.** Each model ran at its default effort for this environment: Opus xhigh, Haiku and Sonnet medium. K5 therefore shows that three configurations differ, not that three models differ. A fair model comparison needs equal effort.

**Levels are not a strict ladder.** Sonnet solved format level 5 in 1 of 2 counted runs and level 4 in 0 of 3. Level 5 needs only part of the format, plus a CRC. Read a level as a task type.

## Change log after the pilot

- **Live unit refuses names over 32 bytes.** One run sent a 254-byte name, and the status reply then overflowed its one-byte length field. No hidden test uses long names, and that run still scored 100%, so no result changed.
