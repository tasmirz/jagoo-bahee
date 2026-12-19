# ICCIT 2026 paper 2056 · Project setup and rehearsal

**Islands of Reach: A Censorship-Resistant Federated Forum for National Internet Blackouts**

Tasmir Hossain Zihad, Sarwad Hasan Siddiqui, and Rezuan Mustafa Hasan · KUET

The goal is to explain the network and defend the experiments without reading the script. Practice reaches that point when you can draw the topology, explain who opens each connection, recall the results with their denominators, and describe the limits of the evidence under follow-up questions.

## Set up the ChatGPT Project

1. Create a ChatGPT Project named **ICCIT 2056 · Presentation prep**. Add the four Markdown files in this folder and the [camera-ready `2056.pdf`](../../output/pdf/2056.pdf), which matches the submitted manuscript's text. That gives you five core sources. If the Project already has these guides, replace the earlier copies with the updated files so the tutor sees one version of each guide.
2. If there is room for additional sources, add the [oral rehearsal deck](../../output/presentation/ICCIT2026-2056-Islands-of-Reach-oral-rehearsal.pptx) or its [PDF](../../output/presentation/ICCIT2026-2056-Islands-of-Reach-oral-rehearsal.pdf), and the [matching speaker script](../../output/presentation/ICCIT2026-2056-Islands-of-Reach-oral-speaker-script.docx). The slide map below and the diagram descriptions in `01-networking-and-system.md` cover the core sequence even if you keep the Office files open locally. For a figure critique, attach a screenshot of the specific slide to that chat.
3. Open **Project settings** and paste the block below into **Instructions**. Start your first project chat with the diagnostic prompt under **Practice chats**. [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

Use the submitted manuscript for scientific claims, the current deck and script for slide wording and timing, and the organizer’s program and online oral guidelines for session logistics. The four study files are aids derived from those sources. For this project the useful submission attachment is `2056.pdf`. Keep the payment, identity, and signed administrative forms in your local submission folder.

| What to master | Where to study it | How to test yourself |
| --- | --- | --- |
| Motivation, novelty, and all 16 research references | `01-networking-and-system.md`, source-by-source reading map. Paper §§I–II and References. | Explain what each research family contributes and name the comparison the paper actually measures. |
| Reachability, federation, admission, bridge policy, and audit | `01-networking-and-system.md`, network drawings and source traces. Paper §III, Figs. 1–3, and Table I. | Redraw the topology, trace one signed record, then change the failure condition. |
| Test design, results, uncertainties, and limits | `02-experiments-and-evidence.md`, evidence index and measurements. Paper §§IV–VII, Figs. 3–5, and Tables II–III. | State each result with its setup, metric, denominator, and boundary. |
| Final delivery and live defense | Slide map below and `03-defense-drills.md`. | Deliver the 15 live slides in time and use slides 16–22 on relevant questions. |

The earlier NSysS slides, figure workbench, and artifact notes are useful for learning the design and development history. Use the submitted ICCIT paper to settle a claim or number. The networking and evidence guides explain how the earlier sources informed the final figures and where the reported measurements changed.

### Paste this into Project Instructions

```text
Coach me for ICCIT 2026 paper #2056, Islands of Reach. My talk target is under eight minutes. The organizer allocates ten minutes for the live talk and five minutes for live Q&A.

Use the submitted 2056.pdf as the authority for technical claims, numbers, and scope. Use the current deck and speaker script for slide order and timing. Use the supplied conference program and online oral guidelines for logistics. When an organizer file is absent, use the session details stated in the setup document and say what source is missing. Cite the paper section, figure, or table when correcting me. Treat the companion files as study aids. Mark proposed follow-up experiments and hypothetical scenarios as such.

In quiz, whiteboard, and mock-defense modes, ask one question at a time and wait for my answer. Withhold the key until I attempt the question or ask for a hint. After my answer, identify what was correct, the most important gap, and where to check it. Give a short model answer in plain spoken English and then ask me to answer again in my own words. During a mock defense, hold feedback until the end unless I ask to pause. Include at least one follow-up that changes a networking assumption.

Watch for confusion about connection versus data direction, automated route validation versus timed route withdrawal, timed route withdrawal versus blocked inbound, sender-interface traffic versus serialized object size, and evidence of acceptance versus availability. Keep the single-host scope and the minimal baseline explicit. Treat citations as foundations for the concepts or design choices they support. A cited work's benchmark and an earlier draft's result are separate from the submitted ICCIT measurements. Record missed items in a compact table I can paste into the next chat.

Use the question IDs and grading scale from 03-defense-drills.md. The final deck has 15 timed slides and seven hidden backup slides. Ask me to distinguish each contribution from its implementation and supporting evidence. During Q&A, help me pick slides 16–22 using the backup slide map below. At the end, give me the next three items to revisit. Ask for a real stopwatch time or my recorded timestamps when we check talk duration. Use the filenames and sections to point me back to material instead of inventing a detail.
```

## Practice chats

Start separate chats for the following sessions so you can return to the diagnostics and corrections.

| Chat | Paste this as the first message |
| --- | --- |
| 1 · Diagnostic | “Ask me six closed-book questions, one at a time. Check the route cut, connection direction, admission, the baseline, the route latency result, and the main limit. Build a list of my gaps using the workbook IDs. Start with the first question.” |
| 2 · Networking whiteboard | “Use W1 through W4 in `03-defense-drills.md`. I will describe what I drew. After each answer, change one assumption, such as which route is down or which endpoint can dial, and ask me to trace it again.” |
| 3 · Results recall | “Quiz me from `02-experiments-and-evidence.md`. For every number, make me give the condition, denominator, units, and the scope of the evidence. Test the shaped link and blocked-inbound cases separately.” |
| 4 · Mock session | “Run a five-minute-equivalent ICCIT defense. Ask four questions and one follow-up, one at a time. Hold feedback until I finish. Then score each answer, flag any claim stronger than the paper, and give me the three things to rehearse again.” |
| 5 · Timed delivery | “I will paste my rehearsal timestamps and the places where I stalled. Compare them with the slide map. Identify the explanations to shorten, mark any missing figure cue, and preserve the evidence and limitations in my conclusion.” |
| 6 · Research foundations | “Use the 16-reference map in document 01. Quiz me on what each family contributes. Make me distinguish a motivation source, a mechanism reference, related work, and a measured baseline.” |
| 7 · Source trace | “Ask me to trace one signed envelope from encoder to ingress, durable outbox, bridge or pull, and audit. Give me at most one source-file hint each time. Separately ask where each experiment is implemented and what paper section reports the result.” |

## Rehearsal plan

**17 December · Build the model.** Do the diagnostic first. Spend 45 minutes on the networking guide and redraw the topology from memory. Spend another 25 minutes explaining admission and outbound recovery aloud. Finish with ten minutes of correcting your two biggest gaps.

**18 December · Defend the evidence.** Recall the headline numbers before opening the tables. Run the results quiz and two rounds of mock questions. Deliver the deck twice with a real timer, ideally once with a screen-share practice recording. Aim for 7:30–7:45 including figure pointing and transitions.

**19 December · Warm up.** Draw the bridge route once, explain who opens the outbound connection, say the two headline results with denominators, and deliver the last slide and conclusion. For a missed item, spend a few minutes on the source and then retrieve the answer again with the source closed.

## Slide map

Times are elapsed rehearsal targets from the current speaker script.

| Start | Slide | What you must explain without reading |
| --- | --- | --- |
| 0:00 | 1 · Title | Name the team and state the partial-shutdown research question. |
| 0:20 | 2 · Outline | Move through problem, contributions, and experiments in one sentence. |
| 0:31 | 3 · Introduction | Trace restricted international transit and the surviving domestic path using the campus-library question. |
| 0:56 | 4 · Problem | Explain the research question, the three evaluated reachability states, and the completely isolated case. |
| 1:28 | 5 · Literature | Use the table to explain the gap between prior approaches and the joint problem studied here. |
| 1:55 | 6 · Main research contributions | Name byte-preserving admission, caller-initiated synchronization, the quota-controlled relay, and controlled evaluation. |
| 2:26 | 7 · Architecture | Trace HTTP to the island node, gRPC through the validating relay, and the separate audit flow. Each receipt speaks for its issuer. |
| 3:13 | 8 · Admission and recovery | Explain why accepted bytes stay exact and why stage 13 is origin-only. Then trace the outbound request and returning records. |
| 4:11 | 9 · Route-cut testbed | Trace A1 to B1 through IX, then the bridge. A2 stays local. Show the certificate, community record, and forum post. |
| 4:51 | 10 · Route-cut delivery | Connect 20/20 after the cut to the relay claim. Give both post medians and explain the direct-first run order. |
| 5:34 | 11 · ActivityPub | Name the minimal push-only baseline. Trace outbound recovery under blocked inbound, then compare the separate shaped-link results and timing endpoints. |
| 6:28 | 12 · Supplementary system validation | Group the extra tests by delivery, hop scaling, local write capacity, and wire-format agreement. |
| 7:07 | 13 · Conclusion | Summarize the three mechanisms, the two connectivity findings, and the surviving-path and single-host limits. |
| 7:40 | 14 · References (1 of 2) | Briefly introduce the IEEE-formatted reference list. |
| 7:43 | 15 · References (2 of 2) | Thank the audience and leave the slide visible for Q&A. Target finish 7:47. |

| Q&A only | Backup slide | Use it when asked |
| --- | --- | --- |
| After slide 15 | 16 · What crossed the bridge? | How certificates, community records, and posts propagate, and how post propagation differs from chain duration. |
| After slide 15 | 17 · What the receipt proves | What the client and audit service can demonstrate, and what stronger log properties remain open. |
| After slide 15 | 18 · What the ActivityPub tests measure | Why shaped-link delivery, blocked inbound, and object representation answer three different questions. |
| After slide 15 | 19 · How the bridge behaved under network impairments | Delivery and latency for each of the six fixed link conditions. |
| After slide 15 | 20 · Longer outbox drain intervals increased delay | How the drain-interval sweep and eight-node chain measure application delivery. |
| After slide 15 | 21 · What admission load and decoder tests covered | Local valid-write throughput, early rejection, idempotent retries, and wire-format agreement. |
| After slide 15 | 22 · Admission stages and federation settings | Exact stage groups, deadlines, polling, and timestamp limits. |

The final PowerPoint marks these seven slides as hidden. Practice jumping to them in Slide Show, then return to the references or conclusion after the answer. All backup material belongs outside the timed run.

For the Wireless & Networking panel, use the [speaker script](../../output/presentation/ICCIT2026-2056-Islands-of-Reach-oral-speaker-script.docx) after the timed talk. Start with its ten priority questions (P1–P10). Rehearse the short explanations for slides 16–22, then use the networking follow-ups (N1–N14) and security follow-ups (S1–S12). Focus on the difference between an application relay and IP routing, outbound-only recovery, the limitations of network emulation, specific measurement conditions, signed-record admission, and the scope of the audit evidence. The script includes repository-backed answers on path selection and transport encryption.

If time runs short, shorten the outline and the spoken list of related work, then give only the main scaling result on slide 12. Keep the operating conditions on slides 10–11 and the limitations on slide 13.

## Readiness check

- [ ] I can redraw both testbed states and the outbound pull flow in 90 seconds.
- [ ] I can give the headline results with units and denominators without the slides.
- [ ] I can distinguish the three comparisons involving ActivityPub or Mastodon.
- [ ] I can explain exactly what the audit receipt proves and what the tests leave open.
- [ ] I can explain each related-work family and trace one claim to its actual paper figure, table, or source file.
- [ ] I can choose the right backup slide in one sentence and answer without reading the full table.
- [ ] I have two full runs under 8:00 and can handle a five-minute mock Q&A.

## Conference logistics

Paper **#2056** is listed in **Online 2, TS-107 WCN-7, Wireless & Networking**, on **Saturday, 19 December 2026, 4:30–7:00 PM Bangladesh time**. Join **Online Room 2** by **4:15 PM** using the organizer’s Zoom link. Use `2056 LastName (KUET)` as the display name and give the chairs or moderators your paper ID, name, affiliation, and email in chat. Stay through the session, screen-share the live talk, and participate in the five-minute live Q&A. The organizer allocates ten minutes to the talk. Our rehearsal target is 7:47. The recording is useful for rehearsal. [Conference program, p. 4](https://drive.google.com/file/d/1zt4n4eITmi5mC1GddW6--oNhcvtzdJKg/view) · [Organizer’s online oral guidelines](https://iccit.org.bd/2026/online-virtual-oral-presentation-guidelines/) · [Official online room links](https://docs.google.com/document/d/12tHVcSpzx9acsnm_HsFBYnzxLQj6FoAKJm25iAuSR70/edit)
