# Experiments and evidence reference

ICCIT 2026 paper #2056 · *Islands of Reach* · Source `2056.pdf`, Sections IV–VII, Figures 3–5, and Tables II–III.

For every result recall the **condition**, **denominator**, **timing endpoints**, and **scope**. The tables below are for retrieval and Q&A. The live talk can stay with the headline values on the slides.

| Contribution on slide 6 | Implementation to explain | What the experiments establish |
| --- | --- | --- |
| Byte-preserving admission | Shared checks and retention of the accepted envelope. | Decoder tests measure wire-format agreement. Admission-load tests measure rejection, retries, and local valid writes. |
| Caller-initiated synchronization | Receiver opens an outbound connection to retrieve missing records. | Slide 11’s blocked-inbound test compares periodic pull with a minimal push-only inbox under that setting. |
| Quota-controlled validating relay | Dual-homed application relay with independent admission at the destination. | Slides 9–10 measure a controlled alternative path after route withdrawal. The bridge impairment tests measure delivery under six settings. |
| Controlled experimental evaluation | Single-host Docker topology and benchmark harnesses. | The separate workload and network experiments characterize specific operating conditions, outcomes, and costs. |

## Find the evidence behind each figure and table

| Submitted paper | What to learn from it | Where it appears in the final deck |
| --- | --- | --- |
| Fig. 1 · Architecture and reachability | The L0–L4 regimes, HTTP and gRPC paths, both bridge uplinks, and the separate audit flow. | Slides 4 and 7. |
| Fig. 2 · Admission | Which checks precede commit, stage 13 at the origin, and what gets stored, signed, or queued. | Slide 8 and backup slide 22. |
| Fig. 3 · Route-cut topology | Three internal networks and four application nodes. Understand the route before and after withdrawing the shared exchange. | Slide 9. |
| Fig. 4 · Scaling | The eight-node hop series and the four-node drain-interval sweep are separate runs. Each measures application delivery. | Slide 12 and backup slide 20. |
| Fig. 5a · Route regimes | Separate timings for certificate, community, and post propagation plus end-to-end chain span. | Slide 10 and backup slide 16. |
| Fig. 5b · Network emulation | The same 10/10 count across all six settings coexists with much slower recovery under intermittent loss. | Slide 12, backup slide 19, and §2 below. |
| Table I · Audit | Admission evidence, log growth, conflicting heads, and refusal are different assurance questions. | Slides 7–8 and backup slide 17. |
| Table II · Admission under load | Rejected or idempotent inputs and valid writes exercise different paths. Throughput and tail latency change with concurrency. | Slide 12, backup slide 21, and §5 below. |
| Table IIIa · Object size | The Mastodon sample measures serialized representations, including gzip and raw non-text bytes. | Backup slide 18. |
| Table IIIb · Asymmetric reachability | Periodic pull with blocked inbound and the separate listener-disabled run have different timing anchors. | Slide 11 and backup slide 18. |
| Table IIIc · Shaped comparison | Both delivered 20/20. Compare interface traffic, and explain the different latency endpoints. | Slide 11 and backup slide 18. |

Source page references use PDF page numbers. Figures 1–3 are on page 2, Table I is on page 3, Figures 4–5 and Table II are on page 4, and Table III is on page 5. [Submitted paper](../../output/pdf/2056.pdf)

## Numbers to know cold

| Question | Defensible answer |
| --- | --- |
| Did the bridge preserve delivery after the route cut? | **20/20 chains** on the intact exchange and **20/20 fresh chains** after the cut. Median **post** latency was **0.735 s** versus **1.732 s**. The direct exchange was withdrawn once on a single-host testbed. |
| What happened under bridge impairments? | **10/10 posts** in each of **six conditions**, including the unshaped control. The intermittent-loss case had a **18.595 s** median. |
| What happened with inbound federation blocked? | Jagoo Bahee periodic pull **10/10**, about **1.046 s** median. Minimal push-only inbox **0/10** within its retry budget. Shaping was disabled. |
| What happened on the shaped comparison link? | **20/20 each**. Sender-interface traffic **1,846.4 B/post** for Jagoo Bahee and **1,278.3 B/post** for the minimal inbox. Latency measurements terminate at different endpoints. |
| What changed as the path or workload grew? | Eight-node chain, **50/50** at every hop and **2.368 s** median at hop seven at a 500 ms drain interval. Local valid-write throughput fell from **29 to 6 requests/s** as concurrency increased from 1 to 32. |
| What did differential testing show? | TypeScript, Rust, and Python matched **16** canonical vectors and agreed on **20,000** seeded wire-format cases. |

## Testbed and measurement conventions

- The work used one physical x86-64 Linux host with an Intel i5-8265U, eight logical CPUs, and 19.38 GiB RAM. Containers used Node 20 Alpine, MongoDB 7, and Redis 7. Shared host resources matter when interpreting the results.
- The route-cut, impairment, stress, and scaling experiments ran without steady-state pull. Differential validation, the automated route-cut validation test, and the ActivityPub and blocked-inbound runs used the later configuration with steady-state pull, bounded gRPC cancellation, and audit-service author-signature verification. Keep the automated validation run separate from the timed route-cut experiment.
- **Post propagation latency** in the route-cut experiment is destination `received_at_ms` minus source `received_at_ms` for the post. **Chain duration** is measured from source certificate insertion to destination post insertion. The containers used the same host clock, and these times come from stored timestamps.
- **Confidence interval** here means the reported 95% within-run percentile bootstrap interval for a median using 10,000 resamples. The sampled observations come from a single run per route condition. The intervals give within-run uncertainty. They give no estimate of across-host variation or of how results would vary across repeated independent route cuts.

## 1. Route withdrawal and validation

Four application nodes used three internal Docker networks. A1 and A2 were on island A, B1 was on island B, and the bridge attached to both. The third network acted as the shared exchange. The testbed had separate MongoDB instances by island and two Redis caches. Use Figure 3 and slide 9 to explain the topology.

For the measured experiment, the team sent **20 fresh dependency chains** on the intact exchange, withdrew the direct links **once**, and sent **20 fresh chains** on the same running stack. Each chain used a fresh identity and community. All certificate, community, and post records reached island B in both conditions.

| Measured interval | Exchange intact median | Via bridge median |
| --- | ---: | ---: |
| Certificate propagation | 581 ms | 1,375 ms |
| Community propagation | 710 ms | 1,707 ms |
| Post propagation | 735 ms | 1,732 ms |
| Certificate-to-post chain span | 1,105 ms | 2,013 ms |

Post median intervals were **507–913 ms** intact and **1,482–1,841 ms** bridged. Post interquartile ranges were **436 ms** and **446 ms**, and sample standard deviations were **260 ms** and **298 ms**, respectively. The observed difference in medians was **997 ms**. Both phases used the same host and the intact phase always ran first. This leaves host-load drift as a possible contributor to the difference. A matched multi-host evaluation with repeated cuts and counterbalanced runs would help separate these effects. Treat that as a proposed follow-up.

The **automated route-cut validation** passed 22 checks in 39.91 seconds. It checked bridge sockets for both uplink addresses, removed the exchange links, verified DNS isolation between A1 and B1, confirmed the destination lacked the new post, and checked arrival, relay counters, reserved capacity, and uplink failover and recovery. **39.91 seconds is the validation run duration.** The median propagation times come from the separate 20-chain measurements. [Submitted paper, §§IV and V-A, Figs. 3 and 5a](../../output/pdf/2056.pdf#page=4)

## 2. Bridge impairment scenarios

The experiment shaped bridge federation traffic on TCP port 8444. Database traffic stayed unshaped. Each condition used ten posts, and each delivered **10/10**.

| Condition | Median delivery latency |
| --- | ---: |
| Unshaped control | 1.154 s |
| 150 ± 50 ms added egress delay | 1.202 s |
| 5% loss and 50 ± 15 ms delay | 1.210 s |
| 10% loss and 75 ± 25 ms delay | 1.377 s |
| 128 kbit/s cap, 50 ± 10 ms delay, 2% loss | 1.335 s |
| Intermittent full loss on the island B uplink | 18.595 s |

In the intermittent-loss case, all ten posts were queued while the uplink dropped every packet. After queuing, the first eight-second full-loss hold was followed by an eight-second recovery window, and the cycle was repeated twice. The 95% interval for the median was **16.841–20.071 s**. Delivery through temporary recovery windows is the finding. The test used a surviving route that became usable again. [Submitted paper, §V-A, Fig. 5b](../../output/pdf/2056.pdf#page=4)

## 3. Three comparisons to keep separate

### A. Shaped-link delivery against a minimal ActivityPub inbox

Two Jagoo Bahee nodes were compared with two minimal Node.js HTTP-inbox peers. The latter implement gzip, Ed25519 HTTP Signatures, and push retries and receive verified posts in memory. Each tested system ran with a shaped WAN of **128 kbit/s**, **5% packet loss**, and **75 ± 15 ms added delay per direction**.

| System | Delivered | Median | Timing endpoints | Sender-interface traffic |
| --- | ---: | ---: | --- | ---: |
| Jagoo Bahee | 20/20 | 520.5 ms | Source database insertion to destination database insertion | 1,846.4 B/post |
| Minimal inbox | 20/20 | 154.5 ms | Sender routine before compression and signing to verified in-memory receipt | 1,278.3 B/post |

Both delivered every tested post. Jagoo Bahee used more sender-interface bytes in this setup. The timer endpoints and implementations differ, so a protocol-level speed ranking needs a comparison with matched work and persistence. Interface bytes include framing and can include background and synchronization traffic. Application container snapshots were **88–92 MiB** for Jagoo Bahee and **9–14 MiB** for the inbox. The latency intervals reported for the medians were **394–586 ms** and **145–161 ms**, respectively.

### B. Blocked inbound and outbound-only listener tests

With WAN shaping **disabled** and inbound federation blocked at the receiving nodes, Jagoo Bahee’s periodic pull delivered **10/10** with a median of **1,045.5 ms** and a reported interval of **0.469–1.509 s**. The minimal push-only inbox delivered **0/10** within its retry budget, so there is no median delivery latency for that row. An outbound session to a known reachable sender is the enabling condition.

In a **separate** configuration with the node’s gRPC listener disabled, it backfilled **10/10 existing posts** with a median of **4,957 ms from startup** and pushed **10/10 new posts** with a median of **340.5 ms**. The 4,957 ms startup measurement and 1,045.5 ms periodic-pull result describe different tests. [Submitted paper, §V-C, Table IIIb–c](../../output/pdf/2056.pdf#page=5)

### C. Serialized object size sample from Mastodon

The team separately created **40 synthetic public posts** in local Mastodon **4.7.6**. It retrieved the `Create` activities from the outbox, restored `@context` from each corresponding standalone `Note`, measured compact JSON and gzip, and subtracted authored UTF-8 text bytes to obtain the non-text figure.

| Object representation | Raw object | Raw non-text bytes | Gzip object |
| --- | ---: | ---: | ---: |
| Local Mastodon, medians of 40 | 3,385 B | 3,148 B | 811.5 B |
| Jagoo Bahee check-in example | 155 B | 155 B | — |
| Jagoo Bahee broadcast example | 243 B | 177 B | — |
| Jagoo Bahee forum-post example | 220 B | 206 B | — |

The examples carry different fields from the Mastodon activities. Say **object size** for this sample and **sender-interface traffic** for experiment A. The pipeline measured for the delivery comparison is the minimal inbox. [Submitted paper, §V-C, Table IIIa](../../output/pdf/2056.pdf#page=5)

## 4. Hop scaling and outbox scheduling

- The eight-node chain delivered **50/50** at every hop with a **500 ms** drain interval. The hop-seven median was **2.368 s**, with 95% CI **2.332–2.469 s** and p95 **2.893 s**. The fitted increase was approximately **335 ms per hop** in this configuration.
- A four-node sweep used 50 posts per setting. At **250**, **500**, **1,000**, and **2,000 ms** drain intervals, hop-three medians were **0.707**, **1.067**, **2.365**, and **5.035 s**. Dividing hop-three medians by three, the fitted per-hop latency increased by **0.843 ms per millisecond of drain interval**. The repeated 500 ms control rose **10.9%** during the sweep. The result depends on scheduling, validation, and the testbed. A fitted per-hop slope describes the setup rather than a propagation constant.
- A separate 200-envelope run at a 1,000 ms drain interval had a **4.125 s** hop-seven median and **6.115 s** p99. Logical databases in the scaling runs shared one MongoDB process. [Submitted paper, §V-B, Fig. 4](../../output/pdf/2056.pdf#page=4)

## 5. Admission stress and resource limits

| Scenario | Observation |
| --- | --- |
| Default HTTP limit, concurrency 16 | 2,709 of 3,000 invalid requests rate-limited. Batch rate 1,347 req/s, median 6.01 ms. |
| Raised HTTP limit | 2,593 of 3,000 rejected for bad signatures. Batch rate 293 req/s, median 55.31 ms. |
| Malformed protobuf | 3,000 HTTP 400 responses and zero HTTP 500 errors, 2,383 req/s. |
| Exact duplicate | Existing receipts returned for all 1,000 duplicates, 159 req/s. |
| Non-idempotent nonce reuse | All 1,000 replay probes rejected with HTTP 409, 134 req/s. |
| Five-peer gRPC test | 500 rejected frames, including 407 bad-signature errors. Over-quota rounds blocked two peers, made 15 peer-state writes, and accepted no envelopes. |
| Single-node valid writes | All 200 posts per concurrency setting reached the local projection. At concurrency 1 versus 32, throughput fell 29 → 6 req/s, median latency rose 32.06 ms → 4.192 s, and p95 rose 49.41 ms → 12.587 s. |

The MongoDB profiler recorded zero writes during the five HTTP rejection or retry batches. The separate gRPC over-quota case recorded peer-state writes. Valid-write application container snapshots rose from 87 MiB idle to 108–181 MiB after batches. These are sampled resource measurements and local admission results. The work leaves open peak resident memory, disk growth, specific per-stage bottlenecks, sustained resource exhaustion, and independent-host performance. [Submitted paper, §V-B, Table II, and §VI](../../output/pdf/2056.pdf#page=5)

Know the trend from all four valid-write settings. Units are requests per second, milliseconds for latency, and MiB for the sampled node memory. The measurement endpoints and workload are local admission, with 200 posts per setting.

| Concurrency | Throughput | Median latency | p95 latency | Node memory |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 29 | 32.06 | 49.41 | 108 |
| 4 | 27 | 104.33 | 352.60 | 133 |
| 16 | 9 | 1,300.69 | 4,132.36 | 175 |
| 32 | 6 | 4,192.33 | 12,586.59 | 181 |

Context for resource questions. In the eight-node chain, each application container used 77–111 MiB and the maximum sampled CPU was 21.18%. The shared MongoDB and Redis containers used 184 MiB and 9 MiB. Active route-cut nodes used 105–151 MiB in the reported samples. A capacity estimate for deployment would require independent-host and peak measurements. [Submitted paper, §V-B and Table II](../../output/pdf/2056.pdf#page=5)

## 6. Decoder agreement

The three language implementations produced identical bytes for **16 reference vectors**. In **10,000 generated wire-format cases** they agreed on canonical bytes, content IDs, and round-trip behavior. In **10,000 mutated inputs** across 16 mutation classes, they jointly rejected **9,455** and identically decoded **545**. The total is **20,000 seeded cases**. A mutation can still produce an accepted representation. The result covers observed wire-format agreement across the corpus. [Submitted paper, §V-A](../../output/pdf/2056.pdf#page=4)

## Trace each experiment to the repo

Start with the manuscript paragraph and look up the corresponding entry. Use this as a reading map. A rerun on a different host or current configuration would be a new measurement.

| Study | Repository entry point or supporting artifact |
| --- | --- |
| Topology and automated route-cut validation | [ISP composition](../../ops/isp-compose.yml), [ISP gate](../../backend/src/cli/isp-gate.ts), and [ISP integration test](../../backend/src/transport/isp.e2e.spec.ts). |
| Measured route cut | [Route-cut trials](../../ops/experiments/route-cut-trials.mjs), using fresh dependency chains and stored timestamps. |
| Bridge impairments | [Network emulation harness](../../ops/experiments/netem-emulation.mjs) for the shaped bridge federation link. |
| Hop and drain scaling | [Scaling measurement](../../backend/src/cli/scale-measure.ts) and [sweep harness](../../ops/experiments/clean-sweep.mjs). |
| HTTP, peer, and valid-write stress | [Stress harness](../../ops/experiments/stress-suite.mjs), [test topology](../../ops/experiments/stress-compose.yml), and [container sampling](../../ops/experiments/lib/docker-stats.mjs). |
| Shaped inbox comparison and asymmetric reachability | [Comparison harness](../../ops/experiments/ap-e2e-comparison.mjs) and [minimal inbox](../../ops/experiments/lib/ap-inbox-server.cjs). Paper §IV documents the separate local Mastodon sample. |
| Cross-language conformance | [Fixture file](../../tools/vectors/fixtures/envelopes.json), [vector gate](../../tools/vectors/run-gate.mjs), [differential-test gate](../../tools/vectors/fuzz-gate.mjs), [Rust runner](../../crates/jb-core/src/bin/fuzz.rs), and [Python runner](../../tools/vectors/fuzz.py). |

Use the older NSysS presentation and paper README to understand how the experiment design evolved. Their example **0.5/1.2/2.1 s** crossing and **80-activity** size comparison belong to earlier analyses. Slide 15 gives the submitted direct and bridged medians, and Table III uses the final **40-post** local Mastodon sample. The earlier **4.125 s** eight-node result also appears in the submitted paper as a separate **200-envelope, 1,000 ms drain** run. Keep it distinct from the **2.368 s** result in the 50-post, 500 ms drain run. [Earlier paper README](../README.md) · [Submitted paper, §§V–VI](../../output/pdf/2056.pdf#page=5)

## Challenge the evidence constructively

| Question a chair might ask | How to frame your answer |
| --- | --- |
| Could the same host or ordering explain the size of the latency change? | The shared clock made the timing practical. Shared resources and sequential runs leave host drift and run-order effects. Repeated cuts across independent hosts would strengthen attribution. |
| Could full federation deployments behave differently? | The shaped test holds the WAN settings steady for two specific implementations. Matched storage and verification, multiple baselines, and more topologies would broaden its interpretation. |
| Do the bridge and periodic pull share a single measured configuration? | The timed route and impairment runs used a configuration without steady-state pull. The automated route check and asymmetric-reachability runs used a configuration with steady-state pull. |
| How far do the counts generalize? | Each numerator and denominator describes a specific small experiment. The paper reports within-run uncertainty for key medians. A field deployment and sustained adversarial load remain future work. |

## Practice saying the final claim

“In a single-host testbed, an independently validating relay carried signed records after we withdrew the direct exchange path. When inbound federation was blocked in a separate test, a receiver with outbound access recovered all ten posts. Both findings depend on usable IP connectivity. Performance across independent hosts, during real shutdowns, and under sustained denial of service remains to be measured.”
