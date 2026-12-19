# Networking and system study guide

ICCIT 2026 paper #2056 · *Islands of Reach* · Source `2056.pdf`, Sections I–III and VI, Figures 1–3, and Table I.

## The question and the contribution

Can independent forum servers accept signed posts on their own networks and exchange them over whatever domestic IP paths remain during a partial shutdown? Jagoo Bahee combines a shared admission procedure for signed objects, caller-initiated sync, a quota-controlled validating relay with two uplinks, and receipts that a client can keep as evidence of acceptance. The evaluation measures these mechanisms in Docker. The paper establishes feasibility in that environment.

Slide 6 states four contributions. **Byte-preserving admission** keeps the exact accepted envelope for later verification. **Caller-initiated synchronization** lets a node open the connection needed to deliver or retrieve records. **A quota-controlled validating relay** operates on signed application records across two uplinks. **Controlled evaluation** tests these mechanisms, their costs, and their limits. Be able to give one implementation detail and one experiment for each technical contribution. Document 02 maps the claims to their evidence.

**Federation** means that independent servers exchange records and each server applies its own admission checks. **A connectivity island** retains local connectivity while cut off from the Internet core. **A peninsula** retains some connectivity to the core. **Partial shutdown** can mean restrictions on routes, destinations, available bandwidth, or permitted protocols. Two operators in the same country may have different reachability. **IP reachability** in the paper means there is a usable path to the peer service. In a deployment a route can exist while filters still prevent the gRPC connection from opening.

Figure 1 distinguishes **L0 global**, **L1 national**, **L2 ISP island**, **L3 bridged**, and **L4 isolated**. The figure presents L0 as conceptual, marks L1–L3 as the Docker test scenarios, and places L4 outside the evaluation. In L4 a node can still take writes from reachable local clients, but cross-island replication requires an IP path.

On final slide 4, read the ladder as a set of operating conditions. **L1** leaves domestic reach available. **L2** can leave only connectivity within one ISP island. **L3** adds a usable two-uplink relay between islands. Ask what is reachable in each case before making a delivery claim. Near the start of the talk, distinguish the question about a real disruption from the testbed used to study it.

## Draw the network in three states

| State | Draw it | Explain it |
| --- | --- | --- |
| Exchange intact | `A1 → shared IX → B1`, with A2 inside island A. Include the bridge and both uplinks. | The shared exchange provides the direct inter-island path in the testbed. The bridge has an address on each island. |
| Exchange withdrawn | Cross out the IX paths. Trace `A1 → bridge uplink A → validating bridge → bridge uplink B → B1`. | A1 and B1 are still connected through the bridge. A2 remains on island A. The bridge relays accepted objects at the application level over gRPC. |
| Inbound blocked | Draw `B1 → reachable peer` for the request and `peer → B1` for the response on that connection. | B1 opens the outbound connection. Its missing records come back in the response. The scenario assumes a known reachable peer and working outbound access. |

The third state is a **different experiment** from the route-cut measurement. Ask two questions before tracing an arrow. **Who starts the connection?** **Which way does the content move?** For outbound pull, those arrows point in opposite directions. For an outbound push from the node that already has the object, both point toward the destination.

**Networking terms worth saying clearly.** An uplink here is the bridge’s connection to an island network. *Dual-homed* means the bridge is attached to both island networks and uses one address per island. The bridge binds an outbound connection to the source address of the chosen uplink. A firewall or carrier-grade NAT can block new inbound connections while allowing an outbound connection and its replies. The route withdrawal is a controlled Docker link change that removes the testbed’s direct path.

| Layer | What you point to in the figures | What can fail there |
| --- | --- | --- |
| IP reachability | The island networks, direct exchange, and bridge uplinks on slides 3, 4, and 9. | The exchange or an uplink goes down, or a filter rules out a needed endpoint. |
| Connection and RPC | HTTP from the client, gRPC between nodes, and the receiver’s outbound request on slides 7–8. | A listener is absent, inbound access is blocked, or a call hits a deadline. |
| Record delivery | Store, durable outbox, `Deliver`, stream, and backfill. | A peer is stalled, retry budget expires, or dependencies are missing. |
| Application admission | Original signed bytes, local rules, Merkle append, receipt. | A record is too old, malformed, duplicated, a replay, or unauthorized. A working TCP connection can still end in refusal. |

Figure 1 uses logical roles `C1`, `S1`, `S2`, and `S3`. The route-cut experiment in Figure 3 names concrete application nodes A1 and A2 on island A, B1 on island B, and the bridge. A forwarding arrow represents an exchange of signed application records. The relay receives and verifies records before it makes its own outbound delivery. It is the surviving IP paths that carry those RPCs.

## Trace one certificate–community–post chain

Use a concrete example while pointing to slides 7 and 8.

1. **Create and sign.** A client signs a canonical envelope on the device and submits it over HTTP to its island node. The envelope includes a version, message plane and domain, author key and algorithm, optional parent, scope, timestamp, nonce, priority, payload, and anti-abuse fields. The example chain contains the author certificate, a community record, and a post that needs those prerequisites.
2. **Admit locally.** A1 checks the original bytes, verifies signatures and prerequisites, applies the relevant authorization, and accepts the object if the checks pass. It stores the original bytes, updates local derived state, appends a Merkle leaf, and returns a signed receipt.
3. **Deliver.** Durable outbox work schedules sending to eligible peers. Over the bridge path, the relay checks envelopes, stores accepted objects, signs its own receipts, and schedules forwarding. B1 makes its own admission decision and stores the original signed records it accepts.
4. **Recover gaps.** A node can ask a known reachable peer for missing entries starting at a recorded position. Received bytes go through admission again. A duplicate of an already accepted object can return the stored receipt.
5. **Audit separately.** A client can retain an audit certificate and submit it to an independent audit-log service after admission. This activity sits outside the write path.

### Why the wire format matters

Canonical encoding gives a logical object one accepted wire representation under the protocol’s rules. The receiver parses and re-encodes the envelope and compares the bytes. Examples include ascending field order, minimal variable-length integer encodings, default omission, Unicode NFC, and rejection of unknown fields. It rejects a mismatch before decoding the payload. A sender can use a different implementation and still target the same bytes. Ed25519 authenticates the signed record under a public key. SHA-256 supplies a content identifier tied to the canonical encoding of fields 1–12. The content ID excludes the author signature, which the audit service verifies separately.

Distinguish three checks. **Canonical bytes** answer whether a record has the required representation. **Signature verification** checks who signed the bytes under the supplied key and whether they were altered. **Authorization and semantics** check whether that signed action is allowed and meaningful in the node’s current state. A valid signature alone grants no permission to perform the action.

### Admission stages to know for Q&A

| Stage | Checks or actions |
| --- | --- |
| Before stage 1 | HTTP rate limit. For gRPC `Deliver`, parse each frame and check the peer quota. Fetched responses enter the admission checks directly. |
| 1–7 | Size, parse, canonical re-encoding, then version, domain, plane, size, algorithm, and priority rules. |
| 8–12 | Clock window, signature and certificate, content-ID deduplication, and nonce replay checks. |
| 13 | Origin anti-abuse policy. Federated arrivals skip this origin-only check because the tokens are tied to the originating node’s secrets. |
| 14–15 | Authorization against derived local state and semantic validation. |
| 16–18 | Atomic storage of original bytes, update of derived state, Merkle append, and signed receipt. |
| 19 | Durable fan-out to eligible peers. |

A repeated copy of an identical accepted record is an idempotent retry. It returns the existing receipt. Reusing a nonce for a non-idempotent operation is replay. A storage uniqueness constraint prevents push and backfill from creating duplicate entries if they race. The receiver uses its own clock and accepts a time window from seven days before that clock to ten minutes ahead. This creates a real limit on history recovery after a long partition.

Slide 8 groups the same numbered procedure into **1–7 Check bytes**, **8–15 Verify record**, **16–18 Commit**, and **19 Enqueue**. Trace stage 13 inside the second block. Its local anti-abuse inputs differ from the shared checks. Then point to the lower diagram and explain how a fetched object reaches this same receiving-side pipeline.

## Store-and-forward and recovery

| Mechanism | How to describe it |
| --- | --- |
| `Deliver` | The caller pushes a batch of accepted envelopes to a peer. The receiving side still runs admission. |
| `StreamActivities` | The caller reads a finite snapshot from a durable cursor. A cursor records progress through the log. |
| `Backfill` | The caller fetches missed entries from a resumable log position. |
| Periodic pull | A node initiates outbound synchronization with known reachable peers. The default is two seconds. A listening node starts catch-up after two quiet intervals, four seconds. |
| Durable outbox | Separates acceptance from remote delivery. It drains in priority and sequence order. Per-peer, per-message-plane delivery leases keep a stalled connection from blocking other peers. |
| Bridge policy | Stores and validates before forwarding, binds the selected uplink source address, and applies quotas by source uplink, destination uplink, and priority. Its fan-out skips the supplying peer. |

Q&A detail from §III-C. The paper gives RPC deadlines of 5 seconds for control, 15 for delivery, and 30 for backfill. Failed deliveries use exponential backoff starting at 1 second and capped at 15 minutes. The node marks a delivery as a dead letter after the 13th failure. Uplink probes in the testbed run every 5 seconds with a 1.5-second timeout and a two-failure threshold. These are implementation settings. Discuss them separately from observed latency.

The current path selector filters peer endpoints by measured live scopes and endpoint backoff. It prefers the narrowest usable scope, such as ISP-local before national, and applies a same-ASN affinity within a scope. The selected uplink's source IP is bound to the outbound connection. This is application-level path selection over the existing IP routes. [Path selection implementation](../../backend/src/core/domain/transport/path-selection.ts) · [gRPC client](../../backend/src/adapters/outbound/grpc/federation-client.ts)

## Security and audit boundaries

- **Threats addressed.** The paper studies malformed inputs, replay, and a server later concealing an object it admitted. It also tests load and admission behavior under controlled conditions.
- **What the proof shows.** A server-signed receipt provides evidence of admission. A Merkle inclusion proof shows that the content ID appears in the tree represented by the signed tree head. The audit-log service independently checks the signatures and the proof and puts the verified certificate in its hash-chained store.
- **What a refusal leaves.** A rejection before admission produces no receipt. A node operator can decline to admit or forward an object. A receipt makes a statement about acceptance by its signer. Readers still depend on reachable nodes to obtain the content.
- **Log growth and split views.** Nodes provide locally generated consistency proofs over HTTP. Peers compare current heads with matching server keys and can flag a different root at an equal size or a smaller tree in a newer head. Automated peer verification of append-only growth, verification of peer tree-head signatures, distributed split-view detection, and automated cross-auditing remain open. [Submitted paper, Table I and §III-D](../../output/pdf/2056.pdf#page=3)
- **Network visibility and failure.** Operators can observe endpoint addresses and timing, and an allowlist can block gRPC. The paper makes no anonymity guarantee. Bridge failure or the loss of every IP path can halt cross-island delivery. Sustained denial of service and real shutdown deployment remain open evaluation questions. [Submitted paper, §VI](../../output/pdf/2056.pdf#page=6)
- **Transport confidentiality.** The current composed gRPC server and client use insecure credentials by default. Signed envelopes authenticate the signing key and preserve object integrity. Transport encryption and authenticated peer connections require a deployment configuration such as TLS. The paper does not measure that configuration or encryption overhead. [gRPC server](../../backend/src/adapters/inbound/grpc/federation.server.ts) · [gRPC client](../../backend/src/adapters/outbound/grpc/federation-client.ts) · [Composition](../../backend/src/composition/app.module.ts)
- **Key compromise and revocation.** The implementation checks a certificate at the envelope's creation time and rejects content created at or after a known revocation's effective time. A compromised key can generate signatures, and a partition can delay revocation information. The paper does not evaluate key-compromise recovery. [Signature and certificate checks](../../backend/src/core/domain/pipeline/signature.ts)

### Distinguish what is signed and what is proven

| Evidence | The precise question it answers |
| --- | --- |
| Author signature | Did the holder of the author signing key sign these bytes? Further admission checks decide whether the action is authorized. |
| Content ID | Which canonical object is being discussed? It is a digest and excludes the author signature, which has a separate verification step. |
| Node receipt | What accepted content did this particular node acknowledge? |
| Signed tree head | What tree root and size did the signing node attest to? |
| Merkle inclusion proof | Does this content ID appear under that particular signed root? |
| Consistency proof | Does a newer tree extend an earlier tree by appending entries? The paper distinguishes locally served proofs from automated peer verification. |

For backup slide 17, trace origin node → client → independent audit service. The first arrow is acceptance evidence returned to the client. The second is the client sending an audit certificate for verification after the write. One verified receipt can support a claim about one signer and one log state. Future retrieval and cross-observer consistency require separate evidence.

## What each of the 16 references contributes

The following map uses the submitted paper's reference numbering. The presentation selects nine essential works. Its reference numbers [1]–[9] correspond to manuscript references [1], [3], [4], [5], [8], [9], [11], [15], and [16], respectively. Use the manuscript's complete list for deeper study and follow-up defense questions.

Use the numbers as printed in `2056.pdf`. Slides 5 and 14 select references for the live talk. The remaining references support definitions and implementation decisions in the manuscript. The table describes how this paper uses the work. Only the minimal ActivityPub inbox is a measured external delivery baseline in the paper.

| Ref. | Work and underlying idea | Why it appears in paper #2056 |
| --- | --- | --- |
| [1] | OONI and Digitally Right document Internet disruptions during Bangladesh’s 2024 uprising and analyze network measurements. [The Longest Silence](https://ooni.org/post/2025-bangladesh-report/) | Motivates uneven restriction of connectivity. The Docker experiment is a controlled model of partial reachability. |
| [2] | Bischof et al. study how to characterize Internet outages and shutdowns from network measurements. [Destination Unreachable](https://cseweb.ucsd.edu/~snoeren/papers/shutdown-sigcomm23.pdf) | Gives broader outage-measurement context for the research question. |
| [3] | Baltra et al. define Internet connectivity in terms of reachability to the core, including peninsulas and islands. [Reasoning About Internet Connectivity](https://arxiv.org/abs/2407.14427) | Supplies the vocabulary for the scenario on slides 3–4 and §I. |
| [4] | Snowflake uses temporary WebRTC proxies that clients discover through rendezvous infrastructure. [Snowflake](https://www.usenix.org/conference/usenixsecurity24/presentation/bocovich) | Illustrates proxy-based circumvention, a different operating model from independent forum nodes exchanging signed objects. |
| [5] | Anix studies blackout-resistant microblogging through device-to-device communication and message endorsement. [Anix](https://cs.uwaterloo.ca/~s4kamali/publications/anix/) | Provides mobile blackout context. Jagoo Bahee studies surviving IP paths between forum servers. |
| [6] | Rangzen studies anonymous broadcast through a delay-tolerant smartphone mesh. [Rangzen](https://arxiv.org/abs/1612.03371) | Shows another communication substrate and goal under blackouts. |
| [7] | Moby studies mobile anonymity using Internet access when available and ad-hoc links during blackouts. [Moby](https://petsymposium.org/popets/2022/popets-2022-0071.php) | Illustrates mobile ad-hoc operation and anonymity assumptions outside the measured server testbed. |
| [8] | ActivityPub specifies social federation, including delivery of activities to actor inboxes. [W3C ActivityPub](https://www.w3.org/TR/activitypub/) | Supplies the model for the paper’s purpose-built minimal push inbox. Mastodon is used separately for an object-size sample. |
| [9] | AT Protocol repositories publish signed commits over verifiable account records. [AT Protocol Repository Specification](https://atproto.com/specs/repository) | Gives an example of signing and replication centered on repository commits. |
| [10] | Nostr defines client-to-relay exchange of signed events. [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) | Gives an example of signed events and relays with a different system model. |
| [11] | Certificate Transparency uses Merkle proofs for inclusion and consistency. [RFC 6962](https://www.rfc-editor.org/info/rfc6962/) | §III-D and Table I refer to locally generated consistency proofs and distinguish what peer verification still needs. |
| [12] | Certificate Transparency v2 updates the log protocol and proof specification. [RFC 9162](https://www.rfc-editor.org/info/rfc9162/) | Adds authenticated-log context for §II. Jagoo Bahee’s implemented audit interface is described in §III-D. |
| [13] | PeerReview studies accountability with verifiable node histories. [PeerReview](https://haeberlen.cis.upenn.edu/papers/peerreview-sosp2007.pdf) | Places signed evidence and verifiable logs in distributed-systems context. |
| [14] | CoSi studies witnesses collectively signing an authority’s statement. [CoSi](https://dedis.cs.yale.edu/dissent/papers/witness-abs/) | Illustrates an accountability mechanism beyond the independent audit checks implemented here. |
| [15] | Bernstein et al. describe the Ed25519 signature design. [High-Speed High-Security Signatures](https://ed25519.cr.yp.to/papers.html) | Supplies the signature primitive for authenticating canonical envelope bytes. |
| [16] | Protobuf documentation explains why normal protobuf serialization lacks a canonical encoding. [Proto Serialization Is Not Canonical](https://protobuf.dev/programming-guides/serialization-not-canonical/) | Motivates the restricted wire profile and parse–re-encode byte comparison in §III-B. |

The defensible novelty claim is the **combination and evaluation** of byte-preserving admission, caller-driven catch-up, and a validating quota-controlled relay in surviving-IP federation. When asked why this is different from a named system, lead with the operating regime, what object is signed, who initiates exchange, or what evidence is retained. Numerical comparisons need matched conditions and denominators.

## Trace each research component to the implementation

These links point to the current repository. The submitted paper identifies which settings were used to obtain the published measurements. A checked-in feature or a current default by itself is implementation context.

| Component | What to find in the code |
| --- | --- |
| Envelope and signing | Fields and domains in [envelope.proto](../../proto/jagoo/v1/envelope.proto). Byte rules in [TypeScript canonical codec](../../packages/sdk-ts/src/core/canonical.ts), [Rust codec](../../crates/jb-core/src/canonical.rs), and [Python reference](../../tools/vectors/jb_reference.py). |
| Local ingress | HTTP entry point and shared `accept` call in [envelope controller](../../backend/src/adapters/inbound/http/envelope.controller.ts) and [ingress pipeline](../../backend/src/core/app/ingress.ts). |
| Node-to-node sync | The wire operations in [federation.proto](../../proto/jagoo/v1/federation.proto). Sending and recovery paths in [federation outbox](../../backend/src/core/app/federation-outbox.ts) and [federation sync](../../backend/src/core/app/federation-sync.ts). |
| Two-uplink relay | The validating relay and policy in [bridge relay](../../backend/src/core/app/bridge-relay.ts) and [bridge policy](../../backend/src/core/domain/transport/bridge-policy.ts). |
| Log and audit | Merkle primitives in [Merkle implementation](../../backend/src/core/domain/merkle.ts), evidence verification in [audit certificate](../../packages/sdk-ts/src/core/audit-certificate.ts), and independent intake in [audit-log server](../../services/audit-log/src/server.ts). The design rationale is recorded in [ADR 009](<../../Code Implementation/ADR-009-PORTABLE-AUDIT-CERTIFICATES.md>). |

## How the earlier material informed the final deck

- The earlier NSysS deck and figure workbench give a visual vocabulary for reachability, the 19-stage write path, bridge source binding, dependency ordering, and portable audit evidence. These ideas appear on slides **4, 7–9, 15, and 16**, with the submitted paper’s scope. [Earlier presentation](../Islands-of-Reach-Presentation.pdf) · [Figure workbench](../figures-draft.pdf)
- The extended literature review and comparison matrix help prepare follow-ups about mobile meshes, circumvention, and server federation. Their comparisons span different substrates, threat models, and measurement denominators. Use the submitted bibliography for live references. [Literature review](../../related-papers/literature_review.md) · [Comparison matrix](../../related-papers/comparison.md)
- The artifact notes explain development lessons such as per-peer delivery isolation and checking repeated controls. Use the submitted Results section for numbers and the final figures for what was measured. [Earlier artifact notes](../artifact.html)
