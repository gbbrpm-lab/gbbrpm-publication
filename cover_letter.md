# Cover Letter

**Date:** December 23, 2026  
**To:** Editorial Board, *Reliability Engineering & System Safety* (Elsevier)  
**From:** John Cyril G. Espina (Corresponding Author), Glenn Mark R. Anino, Den Jester B. Antonio, John Jaybird L. Casia, Sophia Marie M. Flores, Junar A. Landicho, and Junrie Matias  
Department of Computer Science, College of Information Technology and Computing, University of Science and Technology of Southern Philippines, Cagayan de Oro City, Philippines; and Department of Computer Science, Caraga State University, Butuan City, Philippines  
**Email:** espina.johncyril@ustp.edu.ph  

---

Dear Editors,

We are pleased to submit our original research manuscript entitled **"Receiving-State Risk Brackets and Two-Stage Deterministic Certified Top-$k$ Screening on Directed Acyclic Graphs: Theory and a Protocol-Frozen Empirical Benchmark"** for consideration in *Reliability Engineering & System Safety* (subscription / no-APC track).

### Scientific Motivation and Theoretical Contributions
Evaluating and prioritizing downstream exposure across directed acyclic infrastructure, software dependency, and reliability networks requires balancing tractability against shared-ancestry reconvergence distortion. Because exact single-node receiving-state inference under independent Bernoulli live-edge transmission is $\#\mathrm{P}$-hard (Valiant, 1979; Provan & Ball, 1983), classical reliability factoring branches in exponential $2^{|E|}$ state space while fixed-budget Monte Carlo simulation scales poorly for repeated screening. Conversely, single-pass complement-product propagators run in linear $O(|V|+|E|)$ time but lack formal ranking certificates when paths from uncertain ancestors reconverge.

Rather than claiming newly invented t-conorm operators or merely assembling established bounds, this manuscript explicitly separates classical foundations from four new theoretical and algorithmic results tailored to the receiving-state bracket $M_j \le T_j \le \pi_j \le R_j \le H_j$ (Proposition 1) and **Two-Stage Deterministic Certified Top-$k$ Screening** (Proposition 2):
1. **Exact Recursive Harris--FKG Error-Propagation Law & Sharp Topological Collapse (Theorem 1):** Establishes the exact local-plus-propagated upper-slack identity, an exact 2-branch reconvergent diamond identity $R_j - \pi_j = (1-B_j)\pi_u(1-\pi_u)u_1 u_2$ matching our real-domain drainage and npm residuals identically, and a three-tier topological collapse hierarchy.
2. **Exact Full-Tree Losslessness of Two-Stage Screening (Theorem 2):** Proves that restricting expensive per-target in-arborescence bounds $T_j$ strictly to the Stage-1 uncertified band $U_k^{(1)}$ produces the *exact same* certified partition $(I_k^{(2)}, O_k^{(2)}, U_k^{(2)}) = (I_k^{(T)}, O_k^{(T)}, U_k^{(T)})$ as full-graph $T_j$ screening for every $\epsilon \ge 0$---even when $\ell_{(k)}^{(2)} < T_{(k)}$ strictly---while cutting complexity to $O((1+|U_k^{(1)}|)(|V|+|E|) + |C|\log|C|)$.
3. **Zero-MC Deterministic Top-$k$ Regret Certificate & One-Sided Margin Immunity (Theorem 3):** Links upper-bound and lower-bound slack asymmetry directly to fixed-budget top-$k$ selection regret and explains why $R_j$ achieves $20\times$--$40\times$ lower regret than tighter lower-bound rankers.
4. **Structural $\#\mathrm{P}$-Hardness Barrier & 6-Family Positioning Matrix (Remark 1 & Table 1):** Positions polynomial bound-space screening rigorously against reliability factoring/branch-and-bound, convex SAFE screening, Fagin TA/NRA, stochastic Hoeffding Races/LUCB, and influence maximization (CELF/MIA).

### Key Verified Empirical Findings (Protocol-Frozen `v2.0.0`)
All empirical benchmarks were pre-specified and protocol-frozen prior to held-out execution (`v2.0.0-protocol-freeze`, commit `0b986e4`; held-out outputs `v2.0.0-heldout-eval`, commit `76ae58c`; accompanied by a non-mutating reproducibility hygiene release `v2.0.1` preserving 35/35 frozen SHA-256 checks):
1. **Zero violations across 4,316 primary scenarios ($78.78\times 10^9$ primary stochastic edge-trials across 3,756 stochastic runs + 560 exact controls), 48 independent $10^6$-trial precision audits ($10.08\times 10^9$ edge-trials; $88.86\times 10^9$ combined), and 115 real-domain runs:** Deterministic bracket checks ($M_j \le T_j \le R_j \le H_j$), exact-control verifications, Abbe lower-bound checks, and nonempty unrepaired Hoeffding-interval checks recorded zero violations and zero false certifications (only 2 sampling-tail empty Hoeffding intersections at non-candidate source nodes across 3,756 runs, logged transparently without repair).
2. **Sustained fixed-budget prioritization advantage including hardest regimes:** Across 2,880 held-out uniform DAG scenarios (240 graph replicates), single-pass GBBRPM ($R_j$) achieved MC-estimated $f=0.20$ regret of $0.0074 \pm 0.0075$ (median $0.0050$; hardest $w\ge 0.50$ stratum mean $0.0194$), outperforming $T_j$ ($0.1483$; $0.4150$ at $w\ge 0.50$), Abbe's DAG lower bound ($0.2968$; $0.8645$ at $w\ge 0.50$), and clipped addition $H_j$ ($0.2889$; $0.8524$ at $w\ge 0.50$), with a pooled interval-resolved reversal rate of $0.198\%$.
3. **Lossless deterministic screening outperforming $10^5$-trial MC noise:** Two-Stage Screening lifted zero-MC candidate resolution from $47.5\%$ (Stage 1) to $78.9\%$ (Stage 2) at $f=0.20$, saving $47.5\%$ of candidate tree builds with zero lost certifications (solver-core aggregate speedups $2.00\times$ vs.\ full $T_j$ and $18.6\times$ vs.\ bit-packed $10^5$-trial MC; end-to-end single-call crossover at $|V|\ge 500$, reaching $2.67\times$ at $|V|=1{,}000$). Across the $468/2{,}880$ fully Stage-2-certified scenarios ($\mathrm{Regret}_k(R;\pi)=0$ exactly), $71/468$ ($15.2\%$) still suffered spurious boundary flips under $10^5$-trial MC.
4. **Linear scalability, out-of-sample $W_{\max}$ transfer, and explicit Gate-A/Gate-B boundaries:** The CSR propagation kernel scaled near-linearly ($b=1.045$ sparse, $b=1.022$ dense; $\le 8.3$~KB kernel heap excluding pre-built CSR arrays). No-extra-pass $W_{\max} \ge 0.10$ calibrated on dev (`100%` recall, `27.2%` cleared) transferred untouched to held-out (`100%` recall, `0` false negatives, `27.4%` cleared, `33.3%` precision). Three strictly non-pooled Gate-A domain instantiations (DPWH urban drainage design DAG, npm `express@4.18.2`, and Caltech SoCal 28-Bus Component 2 radial out-tree) confirmed Theorem 1 exactness alongside explicit Gate-B boundaries.

### Declarations and Editorial Compliance
We confirm that this manuscript is original, has not been published elsewhere, and is not under consideration by any other journal. All seven authors have reviewed and approved the final version, adhere strictly to the 14-role NISO/Elsevier CRediT taxonomy, and declare no competing interests. Mandatory Funding, Generative AI disclosure, Competing Interest, and Data and Code Availability statements are included in the manuscript, and the Abstract strictly complies with the $\le 250$-word limit. All public code, frozen manifests, and reproducible pipelines are openly archived at `https://github.com/gbbrpm-lab/gbbrpm-experiments`, with restricted third-party infrastructure records transparently excluded under agency and dataset licensing terms.

Thank you for considering our manuscript. We look forward to the editorial review process.

Sincerely,  
**John Cyril G. Espina** (on behalf of all co-authors)  
Department of Computer Science, CITC  
University of Science and Technology of Southern Philippines
