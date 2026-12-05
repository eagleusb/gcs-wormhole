# GCS Wormhole | Technical concept

**Decision · 5 December 2026.** Build a small benchmark for one replayable bulk stream between two Compute Engine zones in Belgium (`europe-west1`). At 1 Gbit/s of sustained application payload, the direct path costs about $4.19/hour. Two example relay VMs, one shared private endpoint, 16 MiB objects and a minute of live storage model at $0.45/hour. This leaves $3.74/hour to pay for disks, control traffic, extra requests, observability and operation. At 10 Mbit/s the direct path is cheaper even before those extras. These are USD list-price estimates. No customer bill or GCP performance measurement was available.

## Where the need exists

Colin Percival's S3 Wormhole batches packets into objects and reads them in another availability zone. Its high throughput depends on concurrency, while buffering and object access add latency and jitter. The reusable idea is the regional object-store handoff. GCP charges the sending VM once per GiB across zones, so the AWS savings figure does not carry over. [Original design](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html) · [VPC pricing](https://cloud.google.com/vpc/network-pricing)

Start with asynchronous log segments, queue backfills or bulk shuffle partitions with a replayable source and a sink that can commit a batch idempotently. Keep request/response RPCs, synchronous database replication and transparent IP forwarding on the direct path. Confirm the application actually generates chargeable inter-zone bytes using its billing export and endpoint placement. If the producer can already write regional objects and the consumer can read them, use that integration directly. If zone-local placement, batching or compression removes the charge while preserving the workload's resilience and latency objectives, use that simpler baseline. A dedicated relay earns its keep when several existing bulk producers need the same delivery contract.

## Verified pricing

USD public list prices checked 5 December 2026. Assume private IPv4, one VPC, VMs in `europe-west1-b` and `europe-west1-c`, and a single-region `europe-west1` Standard bucket with a flat namespace. Price each direction's sent bytes once. Keep application-to-relay traffic zone-local. Reprice other locations, topologies and negotiated SKUs independently.

| Billable item | Rate or treatment | Source |
| --- | --- | --- |
| Direct VM to VM | Same zone free, different zones in the region $0.01/GiB outbound. Inbound free. | [VPC pricing](https://cloud.google.com/vpc/network-pricing) |
| Sender VM to regional GCS, GCS to receiver VM | $0/GiB for both same-region data legs on the proposed path | [VM to Google service](https://cloud.google.com/vpc/network-pricing) · [GCS transfer within Google Cloud](https://cloud.google.com/storage/pricing#network-buckets) |
| Single object create, payload GET, delete | $0.005/1,000 Class A creates, $0.0004/1,000 Class B reads, free ordinary deletes. LIST is Class A. | [GCS operations](https://cloud.google.com/storage/pricing#operations-pricing) |
| Standard storage, Belgium | $0.02/GiB-month (about $0.000027397/GiB-hour), no minimum duration. Soft-deleted bytes also accrue charges. New buckets normally retain deleted objects for seven days. | [GCS storage](https://cloud.google.com/storage/pricing) · [Belgium storage rates](https://costfluent.com/tools/storage/gcp/europe-west1) · [Soft delete](https://docs.cloud.google.com/storage/docs/soft-delete) |
| Shared PSC forwarding rule for global Google APIs | $0.01/hour for one endpoint used by both relays, with no PSC per-GiB charge. Regional Google API endpoints have a separate data-processing tariff. | [PSC consumer pricing](https://cloud.google.com/vpc/network-pricing#private-service-connect) |
| Compute planning input | Two on-demand e2-standard-4 Linux VMs at $0.14743092/hour each. The benchmark must establish their throughput. | [General-purpose VM pricing](https://cloud.google.com/products/compute/pricing/general-purpose) · [Belgium USD rate](https://costfluent.com/tools/instances/gcp/e2-standard-4) |

## Break-even and sensitivity

Let V be delivered GiB/hour, S the **observed mean payload MiB per object**, T the average billable residence in hours including soft delete, and F incremental fixed dollars/hour. For one successful create and one GET per object and equal stored and delivered byte counts:

    direct $/hour = V × 0.01
    relay  $/hour = F + V × [(1024/S) × 0.0000054 + T × 0.000027397] + extras

Use actual GCS operation counts for retries, metadata and listing. Add control bytes at the inter-zone rate and measure disks, logging, idle hours and operator cost. For compressed streams, compare identical encoded bytes on the direct path. GiB is 2³⁰ bytes and network rates below are decimal.

| Sustained rate | Direct $/hour | Relay $/hour before extras | Hourly margin |
| --- | ---: | ---: | ---: |
| 10 Mbit/s | 0.042 | 0.306 | −0.264 |
| 100 Mbit/s | 0.419 | 0.319 | 0.100 |
| 1 Gbit/s | 4.191 | 0.450 | 3.741 |

Assumes F = $0.30486184/hour (two VMs plus one Google APIs forwarding rule), S = 16 and T = 1/60. Break-even is 31.58 GiB/hour, about **75.4 Mbit/s averaged across paid VM uptime**. A stream running at 1 Gbit/s for five minutes each hour averages only 83 Mbit/s if the endpoints stay up. At 1 TiB/month the entire avoidable direct fee is $10.24, versus about $223/month for two continuously provisioned VMs and one endpoint (730 h).

With 256 KiB mean objects, requests alone cost $0.02212/GiB. At 1 MiB they cost $0.00553/GiB, and at 16 MiB $0.000346/GiB. The request-only floor is about **566 KiB/object**. A 16 MiB cap does not guarantee a 16 MiB mean. At 100 Mbit/s a single stream needs about 1.34 s to fill that object. With a 250 ms flush deadline it accumulates only about 2.98 MiB. Seven days of retained deletes adds $0.00460 per delivered GiB, even when the consumer deletes immediately. Apply any required retention policy in the model and repeat the decision.

## Private endpoint for interconnection

**Storage path in the pilot.** Both relays share one Private Service Connect (PSC) endpoint in their VPC. Reserve a global internal IPv4 address and create a global forwarding rule targeting the `vpc-sc` Google APIs bundle, which includes Cloud Storage. Enable Private Google Access on each relay subnet for the internal-only VMs. The forwarding rule is global in scope. The benchmark bucket and both relay VMs are in `europe-west1`. [Google APIs endpoints](https://docs.cloud.google.com/vpc/docs/about-accessing-google-apis-endpoints) · [API bundles](https://docs.cloud.google.com/vpc/docs/private-service-connect-compatibility)

Configure each relay’s Storage client to use the endpoint-specific HTTPS hostname. For an endpoint named `wormhole`, the private DNS name is `storage-wormhole.p.googleapis.com`. Permit TCP 443 from the relay VMs to the endpoint IP and use the DNS hostname for certificate verification. Keep bucket IAM on the two workload identities. The endpoint provides private reachability, while IAM controls who can read or write an object. [Endpoint configuration and DNS](https://docs.cloud.google.com/vpc/docs/configure-private-service-connect-apis)

```mermaid
flowchart TD
    S["Sender · europe-west1-b"]
    R["Receiver · europe-west1-c"]
    E["Shared PSC endpoint · internal IP"]
    B["Cloud Storage · europe-west1 bucket"]
    S -->|HTTPS upload| E
    R -->|HTTPS read and delete| E
    E -->|Storage API| B
    S -.->|mTLS descriptors| R
    R -.->|Committed offsets| S
```

**Relay interconnection across separate VPCs.** If the relays belong to different VPCs, publish the receiver’s control port behind a regional internal passthrough Network Load Balancer and a PSC service attachment in `europe-west1` with a dedicated PSC NAT subnet. Accept the sender’s consumer project explicitly. The sender connects to a regional PSC forwarding rule in its own VPC using private DNS and mTLS. Return acknowledgements over that sender-initiated connection. Each relay uses a Google APIs endpoint reachable in its own VPC for object traffic. Budget for a second Google APIs endpoint if needed, the published-service endpoint ($0.01/hour plus consumer data processing on control bytes in both directions), and producer load-balancing charges. Price this variant separately from the one-VPC pilot. [Published services](https://docs.cloud.google.com/vpc/docs/about-vpc-hosted-services) · [PSC pricing](https://cloud.google.com/vpc/network-pricing#private-service-connect)

**Existing on-premises interconnect.** A client attached through Cloud Interconnect can use the Google APIs endpoint in the VPC hosting its VLAN attachment. Advertise the endpoint IP over the attachment’s Cloud Router BGP session and forward private DNS queries to Cloud DNS inbound forwarding. Account for the hybrid link and its data transfer separately. [Hybrid endpoint access](https://docs.cloud.google.com/vpc/docs/configure-private-service-connect-apis#access-endpoint-on-premises)

**Acceptance check.** From each relay, resolve the Storage hostname to the reserved IP, verify the HTTPS peer and exercise the sender’s create and receiver’s generation-pinned read/delete on a test object. Block access to the PSC IP for a test relay and confirm that its Storage request fails and queues for retry without switching to a public endpoint. Reconcile one Google APIs forwarding-rule hour per elapsed pilot hour and include DNS and Service Directory charges where applicable.

## How a batch crosses zones

All GCS operations below use the shared PSC endpoint. Dashed messages between the relays carry only an object reference or an acknowledgement. Both VMs and the single-region Standard bucket are in `europe-west1`.

```mermaid
sequenceDiagram
    box Zone europe-west1-b
        participant P as Replayable source
        participant S as Sender relay
    end
    participant G as Regional GCS bucket
    box Zone europe-west1-c
        participant R as Receiver relay
        participant D as Destination sink
    end
    P->>S: Supply records and retain them for replay
    S->>G: Upload a sealed batch
    G-->>S: Confirm object generation
    S-->>R: Announce key, generation, offsets and checksum
    R->>G: Read that exact generation
    G->>R: Return batch payload
    R->>D: Verify and apply contiguous records
    D-->>R: Confirm durable commit through offset
    R-->>S: Acknowledge committed offset
    S->>P: Advance source checkpoint
    R->>G: Delete committed generation
```

If an acknowledgement is lost, the sender announces the batch again. The receiver checks the sink’s committed offset and can acknowledge a duplicate even after deleting the object. Only the small relay-to-relay messages incur the direct inter-zone transfer rate on this path.

## Proposed delivery contract

Deploy a sender beside the producer and a receiver beside the sink. Bind the data intake to the local workload. Use a dedicated regional bucket with uniform bucket-level access, public access prevention, versioning off and explicit soft-delete duration. Use zero only for disposable transit copies backed by a replayable source where policy permits. Use the shared PSC endpoint for all Storage operations. Configure only the two relay identities to exchange control messages on their internal addresses over mutually authenticated TLS. Use workload service accounts for GCS and grant sender create/get and receiver get/delete on the dedicated bucket. A separate operator identity handles reconciliation. [Private Google Access](https://docs.cloud.google.com/vpc/docs/private-google-access) · [Object preconditions](https://docs.cloud.google.com/storage/docs/request-preconditions)

1. **Seal.** Consume one ordered source partition. Form a versioned batch with stream ID, source epoch, first and last offset, length, record framing and checksum. Flush at 16 MiB or at a configurable latency deadline. Persist the batch descriptor and its source offsets before upload. A replay must preserve the same batch boundaries and contents. Keep source records until acknowledged.
2. **Publish.** Create an immutable object named from stream, epoch and offset range using `ifGenerationMatch=0`. Store the returned generation in the sender journal. If the create result is ambiguous, read metadata and verify the checksum and length before adopting an existing generation. Stop the stream on a mismatch. Issue a small direct control descriptor containing the stream, offsets, object key, generation, length and checksum after upload success.
3. **Consume.** Fetch the named generation and verify framing, bounds and checksum. Allow parallel fetches with a bounded reorder window. Deliver contiguous ranges in sequence. Atomically persist the sink's output and committed offset in the same sink transaction, or use a sink with durable batch-key deduplication. Replayed descriptors below the committed watermark receive the same acknowledgement. A gap causes a retry request to the sender.
4. **Retire.** Return the highest contiguous committed offset over the control channel. The receiver may delete that generation once the sink has committed. If delete fails, retry independently. The sender advances the source checkpoint only after durable acknowledgement. After restart, exchange watermarks and reannounce outstanding descriptors from the journal. If a replacement sender loses the journal, fence the prior sender, obtain the sink watermark and start a fresh epoch from the retained source at the next offset. The sink deduplicates by stable source partition and offset across epochs.
5. **Bound failure.** Persist control state independently of the relay process. Cap queued bytes, in-flight objects and outstanding time per stream. Backpressure the producer when credits run out. Pause on expired source retention, permission failures, checksum conflicts or a gap that cannot be replayed. A periodic sweeper deletes orphan generations only after checking the sink watermark or proving the range can be regenerated. Set an alert on the oldest uncommitted range before source replay expires. Avoid a blind age-based delete on live work.

Use at-least-once transport and make sink idempotency an onboarding requirement. A source must survive loss of a relay zone for its advertised replay period. Add reverse delivery, if needed, as a second independent stream. General TCP or UDP tunnelling would require a separate latency study, packet loss/reordering contract and network security review.

## Implementation and decision test

| Stage | Work | Evidence required to proceed |
| --- | --- | --- |
| 1. Qualify one real stream | Attribute seven representative days of inter-zone billed usage to a source and sink. Record paid uptime, bursts, replay window, acceptable p99 lag and ability to consume GCS directly. | Identified owner and enough avoidable spend to pay for compute and operation. Stop if ordinary object handoff or locality already meets the need. |
| 2. Build the minimum path | Implement batch envelope, journal, generation-pinned reads, committed-offset acknowledgements, metrics and a sink adapter. Test restart at each write/ack boundary, duplicate descriptors, missing objects and sink unavailability. | Full input/output digest and offset sequence match after replay. Queues stay within configured bounds during an outage. |
| 3. Compare in Belgium | Run identical direct and relay workloads in the same zones with the same encoding and sink. Sweep 10, 100 and 1,000 Mbit/s, partial/full batches, burst and idle periods. Record delivered GiB, operation counts, object size, live/deleted byte-hours, CPU, backlog and p50/p95/p99 end-to-end lag. | Match Cloud Billing export by test project, SKU and interval after charges appear. Include the PSC forwarding rule, DNS, Service Directory, disks, control bytes, logging, compute and retries. Investigate any unexpected network SKU before extrapolating. |
| 4. Decide and roll back | Proposed pilot gate is ≥30% lower all-in cost per delivered GiB at the measured workload duty cycle, p99 within the stream owner's stated budget, and zero missing or double-applied records after crash/replay. | If any gate fails, stop new batches, drain or replay from the sink watermark, then switch the producer back to direct delivery. Tear down experimental resources after accounting for retained objects. |

The primary unknown is the joint distribution of object fill, duty cycle and tolerated lag. Benchmark those on the candidate stream before funding a production implementation.
