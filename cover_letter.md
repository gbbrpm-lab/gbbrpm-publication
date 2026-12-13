# Cover Letter

**Date:** December 13, 2026  
**To:** Editorial Board, *Reliability Engineering & System Safety* (Elsevier)  
**From:** John Cyril G. Espina (Corresponding Author), Glenn Mark R. Anino, Den Jester B. Antonio, John Jaybird L. Casia, Sophia Marie M. Flores, Junar A. Landicho, and Junrie Matias  
Department of Computer Science, College of Information Technology and Computing, University of Science and Technology of Southern Philippines, Cagayan de Oro City, Philippines; and Department of Computer Science, Caraga State University, Butuan City, Philippines  
**Email:** espina.johncyril@ustp.edu.ph  

---

Dear Editors,

We are pleased to submit our original research manuscript entitled **"Receiving-State Risk Brackets and Two-Stage Deterministic Certified Top-$k$ Screening on Directed Acyclic Graphs: A Pre-Registered Empirical Benchmark"** for consideration in *Reliability Engineering & System Safety*.

### Scientific Motivation and Significance
Evaluating and prioritizing downstream exposure across directed acyclic infrastructure, dependency, and reliability networks requires balancing tractability against shared-ancestry reconvergence distortion. While single-pass complement-product propagators (probabilistic-sum t-conorms / Leaky Noisy-OR) run in linear $O(|V|+|E|)$ time, they lack built-in ranking certificates when paths from uncertain common origins reconverge; conversely, per-target tree bounds and Monte Carlo simulation incur substantially higher computational cost.

Rather than claiming newly invented aggregation operators or correlation inequalities, this paper specializes the receiving-state bracket $M_j \le T_j \le \pi_j \le R_j \le H_j$ under explicit fail-closed assumptions (A1--A5), operationalizes it into **Two-Stage Deterministic Certified Top-$k$ Screening**, and evaluates it through a strictly pre-registered, version-frozen empirical benchmark (`v2.0.0-protocol-freeze`, commit `0b986e4`; held-out evaluation `v2.0.0-heldout-eval`, commit `76ae58c`).

### Key Verified Findings
1. **Zero violations across 4,316 primary scenarios (88.86 billion edge-trials), 48 independent $10^6$-trial precision audits, and 115 real-domain runs:** Every run satisfied $M_j \le T_j \le \pi_j \le R_j \le H_j$ and zero false top-$k$ certifications against both analytic brackets and non-repaired Hoeffding intervals.
2. **Substantial fixed-budget prioritization gains:** Across 2,880 held-out uniform DAG scenarios (240 independent graph replicates), single-pass GBBRPM ($R_j$) achieved mean top-$k$ selection regret of $0.0074$ ($f=0.20$), outperforming target-specific in-arborescence lower bounds $T_j$ ($0.1483$, winning $97.5\%$ of replicates), Abbe's DAG lower bound ($0.2968$, winning $98.3\%$), and clipped addition $H_j$ ($0.2889$, winning $100.0\%$), with a pooled interval-resolved reversal rate of $0.198\%$.
3. **Deterministic screening resolution and speedups:** Two-Stage Certified Screening lifted zero-Monte-Carlo deterministic candidate resolution from $47.5\%$ (Stage 1) to $78.9\%$ (Stage 2) at $f=0.20$, achieving solver-core aggregate wall-clock speedups (excluding shared graph preparation and initial Stage~1 sorting) of $2.00\times$ vs. full-graph $T_j$ and $18.6\times$ vs. vectorized `uint64` bit-packed $10^5$-trial Monte Carlo (replicate medians $2.24\times$ and $56.2\times$).
4. **Linear scalability and transparent unfavorable regimes:** The compressed sparse row (CSR) propagation kernel scaled near-linearly ($b=1.045$ sparse, $b=1.022$ dense; $\le 8.3$ KB peak heap), while zero-cost bracket width $W_{\max}$ flagged $100\%$ of evaluated reversal-prone scenarios. We transparently document unfavorable high-weight reconvergence ($w \in \{0.50, 0.75\}$), unresolved pairs ($13.30\%$), and strict Gate-A/Gate-B evidence boundaries across three non-pooled real topologies (DPWH urban drainage, npm `express@4.18.2`, and Caltech SoCal 28-Bus Component 2).

### Declarations
We confirm that this manuscript is original, has not been published elsewhere, and is not under consideration by any other journal. All seven authors have reviewed and approved the final version and declared no competing interests. All public code, frozen manifests, and reproducible benchmark pipelines are openly archived at `https://github.com/gbbrpm-lab/gbbrpm-experiments`, with restricted third-party infrastructure records transparently excluded under agency and dataset licensing terms.

Thank you for considering our manuscript. We look forward to the editorial review process.

Sincerely,  
**John Cyril G. Espina** (on behalf of all co-authors)  
Department of Computer Science, CITC  
University of Science and Technology of Southern Philippines
