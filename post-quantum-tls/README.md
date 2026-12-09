# The quantum argument is not about a date

[ ![Cover](https://pq.khaan.si/images/cover.png) ](https://pq.khaan.si)

Most arguments about post-quantum cryptography go wrong in the first minute. Someone asks when a large quantum computer will arrive, someone else guesses a year, and the discussion turns into a bet. That is the wrong question. The useful question is narrower: which of today's cryptographic assumptions would fail if such a machine existed, how much warning we would get, and what we can measure and change now while the answer is still uncertain.

## What is actually known

In 1994 Peter Shor published an algorithm that factors integers and solves discrete logarithms in polynomial time on a sufficiently large, fault-tolerant quantum computer. RSA depends on factoring being hard. Elliptic-curve Diffie-Hellman, including the X25519 key exchange used across much of the modern web, depends on a discrete-logarithm problem. Shor's algorithm does not make these systems a little weaker. Under its assumptions, it removes the hardness they rest on.

Grover's algorithm is different. It gives roughly a quadratic speedup for unstructured search. That affects symmetric cryptography and hash functions, but the standard response is comparatively simple: use longer keys and larger outputs. AES-256 does not collapse the way RSA and elliptic-curve key exchange would. Quantum computers do not break "encryption" as one undifferentiated thing. The distinction decides what to fix first.

The condition in Shor's result also matters. No machine available today can run it against deployed RSA or elliptic-curve keys. Current quantum computers are far too small and too noisy, and estimates of the physical qubits, error rates, and runtime needed for a cryptographically relevant machine vary widely. That uncertainty is real. It is not a reason to invent a date, and it is not a reason to assume the date is comfortably far away. An uncertain timeline argues for measuring exposure and reducing it where the cost is low.

## Recorded traffic changes the calculation

An adversary does not need a quantum computer today to collect ciphertext today. Storage is cheap. If encrypted traffic is recorded now and a capable machine appears later, the classical key exchange protecting that recording could be broken after the fact. This is usually called harvest now, decrypt later.

Whether that risk matters depends on how long the underlying data must remain secret. A password reset link expires in minutes. Medical records, legal files, source code, financial records, and trade secrets can remain sensitive for decades. Michele Mosca expressed the timing problem as an inequality: if the time data must stay secure, plus the time needed to migrate, exceeds the time until a cryptographically relevant quantum computer arrives, the migration is already late for that data. We do not know the last term. We can estimate the first two for our own systems.

## Standards have moved past speculation

In August 2024, NIST published [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), standardizing ML-KEM, a key-encapsulation mechanism based on module lattices. ML-KEM is not magic. Its security rests on mathematical problems currently believed to resist both classical and quantum attacks, and that belief remains subject to continued cryptanalysis. Explicit assumptions, public scrutiny, and conservative deployment: that is how cryptography normally works.

Conservative deployment is why hybrid key exchange matters. X25519MLKEM768 combines classical X25519 with ML-KEM-768 in TLS. The session key depends on both components. If ML-KEM were weakened by future research, the classical component still provides the protection we rely on today. If a future quantum computer breaks X25519, the ML-KEM component is intended to protect the recorded session. Hybrid design reduces a known future risk while keeping a familiar fallback.

Regulatory timelines reflect the same logic. [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/ipd) describes a transition in which classical public-key algorithms are deprecated around 2030 and disallowed around 2035 for federal use. Those dates are not predictions. They are planning deadlines, because inventories, procurement, software upgrades, certificate changes, and interoperability testing take years. PCI DSS requirement 12.3.3 likewise pushes organizations to inventory cryptographic systems and plan replacements. The obligation is not to panic. It is to know where the cryptography is.

## What we measured: 45 crypto and AI sites

We checked the public TLS configuration of 45 prominent crypto and AI websites: 30 exchanges and wallet services, plus 15 AI sites.

| Result | Count |
| --- | --- |
| Grade A | 4 |
| Grade B | 39 |
| Grade D | 2 |
| Hybrid post-quantum key exchange directly observed | 18 |
| Hybrid support inferred from serving configuration (labelled as inferred) | 25 |
| No hybrid group observed | 2 |

The two sites with no hybrid group were OKX, at 63/D, and MEXC, at 65/D. The strongest results, 15/A, were trezor.io, blockchain.com, mistral.ai, and claude.ai.

[ ![Leaderboard](https://pq.khaan.si/images/leaderboard.png) ](https://pq.khaan.si)

Those numbers need careful reading. A grade is not a safety certificate, and a public website is only one part of an organization's systems. The common remaining weakness was the classical certificate signature. That is expected at this stage: hybrid key exchange has spread faster than post-quantum certificate issuance. Still, the measurement tells us something concrete. Hybrid key exchange is no longer confined to research networks. Most of the sites we checked had already adopted it, or were served through infrastructure that supports it. The two D grades were large exchanges, where users reasonably expect security engineering to keep pace with the field.

## Measure, then fix

We cannot settle the arrival date of a cryptographically relevant quantum computer by rhetoric. We can check whether a domain negotiates hybrid key exchange today. We can inventory certificates and expiry dates. We can look for subdomains and API endpoints forgotten during a migration. We can repeat the check after a configuration change and see whether the result improved. Those are ordinary engineering measurements, and they are available now.

If you operate a public website, start there:

- **Free check:** run your domain at [pq.khaan.si](https://pq.khaan.si) and see where it stands.
- **Full report:** if the result is not clean, the paid report documents the findings as a starting point for remediation, with a later recheck so the fix can be verified rather than assumed.

No score should be treated as an official certification, and no tool can inspect systems it cannot see. A measured result is still better than a guess.

[ ![Check your domain](https://pq.khaan.si/images/cta.png) ](https://pq.khaan.si)

## References

- NIST, [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) (2024)
- NIST, [IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/ipd)
- P. Shor, "Algorithms for quantum computation: discrete logarithms and factoring" (1994)
- L. Grover, "A fast quantum mechanical algorithm for database search" (1996)
- M. Mosca, "Cybersecurity in an era with quantum computers" (2018)

The quantum computer that matters for Shor's algorithm is not here yet. Recorded ciphertext, if collected, is already here. Separate what is known from what is guessed, protect long-lived data first, adopt hybrid standards where they are available, and verify the result.

**Check your domain free: [https://pq.khaan.si](https://pq.khaan.si)**
