# openox
# Distributed Proof of Useful Work Credits

## A Market-Driven Distributed Computing Infrastructure for Hybrid Bitcoin Consensus

**Version:** 0.2 — research proposal  
**Date:** 27 November 2026  
**Status:** Discussion draft; not a Bitcoin Improvement Proposal or a security-proven protocol.

## Abstract

Bitcoin secures its ledger through SHA-256 proof of work. Meanwhile, artificial intelligence, scientific computing and engineering generate demand for large-scale computation. This paper proposes Distributed Proof of Useful Work Credits (DPoUWC), a hybrid architecture in which customers submit large computational jobs to a public central registry and pay in bitcoin. The registry partitions jobs into smaller tasks, optionally encodes workloads from multiple customers, and assigns tasks randomly to eligible workers. Workers receive BTC payments for verified partial results and may earn separate, single-use computational credits redeemable for a bounded reduction in the expected SHA-256 work required to mine a future block. The registry aggregates partial results and delivers the original computation to customers. Random allocation reduces the opportunity for self-submitted, precomputed jobs to earn credits, but does not establish computational hardness. Accordingly, the design separates scheduling, result correctness, fresh-work proofs and consensus validation. It identifies the unresolved security problem of converting heterogeneous, banked computation into chain-bound mining privileges without trusting a central issuer. An incremental prototype can test distributed computation and pool-level incentives without changing Bitcoin; actual consensus discounts require a hard fork. No security proof or empirical performance claim is made.

**Keywords:** Bitcoin, proof of work, proof of useful work, AI, matrix multiplication, distributed computing, computational marketplaces, consensus.

## 1. Introduction

Bitcoin's proof of work is designed to make block production costly while keeping verification inexpensive [1, 2]. The hashes attempted by miners are not normally marketable as computational results outside consensus, although their security function is economically valuable. AI workloads, by contrast, generate results that customers may independently purchase.

The migration of some mining infrastructure toward AI motivates a hybrid design, but does not imply hardware equivalence. SHA-256 ASICs are specialised for hashing; GPU and other tensor accelerators execute different operations and require different memory and networking arrangements. The overlap is principally in power, facilities, cooling and operational expertise.

The proposed system aims to connect these markets without eliminating SHA-256 mining. Customers pay in BTC, workers earn useful-work credits, and miners redeem those credits to obtain a bounded probability advantage when searching for a valid block. No separate monetary token is required.

### 1.1 Contributions and scope

- A public central registry for BTC-funded jobs, deterministic decomposition, capacity-weighted random assignment and aggregation.
- Optional coded batching across independent customers and a separate challenge-dependent work-proof layer.
- An asynchronous, single-use credit ledger separated from the customer payment mechanism.
- A candidate hybrid mining rule that retains a conventional SHA-256 path.
- A threat model distinguishing commercial usefulness, computational hardness and consensus security.
- An incremental experimental roadmap that does not require changes to Bitcoin mainnet initially.

This paper presents a design hypothesis rather than a proof that any such credit can safely replace Bitcoin chainwork. It makes no claim of novelty over all prior research.

## 2. Background and related work

Nakamoto's design uses hash-based proof of work to order transactions and make competing histories expensive [1]. Bitcoin nodes validate block headers against a consensus target, and the network adjusts difficulty every 2,016 blocks toward a ten-minute mean interval [2]. The preferred valid chain is selected by cumulative work, not simply the number of blocks.

Proof of useful work (PoUW) explores computation whose output has independent value. Ofelimos develops a consensus protocol around a specially designed stochastic optimisation algorithm [3]. Komargodski, Schen and Weinstein investigate extracting proof-of-work certificates from arbitrary matrix multiplication, with small overhead relative to the underlying task under their stated assumptions [4]. Coded distributed computing studies how to partition and encode matrix workloads for distributed workers [7, 8].

DPoUWC differs in its proposed asynchronous credit redemption: customer jobs need not finish at block boundaries, and a conventional hash-based mining path remains available. These distinctions do not establish that the construction is secure or that no prior system uses similar ideas.

BOINC [5] provides an operational precedent for central project coordination and distributed execution, rather than a consensus-hardness mechanism.

## 3. System architecture

The system comprises five logical roles. A participant may occupy more than one role, including both customer and worker; the protocol cannot assume these identities are independent.

| Role | Responsibility |
|---|---|
| Customer | Specifies a workload and deposits a BTC fee |
| Registry | Accepts jobs, partitions and optionally encodes tasks, schedules workers, verifies results, aggregates outputs and coordinates settlement |
| Worker | Executes computation and submits results and proof material |
| Miner | Performs SHA-256 mining and optionally redeems credits |
| Full node | Independently validates blocks, credits and consensus state |

```mermaid
flowchart TD
    C[Customers: jobs and BTC fees] --> R[Public central registry]
    R --> P[Commit inputs and partition jobs]
    P --> E[Optional coded batching]
    E --> S[Randomised task scheduler]
    S --> W1[Worker A]
    S --> W2[Worker B]
    S --> W3[Worker C]
    W1 --> V[Partial result verification]
    W2 --> V
    W3 --> V
    V --> A[Decode and aggregate]
    A --> C
    V --> F[BTC settlement]
    V --> H[Separate hardness proof validation]
    H --> L[Consensus credit ledger]
    L --> B[Hybrid SHA-256 mining]
    B --> N[Independent full-node validation]
```

A central platform is a reasonable starting point for task publication, scheduling, payment and dispute resolution. It must not be a trusted issuer of mainnet mining privileges. A consensus-grade version would require independently verifiable certificates, available proof data and permissionless registration or an explicitly acknowledged trust assumption. A platform signature alone is not sufficient.

## 4. Computational marketplace

### 4.1 Job specification

A canonical job manifest contains a protocol version, unique identifier, customer public key, input commitment, computation specification, arithmetic domain, output format, verification method, fee, submission deadline and resource limits. A cryptographic digest commits to the manifest. Input data and outputs may be stored off-chain, with authenticated commitments and a defined availability policy.

A customer funds escrow or another agreed payment mechanism before scheduling. The registry commits to a job manifest, task decomposition, payment schedule and assignment epoch before the corresponding assignment randomness is revealed. A prototype may use signed, append-only registry logs; a consensus extension requires objectively verifiable commitments and data availability. Customer and worker identities are not assumed independent.

### 4.2 Matrix partitioning and aggregation

Let A and B be square n-by-n matrices over a specified exact arithmetic domain, with n = mb. Partition each into an m-by-m grid of b-by-b blocks. The required result is:

$$C_{ij}=\sum_{k=1}^{m} A_{ik}B_{kj}.$$

A task is defined by the triple (i,k,j) and computes P_{ikj} = A_{ik}B_{kj}. The registry sums the m partial products for each output block. There are m³ distinct multiplication tasks, each requiring b³ scalar multiplications under the classical algorithm, so the total arithmetic work remains n³, excluding aggregation and verification.

For n = 10,000 and b = 1,000:

| Quantity | Value |
|---|---:|
| Input blocks per matrix | 100 |
| Distinct multiplication tasks | 1,000 |
| Scalar multiplications per task | 1 billion |
| Total scalar multiplications | 1 trillion |
| Output blocks | 100 |
| Partial products per output block | 10 |
| Aggregation additions | 900 million |

With 100 equally capable workers and perfect scheduling, each completes ten tasks on average. Actual latency depends on network throughput, hardware, scheduling and retries. With four-byte field elements, naive transmission per task is 8 MB input and 4 MB output, or 12 GB total across 1,000 tasks before proof overhead. These are decimal units and assume no compression or caching. Repeated input tiles can be cached, but result reuse must not generate extra consensus credits. The scheduler should choose tile sizes based on compute-to-communication ratio, memory, latency and availability rather than a fixed universal size.

### 4.3 Randomised scheduling and eligibility

Workers register public keys and commit to availability and capacity before an assignment epoch. The registry commits the eligible task set and worker set, then derives a domain-separated scheduling seed from independently observable randomness. A future block hash is one candidate source, not a guaranteed unbiased beacon; block withholding and grinding require analysis. A deterministic weighted shuffle or publicly reproducible sampling algorithm assigns each task to an eligible worker, subject to resource requirements and capacity constraints.

For a prototype, use one active assignment per task with a deadline, acknowledgement and a retry rule. Reassign abandoned tasks after expiry. Only the canonical accepted attempt receives the task's credit entitlement. For critical or unreliable jobs, allow bounded redundancy, with explicit payment and no duplicate consensus entitlement. Worker result commitments precede verification randomness. The registry cannot choose a favourable assignment after inspecting the seed without violating the published commitment.

Under uniform sampling among N equally weighted workers, an attacker controlling a workers expects a/N of their self-submitted tasks. For M tasks with independent draws, the expected number is M a/N. Actual assignments may be dependent because of capacity and scheduling constraints; weighted allocation instead uses the attacker's fraction of eligible capacity. With 1,000 equal workers and ten attacker identities, the illustrative share is 1%, provided the identities represent distinct capacity. If the task fee budget is F and each task has equal fees, the expected fee paid to other workers is 0.99F under this model. This is not a guaranteed security cost: collusion, rebates, low fees, concentrated capacity and Sybil identities change the economics. The attacker may also share precomputed answers with other workers.

Capacity claims should be tested using fresh benchmarks, bonded assignments or measured throughput, not account counts. A benchmark is not proof of uniquely owned hardware; duplicated identities, rented hardware and delegation remain possible. The security model must bound aggregate adversarial capacity rather than assume identities correspond to independent people.

### 4.4 Optional coded batching across customers

Coded distributed matrix multiplication provides techniques for combining blocks into encoded worker tasks and recovering desired products from multiple evaluations [7, 8]. It may reduce sensitivity to stragglers and, with additional masking and explicit collusion assumptions, improve privacy. It is not automatically a proof of fresh computation.

A simple algebraic illustration over a finite field uses two unrelated jobs A₁B₁ and A₂B₂. Define P(x) = A₁ + xA₂ and Q(x) = B₁ + xB₂. Their product is:

$$P(x)Q(x)=A_1B_1+x(A_1B_2+A_2B_1)+x^2A_2B_2.$$

Three distinct evaluation points allow interpolation of the coefficients, recovering both desired products. Each assigned worker computes one encoded product. This basic example costs three products rather than two, introduces unwanted cross terms, and provides no privacy guarantee. It illustrates the trade-off rather than a recommended production code. If all coefficients are known, evaluation is cheap; a coalition can also exploit shared inputs. Practical codes should be selected for recovery threshold, encoding and decoding overhead, privacy and robustness. Randomized evaluation points, commitments and a separate hardness primitive must be analysed jointly.

Batch compatible jobs by arithmetic domain, tile shape and deadline. Avoid delaying latency-sensitive jobs merely to fill a batch. Public jobs are the initial scope; private workloads require explicit protections against the registry and colluding workers. Coded batching is optional and should be benchmarked against ordinary tiling.

### 4.5 Payment and delivery

Customer fees and mining credits are separate rewards. A correct answer can qualify for payment even if it does not qualify for a mining credit. On-chain Bitcoin payments or Lightning can support settlement, but neither automatically verifies arbitrary computation or guarantees fair exchange of private data. A prototype may use escrow and arbitration; trust-minimised delivery requires additional protocol design.

### 4.6 Registry state and auditability

A minimal job state machine is `FUNDED → COMMITTED → PARTITIONED → RUNNING → VERIFIED → DELIVERED`, with explicit cancellation, expiry and refund branches. A task proceeds through `QUEUED → LEASED → RESULT_COMMITTED → VERIFIED → SETTLED`; failed or expired leases return to the queue under a new attempt identifier. Credit eligibility is separate from task settlement. The registry publishes signed commitments to assignment epochs, task identifiers, accepted results and settlement summaries. Independent auditors must be able to reproduce assignment decisions for public jobs. Registry logs alone cannot establish consensus work; full nodes require independently checkable proof data and enforce issuance limits.

## 5. Verification of useful computation

### 5.1 Matrix multiplication

For matrices A and B over a finite field, the worker computes C = AB. Classical multiplication of square n-by-n matrices requires O(n³) arithmetic operations. Freivalds' verification technique checks whether A(Br) = Cr for an independently sampled random vector r, requiring O(n²) operations per trial [6]. For an incorrect product and uniform field-valued randomness over a field of size q, the acceptance probability is at most 1/q per independent trial.

The worker must commit to C before the verification challenge is chosen. Consensus verification additionally requires reproducible challenges with a soundness analysis accounting for adversarial grinding, or a suitable noninteractive proof. Floating-point GPU computations cannot simply be substituted for exact finite-field arithmetic: precision, rounding and hardware-dependent outputs require a separate deterministic specification. Fixed-point or quantised workloads are better initial candidates.

### 5.2 Correctness is not work

A valid output is not proof of fresh computational expenditure. A worker could copy an answer, reuse a cached result, choose easy inputs or submit a job whose solution is already known. A succinct proof that a computation is correct does not by itself establish that its prover incurred a specified cost.

A consensus-eligible workload therefore needs a separate proof-of-work certificate with a defensible hardness or resource-cost guarantee, even for adversarially chosen inputs. The matrix-multiplication research in [4] is a candidate direction, not a drop-in solution for this protocol. A design may use fresh challenges, input transformations and commitments to computation transcripts, subject to the applicable hardness assumptions and overhead analysis.

### 5.3 Random rows, columns and noise: limits of simple challenges

A natural idea is to append an unpredictable row r and column s after the original matrices are committed:

$$\begin{pmatrix}A\\r\end{pmatrix}\begin{pmatrix}B&s\end{pmatrix}=\begin{pmatrix}AB&As\\rB&rs\end{pmatrix}.$$

A worker who already knows AB needs only 2n²+n scalar multiplications for the new entries, compared with n³ for the classical original product. At n = 10,000 this is approximately 0.02% of the original work. Freshness of the complete result therefore does not imply freshness of the original computation.

Adding dense random matrices R and S changes every element:

$$(A+R)(B+S)=AB+AS+RB+RS.$$

However, recovering AB by explicitly computing the correction terms may be more expensive than the original calculation. Rank-one masks R = uvᵀ and S = xyᵀ make the correction terms cheap, but they also allow someone knowing AB to calculate the masked product cheaply. Random permutations, invertible changes of basis and simple task shuffling likewise cannot be assumed to provide hardness merely because outputs look different.

### 5.4 Proposed fresh-work interface

The registry should distinguish three independent checks:

1. Assignment validity: a worker was entitled to an attempt under the committed scheduling rule.
2. Result correctness: the returned partial result is valid and can be aggregated into the customer's solution.
3. Work eligibility: a separate cryptographic proof meets a specified, challenge-dependent resource-hardness criterion even for adversarially chosen inputs and available preprocessing.

A task commitment binds the job, indices or encoding parameters, arithmetic domain and input commitments. A later challenge binds the task, worker key, epoch and recent chain anchor using a domain-separated hash with canonical encoding. The exact proof primitive is deliberately left open; [4] offers a relevant starting point. Merely wrapping a cached answer in a fresh signature or hashing it with a new seed is not sufficient. The proof construction must specify which precomputation, memory, hardware and collusion assumptions are permitted, how successes scale with effort, and how verification remains economical. Proof generation, scheduling randomness and verification randomness are distinct protocol roles.

If no suitable hardness construction is available, the task can still earn BTC payment, but it must not earn consensus-recognised credits. The registry's ability to validate a correct answer is not authority to lower Bitcoin difficulty.

## 6. Useful work credits

A credit is a non-monetary, consensus-recognised claim to a bounded future mining discount. It is not a BTC-denominated balance and does not increase Bitcoin's monetary supply.

### 6.1 Candidate certificate

```json
{
  "version": 1,
  "job_commitment": "<hash>",
  "task_commitment": "<hash>",
  "assignment_epoch": 42,
  "challenge_commitment": "<hash>",
  "proof_scheme": "<versioned scheme>",
  "output_commitment": "<hash>",
  "proof_commitment": "<hash>",
  "anchor_block": "<hash>",
  "owner_public_key": "<public key>",
  "work_units": 1000,
  "expiry_height": 12016,
  "nonce": "<unique value>"
}
```

The fields and example values are illustrative. A hash of proof material does not replace the proof itself: validating nodes need the relevant data. Credit identifiers must commit to canonical encodings, chain domain, job, challenge and owner.

### 6.2 Lifecycle

1. Register a committed job and canonical task entitlement before its unpredictable assignment and work challenge are available.
2. Execute the assigned workload and produce a correctness proof and a separate hardness certificate. Bind the proof to the task, owner and challenge; prevent multiple credits for the same entitlement or proof.
3. Register the certificate on the experimental chain; nodes independently verify eligibility.
4. After a configurable maturity period, the owner may bind the credit to a candidate block and authorise redemption.
5. A successfully accepted block consumes the selected credits in that chain's state.
6. Unspent credits expire at a specified height. Reorganisations roll back state consistently; credits anchored to abandoned blocks become invalid on the new branch.

Credits should initially be non-transferable at the protocol level, although private-key sales and contractual delegation cannot be eliminated completely. Single-use accounting prevents repeated redemption on one history; it does not by itself prevent reuse across competing histories.

## 7. Hybrid proof of work

### 7.1 Conventional mining

Let T be the baseline target, and H the unsigned integer represented by the double SHA-256 hash of a candidate header under Bitcoin's encoding rules. Conventional validity requires H ≤ T. Assuming uniformly distributed hashes, the success probability per attempt is (T+1)/2²⁵⁶, and the expected number of attempts is:

$$W(T)=\frac{2^{256}}{T+1}.$$

### 7.2 Credit-assisted mining

Let b be a nonnegative dimensionless bonus derived from redeemed credits by a deterministic consensus rule. The candidate effective target is:

$$T_{eff}=\min(T_{limit},\lfloor (T+1)(1+b)\rfloor-1).$$

The block is eligible if H ≤ T_eff, the credit proofs and authorisations are valid, and all other consensus rules hold. A conventional miner sets b = 0. The target limit is a protocol-defined upper bound. An implementation must use exact integer or rational arithmetic, not floating-point consensus calculations.

For an illustrative maximum 20% reduction in expected hashes, the maximum bonus is 0.25 (assuming the target limit does not bind):

| Bonus b | Probability multiplier | Expected hashes relative to baseline |
|---:|---:|---:|
| 0 | 1.00 | 100% |
| 0.10 | 1.10 | 90.91% |
| 0.25 | 1.25 | 80% |

A 25% increase in the success probability is therefore a 20% reduction in expected hashing, not a 25% reduction.

The candidate header must cryptographically commit to the selected credit identifiers and redemption authorisations, e.g. through a canonical coinbase commitment included in the Merkle root. A miner cannot attach credits after finding a hash. The baseline target and effective target must be unambiguously specified; leaving nBits as the baseline with an additional discount rule is one possible experimental design, not an existing Bitcoin rule.

### 7.3 Work accounting and exchange rate

The central challenge is credit pricing. Let U denote certified useful-work units and k a hypothetical conversion factor into expected SHA-256 work equivalents. A conservative candidate accounting constraint is:

$$kU \geq W(T)-W(T_{eff}).$$

This condition would require a certificate to cover at least the nominal hash-work shortfall. It is only an accounting hypothesis, not a security theorem. A FLOP, GPU-second, customer fee or measured joule cannot automatically be treated as an equivalent amount of adversarial chain-building cost. The conversion factor depends on cryptographic hardness, hardware, parallelism and the adversary's opportunity cost.

A candidate fork-choice score could use the integer form of expected hash work at T_eff plus a separately justified, bounded contribution from consumed certificates. Counting full baseline chainwork merely because a credit was presented would be unjustified. A useful-work contribution must not be counted both at issuance and redemption. Chain-specific challenges and an explicit analysis of alternative histories are essential before any such rule can be considered secure.

### 7.4 Difficulty adjustment

With physical hashrate h_i and bonus b_i for miner i, and ignoring target caps and network propagation, the aggregate block arrival rate is approximately:

$$\lambda=\frac{T+1}{2^{256}}\sum_i h_i(1+b_i).$$

Credit redemption can initially increase block frequency. A subsequent retarget toward the desired interval may raise baseline difficulty. However, the endogenous supply, expiration and strategic timing of credits can introduce oscillations. Simulations must assess whether the existing 2,016-block adjustment is suitable for the hybrid system. The model assumes miners maintain the stated bonus during the measurement interval; actual credits are finite and consumed by winning blocks.

## 8. Security and threat model

Assume adversaries can create arbitrary identities, coordinate customers and workers, choose inputs, operate mining pools, withhold blocks, buy hardware and exploit differences in computational cost. The protocol must not rely on honest marketplace operators or on customer demand remaining constant.

| Threat | Candidate mitigation and residual limitation |
|---|---|
| Self-funded or sham jobs | Random assignment limits direct self-awards under capacity assumptions; independent hardness certificates remain mandatory. Commercial usefulness cannot generally be proven objectively. |
| Sybil identities and assignment manipulation | Commit worker and task sets before randomness; use capacity-aware scheduling and audit retries. Identity count is not a security assumption. |
| Precomputed tiles and colluding customers | Challenge-dependent hardness proofs; coded batching may reduce simple shortcuts but is not sufficient. |
| Registry censorship or outage | Public logs, independent proof registration, optional competing registries; conventional SHA-256 path remains available. |
| Duplicate or overlapping task claims | Canonical task identifiers and single-use entitlements, with explicit rules for retries and encoded jobs. |
| Cached or copied answers | Fresh challenge, transcript binding and owner binding; correctness alone remains insufficient. |
| Easy or structured inputs | Hardness guarantees for adversarial inputs or exclusion of unsupported task classes. |
| Fraudulent central issuance | Independent node validation; no privileged issuer key in consensus. |
| Credit stockpiling | Expiration, maturity and bounded per-block redemption; these do not eliminate strategic accumulation. |
| Replay and alternative histories | Chain-domain separation, recent anchors and stateful consumption; fork-specific reuse requires formal analysis. |
| Proof-verification denial of service | Strict proof size, computation and per-block issuance limits; benchmark worst-case validation. |
| Front-running and censorship | Owner-bound proofs, explicit ordering and independent registration paths. |
| Hardware concentration | Evaluate minimum efficient scale, access to accelerators and private optimisation advantages. |
| Challenge manipulation | Analyse seed predictability, block withholding and grinding; a recent block hash is not automatically unbiased randomness. |
| Data confidentiality | Initially use public workloads; private inference requires additional privacy-preserving computation and proof mechanisms. |

A particularly important issue is that valuable work may be cheaper for an attacker in net economic terms than pure hashing because the attacker can sell its output. Customer revenue is desirable, but the security model must account for it. No percentage cap alone establishes a safe bound on attacks or finality.

### 8.1 Security objectives

A formal model should establish common-prefix, chain-growth and chain-quality properties under explicit bounds on adversarial SHA-256 and useful-work capacity, network delay, proof soundness, credit inventory and challenge manipulation. Until these results exist, DPoUWC should not secure real monetary value.

## 9. Economic considerations

At a fixed target, miner i with hashrate h_i and bonus b_i has an approximate instantaneous share of block discoveries of:

$$s_i=\frac{h_i(1+b_i)}{\sum_j h_j(1+b_j)}.$$

This assumes independent hash attempts, stable bonuses and negligible propagation effects. Credit consumption, changes in difficulty and strategic deployment make realised rewards more complex.

A worker may earn a BTC customer fee and the expected incremental value of a mining credit. A rational worker compares these revenues with electricity, hardware amortisation, proof generation, communication and the opportunity cost of alternative AI work. Credits may subsidise customer prices, potentially stimulating demand. Conversely, subsidies may incentivise economically meaningless workloads or concentrate mining among vertically integrated firms.

A credit that is consumed only upon a winning block functions as a contingent asset, not as a guaranteed payment. Its value depends on future hashing capacity, expiry and competition. Pooling can reduce revenue variance but may increase concentration.

A useful-work-only provider may not own ASICs. Initially non-transferable credits therefore require an arrangement with a participating mining pool or integrated operator to have economic value. Any delegation must bind the beneficiary and redemption authorization to prevent theft or double use; a pool-level revenue-sharing contract is simpler than introducing freely traded consensus credits. Credits may expire worthless, and BTC payments should not be contingent on a future mined block.

### 9.1 Energy implications

Useful work may substitute for some hashing at a given block-production target. It does not follow that total electricity consumption falls: profitable computation may induce new demand, and retargeting can offset initial hashing savings. Evaluation must separately measure useful output, total energy, redundant work, verification overhead and security cost. The goal is greater social or commercial value per resource consumed, not a guaranteed reduction in total consumption.

## 10. Experimental parameters

| Parameter | Initial simulation value |
|---|---|
| Credit lifetime | 2,016 blocks from registration |
| Maturity | 6 blocks after registration |
| Maximum expected hash reduction | 20% (bonus cap 0.25) |
| Transferability | Disabled |
| Workload | Public finite-field matrix multiplication |
| Initial tile size | 1,000 × 1,000 (benchmark alternative sizes) |
| Task allocation | Capacity-weighted random scheduling with committed epoch sets |
| Coded batching | Optional, disabled initially |
| Redemption | Single-use per chain history |
| Target interval | 600 seconds in economic simulation |

These are arbitrary starting values chosen for experimentation, not recommendations for production. The conversion factor k is deliberately unspecified because no defensible calibration has yet been established.

## 11. Implementation roadmap

### Phase 1 — Marketplace prototype

Build a public job API, BTC test payment mechanism, matrix tiler, worker registration, seeded scheduler, task leases and retries, result verification, aggregator and a database-backed experimental credit ledger. Add coded batching only after the baseline works. Separate payment eligibility from credit eligibility in the data model. Suggested components are a REST service, PostgreSQL, Python GPU workers and exact arithmetic kernels. Use Bitcoin Core regtest for payment integration. Credits at this stage have no Bitcoin consensus effect.

### Phase 2 — Mining-pool incentive experiment

A participating pool may allocate a bounded part of its own revenue to useful-work contributors. This changes contractual payouts, not Bitcoin block validity or the actual probability of discovering a valid block. Test pricing, demand, fairness, fraud resistance and proof cost with explicit participants' consent.

### Phase 3 — Independent consensus test network

Implement experimental credit registration, expiration, redemption and target validation on a private fork of Bitcoin Core or a standalone simulator. Use regtest for deterministic unit and integration tests; use a separate network or simulation for realistic retarget and adversarial behaviour. The initial prototype must clearly label any central certificate issuer as trusted and must not confuse it with a decentralised hardness proof.

### Phase 4 — Cryptographic and economic evaluation

Compare candidate hardness constructions, derive soundness and resource-cost bounds, analyse fork choice and test multiple adversarial strategies. Publish reproducible benchmarks and seek independent cryptographic review. Only if the design meets a defensible security threshold should a public experimental network be considered.

### Phase 5 — Bitcoin compatibility assessment

Actual acceptance of hashes above Bitcoin's current consensus target relaxes existing validation rules and therefore requires a hard fork. Existing full nodes would reject such blocks. A deployment would need broad ecosystem coordination and a consensus specification; this paper does not propose activation or presume community acceptance.

## 12. Evaluation methodology

Compare pure SHA-256 mining, marketplace computation without credits, and hybrid mining. Within the marketplace, compare winner-takes-all execution, deterministic tiling, random assignment and coded batching. Include attacker-controlled customers, cached tiles, shared answers, fake identities, biased scheduling and registry failures. Use identical workload traces and documented hardware and cost assumptions. Measure:

- Correct outputs per joule, total energy and duplicate computation.
- Task throughput, end-to-end job latency, input/output bandwidth, scheduler fairness, retries, straggler effects and aggregation overhead.
- Fraction of self-submitted tasks recovered by attackers versus their capacity share; false acceptance of cached or fabricated work proofs.
- Proof generation overhead, verification time and bandwidth.
- Block interval distribution, difficulty stability and stale-block rate.
- Credit issuance, redemption, expiry and concentration.
- Worker and miner profitability under varying BTC prices and customer demand.
- Adversarial chain-building cost and reorganisation probability under an explicit model.

Test zero-demand, sustained-demand and burst-demand periods; vary GPU/ASIC cost ratios, proof costs, credit caps and lifetimes. Publish code, seeds, configuration and raw results. No empirical performance or security results are claimed in this draft.

## 13. Open research questions

1. Can arbitrary commercially useful computations yield fresh, chain-bound hardness certificates at sufficiently low overhead?
2. How can heterogeneous computation be converted into a conservative consensus score without trusted price or hardware oracles?
3. Can credits be stored asynchronously without creating a cheap alternative-history advantage?
4. How should the protocol distinguish real economic demand from self-funded work, and does security actually require that distinction?
5. Can result confidentiality coexist with independent public proof verification?
6. What equilibrium emerges when customer revenue subsidises miners and the network adjusts difficulty?
7. Can a hybrid design preserve Bitcoin's validation accessibility and decentralisation?
8. How can random assignment remain auditable and Sybil-resistant without giving the registry consensus authority?
9. When does cross-customer coding improve economics or robustness enough to justify its overhead?
10. How should the system handle data availability and task retries without issuing duplicate credits?

## 14. Conclusion

Distributed Proof of Useful Work Credits proposes a bridge between a BTC-denominated computational marketplace and conventional proof of work. Its proposed registry decomposes, randomly assigns, verifies and aggregates customer workloads; optional coded batching combines compatible jobs. Its distinguishing design objective is to let useful computation occur independently of block production and to redeem bounded evidence of that computation later. This would create a path for AI and scientific computing to participate in a hybrid mining economy while retaining SHA-256 hardware.

The marketplace and pool-level incentives can be tested today without changing Bitcoin. The consensus extension is substantially harder: proving a result correct is not the same as proving fresh costly work, and no safe exchange rate or fork-choice rule has been established here. The proposal should therefore be evaluated as an experimental research programme, not as a ready-to-deploy modification of Bitcoin.

## References

1. Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System*. https://bitcoin.org/bitcoin.pdf
2. Bitcoin Developer Guide. *Block Chain*. https://developer.bitcoin.org/devguide/block_chain.html
3. *Ofelimos: Combinatorial Optimization via Proof-of-Useful-Work — A Provably Secure Blockchain Protocol*. IACR ePrint 2021/1379; conference publication 2022. https://eprint.iacr.org/2021/1379
4. Komargodski, I., Schen, I., and Weinstein, O. (2025). *Proofs of Useful Work from Arbitrary Matrix Multiplication*. arXiv:2504.09971. https://arxiv.org/abs/2504.09971
5. BOINC. *Berkeley Open Infrastructure for Network Computing*. https://boinc.berkeley.edu/
6. Freivalds, R. (1979). *Fast Probabilistic Algorithms*. Mathematical Foundations of Computer Science 1979, LNCS 74, pp. 57–69. https://doi.org/10.1007/3-540-09526-8_5

7. Yu, Q., Maddah-Ali, M. A., and Avestimehr, A. S. (2017). *Polynomial Codes: an Optimal Design for High-Dimensional Coded Matrix Multiplication*. https://arxiv.org/abs/1705.10464
8. Yu, Q., and Avestimehr, A. S. (2020). *Entangled Polynomial Codes for Secure, Private, and Batch Distributed Matrix Multiplication: Breaking the “Cubic” Barrier*. https://arxiv.org/abs/2001.05101

