# Decision records

The decisions that shape SilverSteps and what each one costs. They were written up on 24 December 2026 from the code and commit history.

| # | Decision | Status |
| --- | --- | --- |
| [1](#adr-1-compute-the-model-offline) | Compute the model offline | Accepted |
| [2](#adr-2-estimate-trips-with-a-gravity-model) | Estimate trips with a gravity model | Accepted |
| [3](#adr-3-never-treat-a-missing-tag-as-a-barrier) | Never treat a missing tag as a barrier | Accepted |
| [4](#adr-4-cut-every-town-from-one-map-extract) | Cut every town from one map extract | Accepted |
| [5](#adr-5-check-only-the-busiest-paths-with-photos) | Check only the busiest paths with photos | Accepted |
| [6](#adr-6-let-residents-correct-the-model-directly) | Let residents correct the model directly | Accepted |
| [7](#adr-7-ask-visitors-for-their-own-ai-key) | Ask visitors for their own AI key | Accepted, replaces a server key |
| [8](#adr-8-run-one-container-without-a-failover) | Run one container without a failover | Accepted, replaces a two-host setup |

## ADR 1: Compute the model offline

**31 October 2026**

- **Context.** Modelling the country needs a large map, several gigabytes of memory and a long run. The inputs change rarely.
- **Decision.** Run the pipeline by hand and commit its output as static JSON.
- **Consequences.** The server stays small, and the map works even when the API doesn't. In return, the repository holds about 70 MB of data, and an update means a new build and deployment.

## ADR 2: Estimate trips with a gravity model

**31 October 2026**

- **Context.** There is no open count of seniors on each footpath.
- **Decision.** Spread public population figures over blocks, then share trips by walking cost. Steps, roads and crossings cost more than plain distance.
- **Consequences.** Every path in the country gets a comparable number, with no personal data. In return, the numbers depend on assumed trip rates. The site labels them as modelled.

## ADR 3: Never treat a missing tag as a barrier

**31 October 2026**

- **Context.** OpenStreetMap records few benches, shelters and lights in Singapore. Flagging every gap in the map would measure the map, not the streets.
- **Decision.** Show a missing tag as "needs a field check". Flag missing seats and shelter only on the busiest quarter of paths, and shelter near transport.
- **Consequences.** The list stays short and easier to trust. In return, real problems on quieter paths are missed until someone reports them. Seats are still judged by the benches on the map, so a bench nobody mapped appears as a gap.

## ADR 4: Cut every town from one map extract

**31 October 2026**

- **Context.** The public Overpass service blocks bulk downloads.
- **Decision.** Download one Singapore extract and cut each town out of it.
- **Consequences.** A national build doesn't depend on a rate-limited service. In return, the maintainer downloads the file by hand, and each refresh needs a new copy.

## ADR 5: Check only the busiest paths with photos

**31 October 2026**

- **Context.** Photos show handrails, obstructions and shelter that maps rarely record. Each check costs money.
- **Decision.** Check the 30 busiest segments in each town. Use an answer only when its confidence is at least 0.6.
- **Consequences.** The money goes where most trips are. In return, photo-based barriers appear on a small part of the network, and photos can be years old.

## ADR 6: Let residents correct the model directly

**31 October 2026**

- **Context.** People who live there know when the model is wrong.
- **Decision.** Anyone can mark a barrier correct, wrong or missed, without an account. The newest verdict applies for everyone at once.
- **Consequences.** Corrections are instant and take a few taps. In return, one person can hide a real barrier, and there is no review. The published data itself never changes.

## ADR 7: Ask visitors for their own AI key

**18 December 2026**

- **Context.** The site is public. A server key would let any visitor spend the owner's credit.
- **Decision.** The browser sends the visitor's key with the request. The server uses it once and shares the finished summary with everyone.
- **Consequences.** There is no shared bill or server secret. In return, most visitors see only summaries that somebody else has made.

## ADR 8: Run one container without a failover

**31 October 2026**

- **Context.** An earlier version kept a backup copy on Firebase and switched to it with a Cloudflare Worker.
- **Decision.** Remove both. One container serves the site and the API.
- **Consequences.** There is one thing to deploy, and data lives in one place. In return, the whole site is down when that host is.
