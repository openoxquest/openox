# openox

# Proof of Useful Work Credits

## A Hybrid SHA-256 and Market-Driven Computational Consensus Mechanism for Bitcoin

**Version:** 0.1 — research proposal  
**Date:** 27 November 2026  
**Status:** Discussion draft; not a Bitcoin Improvement Proposal or a security-proven protocol.

## Abstract

Bitcoin secures its ledger through SHA-256 proof of work. Meanwhile, artificial intelligence, scientific computing and engineering generate demand for large-scale computation. This paper proposes Proof of Useful Work Credits (PoUWC), a hybrid mechanism in which customers submit computational jobs to a public marketplace and pay fees in bitcoin. The first worker to deliver a verified solution receives the fee and, subject to a separate computational-hardness proof, earns a credit redeemable against the SHA-256 difficulty of a future block. Conventional mining remains available, and useful computation is performed asynchronously rather than on the critical path of block production. The proposal distinguishes correctness proofs from proofs of costly computation, specifies a candidate credit lifecycle and target adjustment rule, and identifies security, incentive and decentralisation requirements. A mining-pool prototype can test the marketplace without modifying Bitcoin consensus; actual difficulty discounts require a hard fork. The central open problem is establishing a defensible exchange rate between heterogeneous useful computation and fresh, chain-bound cryptographic work.

**Keywords:** Bitcoin, proof of work, proof of useful work, AI, matrix multiplication, distributed computing, computational marketplaces, consensus.

## 1. Introduction

Bitcoin's proof of work is designed to make block production costly while keeping verification inexpensive [1, 2]. The hashes attempted by miners are not normally marketable as computational results outside consensus, although their security function is economically valuable. AI workloads, by contrast, generate results that customers may independently purchase.

The migration of some mining infrastructure toward AI motivates a hybrid design, but does not imply hardware equivalence. SHA-256 ASICs are specialised for hashing; GPU and other tensor accelerators execute different operations and require different memory and networking arrangements. The overlap is principally in power, facilities, cooling and operational expertise.

The proposed system aims to connect these markets without eliminating SHA-256 mining. Customers pay in BTC, workers earn useful-work credits, and miners redeem those credits to obtain a bounded probability advantage when searching for a valid block. No separate monetary token is required.

### 1.1 Contributions and scope

- A public marketplace for customer-selected computation with BTC-denominated fees.
- An asynchronous, single-use credit ledger separated from the customer payment mechanism.
- A candidate hybrid mining rule that retains a conventional SHA-256 path.
- A threat model distinguishing commercial usefulness, computational hardness and consensus security.
- An incremental experimental roadmap that does not require changes to Bitcoin mainnet initially.

This paper presents a design hypothesis rather than a proof that any such credit can safely replace Bitcoin chainwork. It makes no claim of novelty over all prior research.

## 2. Background and related work

Nakamoto's design uses hash-based proof of work to order transactions and make competing histories expensive [1]. Bitcoin nodes validate block headers against a consensus target, and the network adjusts difficulty every 2,016 blocks toward a ten-minute mean interval [2]. The preferred valid chain is selected by cumulative work, not simply the number of blocks.

Proof of useful work (PoUW) explores computation whose output has independent value. Ofelimos develops a consensus protocol around a specially designed stochastic optimisation algorithm [3]. Komargodski, Schen and Weinstein investigate extracting proof-of-work certificates from arbitrary matrix multiplication, with small overhead relative to the underlying task under their stated assumptions [4]. A 2026 survey analyses the trade-offs involved in substituting useful tasks for cryptopuzzles [5].

PoUWC differs in its proposed asynchronous credit redemption: customer jobs need not finish at block boundaries, and a conventional hash-based mining path remains available. These distinctions do not establish that the construction is secure or that no prior system uses similar ideas.

## 3. System architecture

The system comprises five logical roles. A participant may occupy more than one role, including both customer and worker; the protocol cannot assume these identities are independent.

| Role | Responsibility |
|---|---|
| Customer | Specifies a workload and deposits a BTC fee |
| Marketplace | Publishes jobs, coordinates submissions and settlement |
| Worker | Executes computation and submits results and proof material |
| Miner | Performs SHA-256 mining and optionally redeems credits |
| Full node | Independently validates blocks, credits and consensus state |

```mermaid
flowchart TD
    C[Customer] -->|Job and BTC fee| M[Public marketplace]
    M -->|Publish task| W[Competing workers]
    W -->|Result and proof| V[Verification]
    V -->|Verified output| C
    V -->|BTC fee| W
    V -->|Eligible work certificate| L[Credit ledger]
    L -->|Single-use redemption| B[Hybrid SHA-256 mining]
    B --> N[Independent full-node validation]
```

A central platform is a reasonable starting point for task publication, scheduling, payment and dispute resolution. It must not be a trusted issuer of mainnet mining privileges. A consensus-grade version would require independently verifiable certificates, available proof data and permissionless registration or an explicitly acknowledged trust assumption. A platform signature alone is not sufficient.

## 4. Computational marketplace

### 4.1 Job specification

A canonical job manifest contains a protocol version, unique identifier, customer public key, input commitment, computation specification, arithmetic domain, output format, verification method, fee, submission deadline and resource limits. A cryptographic digest commits to the manifest. Input data and outputs may be stored off-chain, with authenticated commitments and a defined availability policy.

A customer funds an escrow or another agreed payment mechanism. The marketplace publishes the job. Workers submit output commitments and proofs. The first eligible submission under the marketplace's published ordering rule receives the fee after verification; otherwise the refund policy applies.

First arrival is observable by a central scheduler but is not objectively observable across a distributed network. A decentralised version must define a canonical ordering, such as inclusion in a ledger, and address censorship and front-running. Commit-reveal submissions may help prevent copying but introduce latency and withholding risks.

### 4.2 Task partitioning

Winner-takes-all execution can duplicate work: ten workers calculating the same deterministic output may produce only one useful result. Large matrix products should therefore generally be divided into independently verifiable tiles, with separate fees and credit eligibility for each tile. Search and optimisation problems may benefit from parallel exploration of distinct search regions instead.

### 4.3 Payment and delivery

Customer fees and mining credits are separate rewards. A correct answer can qualify for payment even if it does not qualify for a mining credit. On-chain Bitcoin payments or Lightning can support settlement, but neither automatically verifies arbitrary computation or guarantees fair exchange of private data. A prototype may use escrow and arbitration; trust-minimised delivery requires additional protocol design.

## 5. Verification of useful computation

### 5.1 Matrix multiplication

For matrices A and B over a finite field, the worker computes C = AB. Classical multiplication of square n-by-n matrices requires O(n³) arithmetic operations. Freivalds' verification technique checks whether A(Br) = Cr for an independently sampled random vector r, requiring O(n²) operations per trial [6]. For an incorrect product and uniform field-valued randomness over a field of size q, the acceptance probability is at most 1/q per independent trial.

The worker must commit to C before the verification challenge is chosen. Consensus verification additionally requires reproducible challenges with a soundness analysis accounting for adversarial grinding, or a suitable noninteractive proof. Floating-point GPU computations cannot simply be substituted for exact finite-field arithmetic: precision, rounding and hardware-dependent outputs require a separate deterministic specification. Fixed-point or quantised workloads are better initial candidates.

### 5.2 Correctness is not work

A valid output is not proof of fresh computational expenditure. A worker could copy an answer, reuse a cached result, choose easy inputs or submit a job whose solution is already known. A succinct proof that a computation is correct does not by itself establish that its prover incurred a specified cost.

A consensus-eligible workload therefore needs a separate proof-of-work certificate with a defensible hardness or resource-cost guarantee, even for adversarially chosen inputs. The matrix-multiplication research in [4] is a candidate direction, not a drop-in solution for this protocol. A design may use fresh challenges, input transformations and commitments to computation transcripts, subject to the applicable hardness assumptions and overhead analysis.

## 6. Useful work credits

A credit is a non-monetary, consensus-recognised claim to a bounded future mining discount. It is not a BTC-denominated balance and does not increase Bitcoin's monetary supply.

### 6.1 Candidate certificate

```json
{
  "version": 1,
  "job_commitment": "<hash>",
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

1. Register a committed job before its unpredictable challenge is available.
2. Execute the workload and produce a correctness proof and a separate hardness certificate.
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
| Self-funded or sham jobs | Independent hardness certificates; a BTC fee paid to oneself is not a security cost. Commercial usefulness cannot generally be proven objectively. |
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

A formal model should establish common-prefix, chain-growth and chain-quality properties under explicit bounds on adversarial SHA-256 and useful-work capacity, network delay, proof soundness, credit inventory and challenge manipulation. Until these results exist, PoUWC should not secure real monetary value.

## 9. Economic considerations

At a fixed target, miner i with hashrate h_i and bonus b_i has an approximate instantaneous share of block discoveries of:

$$s_i=\frac{h_i(1+b_i)}{\sum_j h_j(1+b_j)}.$$

This assumes independent hash attempts, stable bonuses and negligible propagation effects. Credit consumption, changes in difficulty and strategic deployment make realised rewards more complex.

A worker may earn a BTC customer fee and the expected incremental value of a mining credit. A rational worker compares these revenues with electricity, hardware amortisation, proof generation, communication and the opportunity cost of alternative AI work. Credits may subsidise customer prices, potentially stimulating demand. Conversely, subsidies may incentivise economically meaningless workloads or concentrate mining among vertically integrated firms.

A credit that is consumed only upon a winning block functions as a contingent asset, not as a guaranteed payment. Its value depends on future hashing capacity, expiry and competition. Pooling can reduce revenue variance but may increase concentration.

### 9.1 Energy implications

Useful work may substitute for some hashing at a given block-production target. It does not follow that total electricity consumption falls: profitable computation may induce new demand, and retargeting can offset initial hashing savings. Evaluation must separately measure useful output, total energy, redundant work, verification overhead and security cost. The goal is greater social or commercial value per resource consumed, not a guaranteed reduction in total consumption.

## 10. Experimental parameters

| Parameter | Initial simulation value |
|---|---|
| Credit lifetime | 2,016 blocks from registration |
| Maturity | 6 blocks after registration |
| Maximum expected hash reduction | 20% (bonus cap 0.25) |
| Transferability | Disabled |
| Workload | Public integer or finite-field matrix multiplication |
| Redemption | Single-use per chain history |
| Target interval | 600 seconds in economic simulation |

These are arbitrary starting values chosen for experimentation, not recommendations for production. The conversion factor k is deliberately unspecified because no defensible calibration has yet been established.

## 11. Implementation roadmap

### Phase 1 — Marketplace prototype

Build a public job API, BTC test payment mechanism, worker client, result verification and a database-backed credit ledger. Suggested components are a REST service, PostgreSQL, Python GPU workers and exact arithmetic kernels. Use Bitcoin Core regtest for payment integration. Credits at this stage have no Bitcoin consensus effect.

### Phase 2 — Mining-pool incentive experiment

A participating pool may allocate a bounded part of its own revenue to useful-work contributors. This changes contractual payouts, not Bitcoin block validity or the actual probability of discovering a valid block. Test pricing, demand, fairness, fraud resistance and proof cost with explicit participants' consent.

### Phase 3 — Independent consensus test network

Implement experimental credit registration, expiration, redemption and target validation on a private fork of Bitcoin Core or a standalone simulator. Use regtest for deterministic unit and integration tests; use a separate network or simulation for realistic retarget and adversarial behaviour. The initial prototype must clearly label any central certificate issuer as trusted and must not confuse it with a decentralised hardness proof.

### Phase 4 — Cryptographic and economic evaluation

Compare candidate hardness constructions, derive soundness and resource-cost bounds, analyse fork choice and test multiple adversarial strategies. Publish reproducible benchmarks and seek independent cryptographic review. Only if the design meets a defensible security threshold should a public experimental network be considered.

### Phase 5 — Bitcoin compatibility assessment

Actual acceptance of hashes above Bitcoin's current consensus target relaxes existing validation rules and therefore requires a hard fork. Existing full nodes would reject such blocks. A deployment would need broad ecosystem coordination and a consensus specification; this paper does not propose activation or presume community acceptance.

## 12. Evaluation methodology

Compare three baselines: pure SHA-256 mining, marketplace computation without credits, and hybrid mining. Use identical workload traces and documented hardware and cost assumptions. Measure:

- Correct outputs per joule, total energy and duplicate computation.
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

## 14. Conclusion

Proof of Useful Work Credits proposes a bridge between a BTC-denominated computational marketplace and conventional proof of work. Its distinguishing design objective is to let useful computation occur independently of block production and to redeem bounded evidence of that computation later. This would create a path for AI and scientific computing to participate in a hybrid mining economy while retaining SHA-256 hardware.

The marketplace and pool-level incentives can be tested today without changing Bitcoin. The consensus extension is substantially harder: proving a result correct is not the same as proving fresh costly work, and no safe exchange rate or fork-choice rule has been established here. The proposal should therefore be evaluated as an experimental research programme, not as a ready-to-deploy modification of Bitcoin.

## References

1. Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System*. https://bitcoin.org/bitcoin.pdf
2. Bitcoin Developer Guide. *Block Chain*. https://developer.bitcoin.org/devguide/block_chain.html
3. *Ofelimos: Combinatorial Optimization via Proof-of-Useful-Work — A Provably Secure Blockchain Protocol*. IACR ePrint 2021/1379; conference publication 2022. https://eprint.iacr.org/2021/1379
4. Komargodski, I., Schen, I., and Weinstein, O. (2025). *Proofs of Useful Work from Arbitrary Matrix Multiplication*. arXiv:2504.09971. https://arxiv.org/abs/2504.09971
5. *On Replacing Cryptopuzzles with Useful Computation in Blockchain Proof-of-Work Protocols* (2026). https://doi.org/10.1145/3828717
6. Freivalds, R. (1979). *Fast Probabilistic Algorithms*. Mathematical Foundations of Computer Science 1979, LNCS 74, pp. 57–69. https://doi.org/10.1007/3-540-09526-8_5
