# Mock defense and retrieval workbook

ICCIT 2026 paper #2056 · *Islands of Reach*.

Use the prompts before reading the key. In ChatGPT Project, ask for one question at a time. Answer out loud first, then type or dictate the answer as you said it. Keep technical answers to about 20–30 seconds. Give the answer, the evidence or mechanism, and the boundary of the claim.

Use the submitted paper to settle a claim, the final deck for the diagram, and the study guides to find a mechanism or measurement you missed. [Submitted paper](../../output/pdf/2056.pdf) · [Final deck](../../output/presentation/ICCIT2026-2056-Islands-of-Reach-oral-rehearsal.pptx) · [System guide](01-networking-and-system.md) · [Evidence guide](02-experiments-and-evidence.md)

## Grade each attempt

| Score | What the answer shows |
| --- | --- |
| 0 | I could not reconstruct the answer. |
| 1 | I remembered a term or number and missed the condition, direction, or point of the question. |
| 2 | I gave the correct mechanism or finding and missed a material limit or detail. |
| 3 | I gave the mechanism or finding, named the relevant assumption or measurement, and stayed within the evidence. |

Mark any route reversal, mixed experiment, or inflated guarantee for immediate retry. Fix the exact sentence, close the source, and say the answer again. Revisit it later with a different constraint. The strict test is two clean attempts after other questions have intervened.

## Whiteboard exercises

| ID | Prompt | What a complete drawing includes |
| --- | --- | --- |
| W1 | Draw the intact experiment and the same network after the cut. | Island A with A1 and A2, island B with B1, a shared IX, and a validating bridge with an uplink on each island. Trace the direct path, remove it, and trace the bridge path. A2 stays on A. |
| W2 | Draw the recovery of a post at B1 with inbound federation blocked. | The blocked inbound connection, B1 opening an outbound connection to a known reachable peer, and the records returning in the response over that connection. |
| W3 | Trace one signed record from the user’s device to a signed receipt, to B1, and to an audit service. | HTTP, canonical and admission checks, atomic store and log append, receipt to sender, outbox and gRPC delivery with validation, and the client’s separate audit certificate path. |
| W4 | Change the assumptions. Cut IX, then take down the bridge’s B uplink. Later restore a route after eight days. | Cross-island traffic stops once all available paths are gone. Reachable local clients can still submit. Restored connectivity allows attempts to recover records, but the receiver’s age window can reject the old envelopes. |
| W5 | Draw all five reachability regimes from Figure 1. Mark the scenarios represented in Docker. | L0 conceptual reference, L1 national, L2 ISP island, L3 bridged, L4 isolated and outside evaluation. Explain which link or service is reachable in the scenario before discussing federation. |
| W6 | Draw the admission path at four levels and identify its inputs and outputs. | Stages 1–7 check bytes, 8–15 verify the record with origin-only stage 13, 16–18 commit and sign, and 19 enqueues. Distinguish local HTTP, gRPC delivery, and a record fetched by the receiver. |
| W7 | Draw three separate comparison boxes from Table III. | A shaped WAN comparison with matched network settings, an unshaped inbound-blocked comparison, and a local serialized-size sample. Give the observation and units for each. |

Try W1 and W2 back to back. The first is about **which path exists**. The second is about **who can start a connection** on a usable path. If you use the same explanation for both, redraw them.

## Questions

| ID | Question |
| --- | --- |
| Q01 | What did you build, what is the novelty, and what is the smallest fair claim about the result? |
| Q02 | What kinds of shutdown or restriction does the design assume? What happens during full isolation? |
| Q03 | Why use a validating bridge? How does it use its two uplinks? |
| Q04 | How does an inbound-blocked node receive anything, and what happens if it knows no reachable peer? |
| Q05 | What are `Deliver`, `StreamActivities`, and `Backfill`? |
| Q06 | Why canonicalize the envelope if it is already signed? |
| Q07 | When a node receives an exact duplicate, what happens? What changes if a nonce is reused for a non-idempotent action? |
| Q08 | Which checks are common to local and federated records? Which important check is origin-only? |
| Q09 | What exactly does a signed receipt prove? What stronger claims remain open? |
| Q10 | Why use fresh certificate–community–post chains, and how did you measure time? |
| Q11 | What caused the additional route latency? How did you test that the relay carried the data? |
| Q12 | What do the 95% bars on slide 10 cover? How would you measure variation across deployments? |
| Q13 | Did all posts arrive under network impairment? What did the impairment test actually change? |
| Q14 | Why was it fair to compare to the minimal ActivityPub inbox, and how far can the result generalize? |
| Q15 | Why did the paper report more on-wire bytes for Jagoo Bahee when its object example was smaller? |
| Q16 | Did you prove the prototype scales well? What happens when you increase concurrency or the outbox drain interval? |
| Q17 | What do the 20,000 cases demonstrate? Why did some mutations pass? |
| Q18 | Does the system guarantee anonymity or availability against a hostile ISP or server operator? |
| Q19 | What experiment would you run next to make the causal and deployment claims stronger? |
| Q20 | Can you explain how this differs from Snowflake, Anix, and Certificate Transparency in under 30 seconds? |
| Q21 | What do L0–L4 stand for? Which are part of the Docker evaluation? |
| Q22 | If B1 has an IP route to the peer, can it always receive and accept the post? Walk through the layers. |
| Q23 | How do trust policy, anti-abuse rules, and the signature relate across federation? |
| Q24 | What happens when a valid envelope is eight days old at the receiver? Which clock decides? |
| Q25 | Which experiments used steady-state pull? Can it explain the primary route-cut timing? |
| Q26 | The paper says 22 checks and 20 chains. What does each number count? |
| Q27 | Explain median, p95, IQR, and a bootstrap interval using a result in the paper. |
| Q28 | What can the memory and CPU snapshots tell us about deployment? |
| Q29 | If peers see different log roots, does the design establish a verified split view? |
| Q30 | How do AT Protocol and Nostr relate to the signing approach? What can we say from citing them? |
| Q31 | What did the older NSysS deck contribute to the final talk? How would you resolve a numeric discrepancy? |
| Q32 | Point to one source artifact for admission, recovery, and the baseline. What evidence does each provide? |
| Q33 | Why is this relevant to a Wireless & Networking panel, and which wireless properties remain unmeasured? |
| Q34 | How does the implementation choose a reachable peer endpoint and uplink? |
| Q35 | How do TCP reliability, gRPC RPCs, and durable application retries relate? |
| Q36 | Do the signed envelopes provide encryption? What transport credential settings does the repository use? |
| Q37 | What changes if an author key is compromised or a revocation has not arrived during a partition? |
| Q38 | How do a Merkle inclusion proof and consistency proof differ? |
| Q39 | How does the design relate to delay-tolerant networking and device meshes? |

### Follow-ups for a second round

- **F1 · Direction change.** A signed post already exists on the outbound-only node. Can that node deliver it to the reachable peer? Explain which gRPC method it would initiate and whether that flow differs from recovering an old post.
- **F2 · No listener.** Suppose both island nodes can initiate outbound connections but neither listens, and no reachable relay or listening peer is available. What condition for direct synchronization is missing?
- **F3 · Clock change.** Suppose you repeat the propagation experiment on two physical hosts and one clock is 600 ms ahead. What happens to destination-minus-source timing? How could you find or bound the error?
- **F4 · Identical delivery count.** Both systems delivered 20/20 under shaping. If I ask which system is faster, what additional control would you need and why?
- **F5 · Write versus forward.** The client has a valid signed receipt from A1. B1 has no copy. Which property is already evidenced? Name two reasons the other property might still fail.
- **F6 · Finite recovery.** The paper says the application recovered posts after an interruption. What can long isolation, retry exhaustion, or a peer blocking gRPC do to that result?
- **F7 · Valid but abusive origin.** A peer accepts many correctly signed objects under a permissive origin policy. What is the receiving node’s boundary and why can it still decline delivery?
- **F8 · Slow valid writes.** A judge asks why rejecting invalid input at 2,383 req/s can coexist with six valid writes per second at concurrency 32. Explain the two code paths and why the workloads differ.

## Answer key

**Q01 · Contribution.** We built three mechanisms for independent forum servers under partial connectivity. A shared admission path preserves the accepted signed bytes, nodes initiate synchronization over outbound connections, and a quota-controlled relay validates and stores records before forwarding them. Our fourth contribution is evaluating the design in controlled experiments. Those tests show delivery after a route cut and recovery with inbound ports blocked. **Source:** Abstract, §§I and VII, slide 6.

**Q02 · Assumption.** The target is a partial shutdown where a local service and some domestic IP paths still exist. Connectivity can differ by provider and protocol. With complete loss of cross-island paths the islands cannot synchronize, though a reachable local server can still take local submissions. **Source:** §I, Fig. 1, §VI.

**Q03 · Bridge.** The bridge connects to both islands with an address on each. Its application checks and stores envelopes, issues its own receipts, and forwards under quotas by uplink pair and priority. The destination applies admission to what it receives. The remaining connectivity and the bridge’s continued availability matter. **Source:** §§III-A and III-C, Figs. 1 and 3.

**Q04 · Connection direction.** The receiving node initiates the outbound RPC to a known reachable peer. Missing records return on that connection. An inbound rule blocks new incoming sessions and still allows replies to a permitted outgoing session under the scenario’s assumptions. Without a reachable peer address or permission to dial, the mechanism has no starting connection. **Source:** §III-C, Table IIIb.

**Q05 · RPCs.** `Deliver` pushes accepted batches. `StreamActivities` reads a finite snapshot using a durable cursor, which identifies progress in the log. `Backfill` retrieves missed entries from a resumable log position. The node that calls the method opens the connection. **Source:** §III-C.

**Q06 · Canonical form.** The protocol defines one accepted byte representation. The receiver checks that re-encoded bytes match the input, then enforces signature and admission checks. This gives different implementations the same representation and content ID for the same canonical record. **Source:** §III-B, §V-A.

**Q07 · Retry versus replay.** An exact accepted duplicate can return its stored receipt. Nonce reuse in a non-idempotent domain is treated as replay. A uniqueness constraint avoids duplicate storage when push and backfill race. **Source:** §III-B, §V-B, Table II.

**Q08 · Shared checks.** Each node checks the canonical envelope, signature, time and replay rules, permissions, prerequisites, and semantics. Stage 13 origin anti-abuse checks use origin-bound secrets and are skipped on federated arrivals. A `Deliver` push is subject to peer quotas before admission. **Source:** §III-B, Fig. 2.

**Q09 · Receipt and proof.** A server-signed receipt and inclusion proof provide evidence that the server accepted the identified content into the log represented by the signed tree head. A refusal before acceptance yields no receipt. Future availability depends on reachable nodes that can supply the object. Automated peer consistency checks, signature verification of observed peer heads, and full split-view detection are still open. **Source:** §III-D, Table I, §VI.

**Q10 · Route-cut method.** Each chain included a fresh identity certificate and community record so the destination had to process dependencies before the post. With a shared host clock, we subtracted stored source timestamps from destination timestamps for propagation. Chain duration is source certificate insertion to destination post insertion. Twenty fresh chains ran in each condition and the exchange path was withdrawn once between conditions. **Source:** §IV and Fig. 5a.

**Q11 · Added latency.** Median post propagation was 735 ms direct and 1,732 ms bridged. The relay path adds a hop and validation and scheduling work, but the sequential same-host design leaves host-load drift as another contributor. The automated validation checked removal of the exchange links, DNS isolation, configured uplink sockets, destination absence before submission, post arrival, and relay counters. **Source:** §§IV, V-A, and VI.

**Q12 · Uncertainty.** The bars are percentile bootstrap intervals for medians within each measured run. The two route conditions have 20 fresh observations each, with one route withdrawal. More independent hosts and repeated cuts, with order balanced and clock error measured, would allow stronger conclusions about deployment variation. **Source:** §§IV and VI, Fig. 5a.

**Q13 · Impairment.** All ten posts arrived in each of the six tested conditions, including one control. Traffic shaping applied to bridge federation traffic, with database traffic unshaped. The interrupted uplink regained connectivity in the scheduled recovery windows and the observed median for that condition was 18.595 seconds. A permanent cut is a different condition. **Source:** §§IV and V-A, Fig. 5b.

**Q14 · Baseline.** The setup gives a small push-only inbox the same shaped WAN conditions, so it provides a reference for delivery and traffic under that setup and a clear test of asymmetric reachability. Both delivered 20/20 under shaping. With inbound ports blocked and shaping off, pull recovered 10/10 while push delivered 0/10 within its retry budget. A broader comparison would need more implementations and matched timing and persistence. **Source:** §§IV and V-C, Table IIIb–c.

**Q15 · Size versus traffic.** Serialized size describes a stored object representation. The Mastodon sample used 40 local synthetic posts, and Jagoo Bahee entries were examples with different fields. The WAN experiment measured bytes at the sender’s interface and includes framing and synchronization. In the WAN test Jagoo Bahee used 1,846.4 B/post and the minimal inbox used 1,278.3 B/post. **Source:** §V-C, Table IIIa and IIIc.

**Q16 · Scaling.** At a 500 ms drain interval all 50 posts reached every hop in the eight-node chain and hop-seven median was 2.368 seconds. The drain sweep showed longer waiting as the interval increased. In the single-node write stress test, throughput fell from 29 to 6 requests/s at concurrency 1 versus 32. These are configuration-specific results. Shared storage and independent hosts matter for generalization. **Source:** §§IV, V-B, and VI, Fig. 4 and Table II.

**Q17 · Differential tests.** Three implementations agreed across 10,000 generated and 10,000 mutated cases. Some mutations still encode acceptable objects, and all three implementations agreed on the same 545 accepted mutations. The evidence is observed wire-format agreement. Audit, signature validation, and load behavior have separate evidence. **Source:** §V-A.

**Q18 · Threat boundaries.** The system supports validation and evidence of acceptance over usable routes. Operators can observe endpoint addresses and timing, block gRPC, refuse admission, or refuse to relay. Total loss of cross-island IP paths stops cross-island replication. A long partition can leave gaps because of the timestamp window. **Source:** §§III-B and VI.

**Q19 · Next experiment.** A reasonable follow-up is to place islands and the relay on independent hosts and paths, measure clock skew, repeat and counterbalance route changes, and measure latency, delivery, recovery time, and overhead. Stress the relay and storage under sustained load with a measured baseline. This is a proposal motivated by §VI.

**Q20 · Related work.** Snowflake is a proxy-based reachability approach and needs reachable rendezvous infrastructure. Anix covers device-to-device communication when IP is limited or unavailable. Certificate Transparency supplies an example of verifiable log proofs. Our paper uses signed records and receipt evidence for federation between independent forum nodes on surviving IP paths. **Source:** §§I–II and III-D.

**Q21 · Regimes.** L0 is global and conceptual. L1 represents national reachability, L2 an ISP island, and L3 a bridged path. Figure 1 marks L1–L3 as the Docker scenarios. L4 is isolation and is outside the evaluation. The key distinction is whether the local service and a suitable cross-island path remain usable. **Source:** §I, Fig. 1, final slide 4.

**Q22 · Layering.** A peer’s IP address must be reachable over a usable path. The connection must still be permitted and the peer must offer the RPC. Delivery can then reach admission, where prerequisites, timestamp, signatures, and local rules can still cause rejection. **Source:** §§III-B–C, VI, slides 7–8.

**Q23 · Trust and validity.** A signature authenticates bytes under a key. Shared validation and local authorization determine acceptability. The origin’s anti-abuse tokens are checked at the origin because they are tied to its secrets. Receiving peers still enforce applicable admission checks and ingress quotas. The bridge additionally accounts by source uplink, destination uplink, and priority. **Source:** §§III-A–B and VI.

**Q24 · Receiver time window.** A receiver uses its own clock and accepts envelopes from seven days before it to ten minutes ahead. An eight-day-old envelope falls outside that window under ordinary clock agreement. Even a usable recovered path can leave an old history gap. **Source:** §§III-B and VI.

**Q25 · Configurations.** The measured route-cut, impairment, stress, and scaling runs used a configuration without steady-state pull. The automated route-cut validation and the ActivityPub and blocked-inbound experiments used the configuration with it. The timed bridge result measures the original route-cut configuration. **Source:** §IV, slide 12.

**Q26 · Counts.** The 22 checks passed in a separate automated validation run that took 39.91 seconds. The measured route experiment used 20 fresh dependency chains before the cut and 20 after it. Post medians were 0.735 seconds and 1.732 seconds. **Source:** §§IV and V-A, Figs. 3 and 5a.

**Q27 · Statistics.** A median is the middle of the observed values. A p95 describes a high observed percentile, and IQR spans the middle half of the observations. The paper’s bootstrap bars estimate uncertainty of the medians within each run. For instance, the bridged post median is 1.732 seconds with a 1.482–1.841 second interval. **Source:** §§IV and V-A–B, Figs. 4–5.

**Q28 · Resources.** The reported memory figures are container snapshots taken in specific experimental conditions. Valid-write application memory ranged from 108 to 181 MiB across the batches, and the eight-node chain reported 77–111 MiB per node. Peak memory, disk growth, and hardware-specific capacity would need more measurement. **Source:** §§V-B and VI, Table II.

**Q29 · Peer observations.** Peers compare current heads for a matching server key and can flag same-size conflicting roots or a smaller tree in a newer head. Nodes serve locally generated consistency proofs. Automated peer verification of log growth, verification of peer-head signatures, and full cross-observer split-view detection remain open. **Source:** §III-D, Table I, backup slide 17.

**Q30 · Signed replication precedents.** AT Protocol uses signed repository commits. Nostr exchanges signed events with relays. We cite them as examples of verifiable replication designs. Our own measurements involve exact-byte admission and recovery between forum servers, with a minimal ActivityPub inbox as the delivery baseline. **Source:** §II, §§IV and V-C, references [8]–[10].

**Q31 · Research history.** The earlier deck and figure workbench informed the reachability ladder, admission stages, bridge paths, dependency order, and audit workflow. The submitted ICCIT paper governs reported numbers. Its route-cut comparison uses 20 fresh chains per regime, and its separate Mastodon sample contains 40 local synthetic posts. **Source:** slides 4, 7–9, and 16–18, manuscript §§IV–V.

**Q32 · Source trace.** The ingress pipeline shows where common byte, signature, and acceptance checks run. Federation sync implements backfill and periodic pull. The baseline and comparison harness show the configured delivery path and timing boundaries. These files explain mechanisms and procedure. The submitted Results section supplies the reported measurements. **Source:** implementation maps in documents 01–02, paper §§III–V.

**Q33 · Wireless relevance.** The application communicates over available IP paths. The testbed emulates network-level delay, loss, bandwidth constraints, and intermittent loss. RF propagation, wireless MAC contention, mobility, handovers, and real access-network performance remain unmeasured. **Source:** §§IV, V-A, VI, backup slide 19.

**Q34 · Uplink selection.** The implemented path selector filters endpoints by usable measured scopes and endpoint backoff. It prefers narrower reachable scopes, with same-ASN affinity within a scope, and selects an appropriate uplink. The gRPC dial binds the chosen source IP. This operates over existing IP routing. **Source:** [path-selection.ts](../../backend/src/core/domain/transport/path-selection.ts), [federation-client.ts](../../backend/src/adapters/outbound/grpc/federation-client.ts), §VI.

**Q35 · Reliability layers.** gRPC uses HTTP/2 over TCP for caller-initiated RPCs. TCP provides reliable ordered transfer while the connection survives. A durably queued object can be retried after RPC failure. The receiving node deduplicates accepted content and checks replay. **Source:** §§III-B–C, V-B, backup slides 21–22.

**Q36 · Transport security.** Ed25519 signatures authenticate the signing key and protect signed-object integrity. The current composed gRPC client and server default to insecure transport credentials. Authenticated TLS is a deployment improvement. Endpoint and timing visibility and anonymity remain limitations. **Source:** [federation.server.ts](../../backend/src/adapters/inbound/grpc/federation.server.ts), [federation-client.ts](../../backend/src/adapters/outbound/grpc/federation-client.ts), [app.module.ts](../../backend/src/composition/app.module.ts), §VI.

**Q37 · Key compromise and revocation.** A stolen signing key can produce valid signatures under that key. The implementation checks certificate validity at creation time and rejects envelopes at or after a known revocation's effective time. A partition can delay revocation information. The paper leaves compromise recovery and revocation propagation unmeasured. **Source:** [signature.ts](../../backend/src/core/domain/pipeline/signature.ts), §III-B.

**Q38 · Merkle proofs.** Inclusion reconstructs the root of a signed tree head from the content-ID leaf and sibling hashes. Consistency establishes append-only growth between two tree states. The ALS verifies inclusion, and automatic peer consistency verification remains open. **Source:** §III-D, Table I, backup slide 17.

**Q39 · Store-and-forward and meshes.** The design stores signed records while waiting for reachable peer RPCs, conceptually sharing a store-and-forward model. The evaluated prototype uses known IP peers; the cited device meshes cover a different connectivity regime. The paper does not benchmark delay-tolerant routing or device-to-device radio protocols. **Source:** §§I–III, slide 5.

**F1.** The node can initiate outbound `Deliver` to push data it already has if the peer is reachable. With pull, it initiates a request and data returns toward it. **F2.** Both nodes lack a known listening endpoint they can reach and use to begin synchronization in this design. **F3.** If the destination clock is 600 ms ahead of the source clock, the reported difference includes about +600 ms of clock offset. Synchronize and estimate inter-host error or use a measurement design that can bound it. **F4.** Match storage and verification work and time the same boundaries across implementations.

**F5.** The receipt supports A1’s acceptance. B1 may be unreachable, reject the record, or be waiting for dependencies or retries. **F6.** Recovery depends on usable routes, a working peer, and admission limits. The episode measured delivery after restored connectivity. A seven-day age window can exclude old records and retries can exhaust. **F7.** Receiving peers can limit ingress and apply their own validation and authorization. A permissive origin’s decision is one input to the path. **F8.** The malformed batch exercises early rejection at HTTP concurrency 16. Valid writes at concurrency 32 require admission and storage, including projection and log work, so the metric measures a different path under a different workload.

## Use the backup slides in live Q&A

| If asked about | Use | First sentence to practice |
| --- | --- | --- |
| What crossed before a post or how its timing was measured | **16 · What crossed the bridge?** | “Each run included fresh author certificates, communities, and posts, and we report both per-object propagation and the certificate-to-post chain span.” |
| Whether an operator can deny a write or conceal content | **17 · What the receipt proves** | “A receipt is evidence that this node accepted the identified content. A rejection before acceptance leaves no receipt.” |
| Whether the paper measured Mastodon speed or showed smaller network traffic | **18 · What the ActivityPub tests measure** | “The local Mastodon sample measures serialized sizes. The shaped WAN comparison uses a minimal inbox and measures sender-interface traffic.” |
| How the bridge behaved with delay, loss, or bandwidth limits | **19 · How the bridge behaved under network impairments** | “All ten posts arrived under each tested condition, and intermittent full loss increased the median to 18.595 seconds.” |
| How drain intervals and hop count affect latency | **20 · Longer outbox drain intervals increased delay** | “The four-node sweep changes the drain interval. The separate eight-node chain measures delivery across seven hops.” |
| Admission throughput, retries, and decoder parity | **21 · What admission load and decoder tests covered** | “The rejection batches and valid-write tests exercise different paths, and decoder agreement covers the wire format.” |
| Which admission checks run where or how catch-up is configured | **22 · Admission stages and federation settings** | “Shared checks cover local and federated records, while stage 13 applies the originating node’s anti-abuse policy.” |

Practice a round in which the examiner asks you to show the supporting slide. Give your first sentence while switching, point to the relevant value or arrow, and return to the question. Save the full table for follow-ups. Close each answer by naming the applicable operating condition or limit.

## Finish with a five-minute mock defense

Use Q04, Q11, Q14, and Q09 in the first sitting, then add an unscripted follow-up. Use Q02, Q07, Q16, and Q19 in the second. For the Wireless & Networking panel, use Q33, Q34, Q13, Q36, and Q38, and include one backup-slide jump. For a foundation round, use Q21, Q25, Q29, and Q30. End by explaining the paper’s contribution and limits in 30 seconds. Record this small log after each sitting and paste it into the next Project chat for targeted review.

| Question ID | Score 0–3 | Exact gap | Paper location | Retry result |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
