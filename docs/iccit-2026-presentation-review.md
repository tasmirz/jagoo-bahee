# ICCIT 2026 presentation review

Updated on 19 December 2026 for paper **#2056**, *Islands of Reach: A Censorship-Resistant
Federated Forum for National Internet Blackouts*.

The authors are **Tasmir Hossain Zihad, Sarwad Hasan Siddiqui, and Rezuan Mustafa Hasan**, in
that order, all from **Khulna University of Engineering & Technology**. The official program
lists the paper in **Online 2, TS-107 WCN-7, Wireless & Networking**, on **Saturday,
19 December 2026, 4:30–7:00 PM Bangladesh time (UTC+6)**. [Camera-ready paper](../output/pdf/2056.pdf) ·
[ICCIT Program Schedule, page 4](https://drive.google.com/file/d/1zt4n4eITmi5mC1GddW6--oNhcvtzdJKg/view)

## Conference instructions

| Item | Applicable online oral instructions |
| --- | --- |
| Timing | Ten minutes for live presentation and five minutes for live Q&A. The rehearsal deck targets 7:47. |
| Check-in | Join Online Room 2 by 4:15 PM. Use the paper ID, surname, and institution as the display name. Provide the paper ID, name, affiliation, and email to session moderators in chat. |
| Delivery | A registered author or coauthor must present live through screen sharing and participate in Q&A. Prepare the slides and test the equipment in advance. A backup slide copy may be sent to the moderators. |
| Attendance | Remain through the full technical session, mute when another speaker has the floor, monitor chat, and follow the chairs. |
| Slide design | The online instructions leave the layout to presenters. The landscape deck uses the conference branding from the earlier slides, a clear academic research structure, and seven hidden backup slides. |

[Online oral guidelines](https://iccit.org.bd/2026/online-virtual-oral-presentation-guidelines/) ·
[Official online room links](https://docs.google.com/document/d/12tHVcSpzx9acsnm_HsFBYnzxLQj6FoAKJm25iAuSR70/edit)

The conference lists `contact@iccit.org.bd` for general queries. [ICCIT Contact](https://iccit.org.bd/2026/contact/)

## Submission material reviewed

- [The camera-ready PDF](../output/pdf/2056.pdf) is the published repository copy. It contains six
  A4 pages with embedded fonts and matches the submitted manuscript's extracted text page by page.
- The local submission folder contains the administrative documents for paper 2056. The repository
  contains the camera-ready manuscript and the public presentation and study materials.
- [The matching LaTeX source](../final-paper/IEEE-conference-template-062824/iccit2026-paper-camera-ready.tex)
  provides the figure and table references. The final architecture and hop-scaling vector figures
  are in [figures-v2](../final-paper/IEEE-conference-template-062824/figures-v2/).
- [The earlier presentation](../paper/Islands-of-Reach-Presentation.pdf) and figure workbench
  informed the reachability, admission, and relay diagrams. The camera-ready manuscript governs
  the final presentation's reported measurements.
- The [oral rehearsal deck](../output/presentation/ICCIT2026-2056-Islands-of-Reach-oral-rehearsal.pptx)
  combines the conference-branded formatting of the [original deck](../output/presentation/ICCIT2026-2056-Islands-of-Reach.pptx)
  with additional experimental detail from the [polished deck](../output/presentation/ICCIT2026-2056-Islands-of-Reach-polished.pptx).
  It has 15 live slides, including one IEEE-style reference page with nine directly cited sources and a closing thank-you slide,
  plus seven hidden Q&A slides. The presentation citations are numbered sequentially in slide order.
  The complete manuscript contains all sixteen references.
  [IEEE Reference Guide](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE_Reference_Guide.pdf).
  The [speaker script](../output/presentation/ICCIT2026-2056-Islands-of-Reach-oral-speaker-script.docx)
  and [study guides](../paper/iccit-2056-study/00-project-setup-and-rehearsal.md) follow the same
  slide numbering and timing. The script includes spoken explanations for slides 16–22 and 36
  defense questions tailored to the Wireless & Networking session. The backup explanations also
  appear in the PowerPoint speaker notes.

## What the paper supports

The paper asks whether independent forum servers can accept signed posts locally and exchange
them over surviving IP routes during a partial shutdown. Its contributions are a canonical,
byte-preserving admission path, caller-initiated federation and catch-up, a quota-controlled relay
that validates and stores envelopes, and a controlled evaluation of those mechanisms.
[Camera-ready paper, §§I–III](../output/pdf/2056.pdf#page=1)

| Topic | Evidence and interpretation |
| --- | --- |
| Admission and federation | Local and federated envelopes pass through the same core validation checks. Origin anti-abuse checks apply at the origin. The relay validates and stores envelopes, issues its own receipts, and applies peer quotas. Outbound pull and backfill require a known, reachable peer. [Camera-ready paper, §§III-A–C, Figs. 1–3](../output/pdf/2056.pdf#page=2) |
| Admission accountability | An independent audit-log service verifies the signed receipt, signed tree head, inclusion proof, and author signature. A retained receipt gives evidence of acceptance. A server can refuse before admission, leaving no receipt. Automated peer signature and append-only verification, cross-observer split-view detection, and automated cross-auditing remain open. [Camera-ready paper, §III-D, Table I](../output/pdf/2056.pdf#page=3) |
| Direct route to bridge | The destination received **20/20** fresh certificate–community–post chains in each regime. The post median was **0.735 s** intact (95% CI **0.507–0.913 s**) and **1.732 s** after the cut (95% CI **1.482–1.841 s**). The team withdrew the direct exchange path once on the same running stack. The intervals capture within-run variation. A separate automated validation passed 22 checks. [Camera-ready paper, §§IV, V-A, VI, Figs. 3 and 5a](../output/pdf/2056.pdf#page=4) |
| Impairments and recovery | **10/10** posts arrived in each of six fixed bridge-path conditions, including one unshaped control. Medians ranged from **1.154 s** in the control to **18.595 s** for the batch queued before the first recovery in the intermittent-loss test. The ten-post batches characterize the tested conditions. [Camera-ready paper, §V-A, Fig. 5b](../output/pdf/2056.pdf#page=4) |
| Inbound ports blocked | With shaping disabled and outbound connectivity available, periodic pull delivered **10/10** (median **1.0455 s**). The minimal push-only inbox delivered **0/10** within its retry budget. A separate listener-disabled run successfully backfilled 10 existing posts and pushed 10 new posts. [Camera-ready paper, §V-C, Table IIIb](../output/pdf/2056.pdf#page=5) |
| Shaped-link comparison | Both implementations delivered **20/20** at 128 kbit/s, 5% loss, and 75 ms added delay per direction. Jagoo Bahee used **1,846.4 B/post** at the sender interface with a **520.5 ms** median from database insertion to database insertion. The minimal ActivityPub inbox used **1,278.3 B/post** with a **154.5 ms** median from the sender routine to verified in-memory receipt. The persistence and timing endpoints differ across the two implementations. [Camera-ready paper, §§IV, V-C, Table IIIc](../output/pdf/2056.pdf#page=5) |
| Mastodon representation sizes | A separate local Mastodon 4.7.6 sample of 40 synthetic posts had medians of **3,385 B raw**, **3,148 B raw non-text**, and **811.5 B gzipped**. The Jagoo Bahee forum-post example was **220 B raw**, including **206 B non-text**. The compared objects contain different fields. The table reports object sizes and sender-interface traffic as distinct measurements. [Camera-ready paper, §V-C, Table IIIa](../output/pdf/2056.pdf#page=5) |
| Hop scaling and admission load | With a 500 ms drain interval, the eight-node chain delivered **50/50** at every hop and reached **2.368 s** median at hop seven. In the single-node valid-write test, raising concurrency from 1 to 32 reduced throughput from **29 to 6 requests/s** and increased p95 from **49.41 ms to 12.587 s**. All 200 posts per setting reached the local projection. The short malformed-input, replay, and peer-quota tests characterize observed admission behavior. [Camera-ready paper, §V-B, Fig. 4 and Table II](../output/pdf/2056.pdf#page=4) |
| Cross-language agreement | TypeScript, Rust, and Python matched on **16** canonical vectors and agreed on **20,000** seeded cases. The latter comprise 10,000 generated cases and 10,000 mutated cases. All three rejected the same 9,455 mutated inputs and accepted the same 545. This evidence covers wire-format agreement. [Camera-ready paper, §V-A](../output/pdf/2056.pdf#page=4) |

## Limits to carry into the talk and Q&A

- **Deployment and inference.** The testbed uses Docker on one physical host with a shared clock.
  The route regimes ran sequentially, so the measured latency difference may include host-load
  drift. Independent hosts, physical routes, field performance during a shutdown, peak resource
  use, and sustained denial-of-service resilience remain unmeasured. The automated route-cut
  validation and blocked-inbound tests used the revised transport with steady-state pull. The
  route latency, impairment, scaling, and stress runs used a configuration without steady-state
  pull. [Camera-ready paper, §§IV, VI–VII](../output/pdf/2056.pdf#page=6)
- **Reachability and privacy.** The architecture illustrates L0–L4. The paper evaluates L1–L3
  scenarios in Docker. Complete loss of cross-island IP connectivity stops cross-island federation.
  Operators can refuse admission or relaying, endpoints and timing remain observable, and a
  receiver rejects envelopes more than seven days old according to its clock. Long partitions can
  leave gaps in recovered history. [Camera-ready paper, Fig. 1 and §VI](../output/pdf/2056.pdf#page=6)
- **Comparison and guarantees.** The baseline is a minimal ActivityPub inbox. Mastodon supplies a
  separate size sample. Receipt evidence applies to accepted contents. Cross-language agreement,
  peer quota checks, and local log proofs each address a specific property.
  [Camera-ready paper, Table I and §§IV–VI](../output/pdf/2056.pdf#page=5)
