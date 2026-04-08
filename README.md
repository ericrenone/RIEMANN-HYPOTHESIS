# RIEMANN HYPOTHESIS

**The Spectral Architecture of the Critical Line: TH$(a,d)$ as a Hilbert-Pólya Programme for Collective Intelligence**

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone

---

> "It is very probable that all roots are real. Of course one would wish for a rigorous proof of this; I have for the time being, after some fleeting vain attempts, provisionally put aside the search for such, as it appears dispensable for the immediate objective of my investigation." — B. Riemann, "Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse," Monatsberichte der Berliner Akademie, 1859

> "The Fisher information matrix defines a Riemannian metric on the space of probability distributions." — C. R. Rao, Bull. Calcutta Math. Soc. 37, 81–91, 1945

> "The natural gradient method is invariant to any smooth and invertible reparameterization of the model." — Y. Ollivier, Inf. Inference 4(2), 108–153, 2015; after Amari 1998

---

## I. The Problem

The Riemann Hypothesis states that every non-trivial zero $\rho$ of the Riemann zeta function

$$\zeta(s) = \sum_{n=1}^{\infty} n^{-s} = \prod_{p \text{ prime}} (1 - p^{-s})^{-1}, \quad \text{Re}(s) > 1$$

satisfies $\text{Re}(\rho) = 1/2$. Posed by Riemann in 1859, it remains the deepest open problem in mathematics. Its resolution would determine the precise error term in the Prime Number Theorem and settle hundreds of conditional results across number theory, algebraic geometry, and mathematical physics.

The hypothesis is equivalent to:

$$\pi(x) = \text{Li}(x) + O(\sqrt{x} \log x)$$

where $\pi(x)$ counts primes up to $x$ and $\text{Li}(x) = \int_2^x dt/\log t$ — the sharpest possible bound on prime distribution.

**Status (April 2026).** No proof is known. Over $1.2 \times 10^{13}$ zeros have been verified on the critical line (Platt and Trudgian, Math. Comp. 90, 2021). The de Bruijn-Newman constant satisfies $\Lambda = 0$ (Rodgers and Tao, Ann. Math. 193(1), 2021), confirming the zeros cannot be perturbed off the critical line by the heat equation. The hypothesis is widely believed true, and every serious approach has produced partial results rather than a proof.

---

## II. The Hilbert-Pólya Programme

The most physically motivated approach: find a self-adjoint operator $\hat{H}$ on a Hilbert space whose eigenvalues are the imaginary parts of the non-trivial zeros. Self-adjointness forces real eigenvalues, which forces $\text{Re}(\rho) = 1/2$.

The programme originates with Pólya (c. 1912–1914, communicated to Landau; letter to Odlyzko, January 3, 1982) and was given spectral-theoretic substance by the Selberg trace formula (Selberg, J. Indian Math. Soc. 20, 47–87, 1956), which establishes a duality between the length spectrum of a Riemann surface and the eigenvalues of its Laplacian — structurally parallel to the explicit formulae relating primes and zeta zeros.

### The Frontier

**Yakaboylu (2024–2026).** arXiv:2408.15135, v15 (March 2026). Defines $\Lambda(s) := \Gamma(s+1)(1-2^{1-s})\zeta(s)$ and introduces a non-symmetric operator $R$ on $L^2([0,\infty))$ with spectrum

$$\sigma(R) = \left\{i(1/2 - \lambda) \mid \lambda \in Z_\Lambda \right\}$$

Constructs a positive semidefinite operator $\hat{W}$ intertwining $R_{Z_\zeta}$ with its adjoint: $\hat{W} R_{Z_\zeta} = R_{Z_\zeta}^\dagger \hat{W}$ with $\hat{W} \geq 0$. The positivity of $\hat{W}$ is Bombieri's refinement of Weil's positivity criterion (Bombieri, Ann. Scuola Norm. Sup. Pisa 27, 2000) and would enforce $\text{Re}(\rho) = 1/2$. The critical gap: self-adjointness of the constructed operator remains unproven. The operator $R$ is non-symmetric by construction; whether $\hat{W} \geq 0$ holds is the open question that encodes RH.

**Connes (2026).** arXiv:2602.04022. Comprehensive survey introducing an original contribution: extremizing a restriction of Weil's quadratic form (Weil, Comm. Sem. Math. Univ. Lund, 252–265, 1952) using only primes less than 13 yields approximations to the first 50 zeros with accuracies from $2.6 \times 10^{-55}$ to $10^{-3}$, all lying exactly on the critical line. Outlines a proof strategy based on convergence of zeros from finite to infinite Euler products. Identifies a connection between Weil's quadratic form and information theory.

**Guth and Maynard (2024).** arXiv:2405.20552. New large value estimates for Dirichlet polynomials provide the first improvement since Ingham (1940) on bounding the number of zeros with $\text{Re}(s) \neq 1/2$ near $\text{Re}(s) = 3/4$. Translates via standard machinery into improved estimates for primes in short intervals.

**Berry and Keating (1999).** The Connes-Berry-Keating operator $H_{\text{CBK}} = -i(x \frac{d}{dx} + \frac{1}{2})$ on $L^2(\mathbb{R})$ has formal eigenvalues corresponding to zeta zeros but lacks a well-defined domain producing the correct spectrum. Berry conjectured the operator should act on a space of functions invariant under $f(nx) = f(x)$ to produce logarithmic corrections matching the Riemann-von Mangoldt formula (Berry and Keating, in *Supersymmetry and Trace Formulae*, Springer, 355–367, 1999).

**Bender, Brody, and Müller (2017).** Phys. Rev. Lett. 118, 130201. Introduced a PT-symmetric Hamiltonian as a similarity transformation of $H_{\text{CBK}}$ restricted to $L^2[0,\infty)$, whose eigenvalues formally realize zeta zeros under physical conditions. Self-adjointness not established.

### The Common Gap

Every Hilbert-Pólya approach shares the same structural problem: constructing the operator is the easy part; proving self-adjointness on the correct domain is the hard part. Yakaboylu's $\hat{W} \geq 0$, Connes's trace formula, Berry-Keating's boundary conditions, and Bender-Brody-Müller's PT symmetry all encode RH into a positivity or self-adjointness condition that remains open. The encoding is not the proof. The proof is establishing the spectral property.

---

## III. The ERI Architecture and Its RH Content

### The Seed

The ERI programme begins from a single observation: the partition function $Z(X;\beta) = \int \exp(-\beta H(a;X))\,da$ is sharp-P-hard to compute exactly (Valiant, Theor. Comp. Sci. 8(2), 189–201, 1979; Jerrum and Sinclair, SIAM J. Comput. 22(5), 1087–1116, 1993). Intelligence — biological, artificial, collective — is the structure of bounded approximations to $Z$.

The Twisted Hessian Curve $\text{TH}(a,d): aX^3 + Y^3 + Z^3 = dXYZ$ (Bernstein and Lange, LATINCRYPT 2015, LNCS 9230, 269–294) provides the algebraic substrate. It is a genus-1 curve — an elliptic curve — defined over $\mathbb{Z}$, carrying a group law with unified addition formula (no exceptional cases), an automorphism group $|\text{Aut}(\text{TH})| = 12$, and three-torsion $\text{TH}[3] \cong (\mathbb{Z}/3\mathbb{Z})^2$.

### What TH$(a,d)$ Contributes to the RH Landscape

**The scheme over $\text{Spec}(\mathbb{Z})$ (GROTHENDIECK).** TH$(a,d)$ as a scheme (Grothendieck, EGA I, 1960; Hartshorne, *Algebraic Geometry*, Springer, 1977) has fibers at every prime:

$$|\text{TH}(\mathbb{F}_p)| = p + 1 - a_p$$

where $a_p = \text{Tr}(\phi_p | H^1_{\text{ét}})$ is the trace of Frobenius (Milne, *Étale Cohomology*, Princeton, 1980). The Hasse bound $|a_p| \leq 2\sqrt{p}$ — the Riemann Hypothesis for curves over finite fields — was proven by Hasse (1936) for elliptic curves and by Deligne (Publ. Math. IHÉS 43, 273–307, 1974) in full generality.

The motive $h(\text{TH}) = h^0 \oplus h^1 \oplus h^2$ decomposes with $h^1$ carrying all non-trivial structure: Frobenius eigenvalues $\alpha_p, \bar{\alpha}_p$ with $|\alpha_p| = \sqrt{p}$, the L-function $L(\text{TH}, s) = \prod_p (1 - a_p p^{-s} + p^{1-2s})^{-1}$, and the Sato-Tate distribution of $\theta_p = \arg(\alpha_p)$ (proven: Barnet-Lamb, Geraghty, Harris, Taylor, Publ. Math. IHÉS 113, 171–239, 2011).

The Weil conjectures for TH$(a,d)$ are proven theorems:

| Conjecture | Statement | Status |
|---|---|---|
| Rationality | $Z(\text{TH}, t) = \frac{1 - a_p t + pt^2}{(1-t)(1-pt)}$ | Proven (Weil 1949) |
| Functional equation | $Z(\text{TH}, 1/pt) = \pm p^{\chi/2} t^\chi Z(\text{TH}, t)$ | Proven |
| Riemann Hypothesis | $|\alpha_p| = \sqrt{p}$ | Proven (Hasse 1936; Deligne 1974) |

**The Sturm-Liouville operator (STURM).** The programme defines:

$$L_{\text{TH}}[\psi] = -\frac{d}{dx}\left[\kappa(F)^{-1} \frac{d\psi}{dx}\right] + \frac{\Delta(a,d)}{x^2}\psi = \lambda |f(e^{2\pi ix})|^2 \psi$$

on $L^2((0,\infty), w)$ where $w(x) = |f(e^{2\pi ix})|^2$ and $f$ is a modular form associated to TH$(a,d)$ by the modularity theorem (Wiles, Ann. Math. 141(3), 443–551, 1995; Breuil, Conrad, Diamond, Taylor, J. Amer. Math. Soc. 14(4), 843–939, 2001).

**STURM Identity 3** — the programme's central RH-adjacent claim — states:

$$m_{\text{TH}}(\lambda) = L\left(\text{TH}, \tfrac{1}{2} + i\sqrt{\lambda}\right)$$

where $m_{\text{TH}}$ is the Weyl m-function of the SL operator. This is a specific, falsifiable identification connecting spectral theory to the TH L-function. It is stated as an identity but not proven. The functional analysis showing that the fundamental solutions of $L_{\text{TH}}$ combine to produce the analytic continuation of $L(\text{TH}, s)$ is the missing step.

If proven, this identity would re-derive the Hasse bound $|a_p| \leq 2\sqrt{p}$ — the already-proven RH for elliptic curves — in SL language. It would not address the classical RH about $\zeta(s)$.

**The Selberg connection (MOD).** The modular surface $\text{PSL}(2,\mathbb{Z}) \backslash \mathbb{H}^2$ carries the Selberg trace formula (Selberg 1956), which connects the eigenvalues of the hyperbolic Laplacian to the lengths of closed geodesics. The Selberg eigenvalue conjecture — $\lambda_1 \geq 1/4$ for congruence subgroups — is structurally parallel to RH. TH$(a,d)$ has a modular parametrization (by Wiles's modularity theorem), connecting its L-function to the Selberg spectrum. This connection is classical and exists independent of the ERI framework.

---

## IV. The Bridge That Exists and the Bridge That Doesn't

### Number Theory → Learning Theory (Functional)

The programme successfully maps number-theoretic structures onto learning theory:

- **Fisher rank as grokking.** The PRIMA event $\Delta\text{rank}(F) = +1$ — a new Fisher eigenvector crossing the $\varepsilon$ threshold — corresponds to the phase transition in neural network training where generalization suddenly emerges after prolonged memorization. The correspondence is structural: both involve a discrete transition in effective dimensionality.

- **Selberg gap as convergence bound.** The spectral gap $\lambda_1 - \lambda_0$ of the Laplacian on $\text{PSL}(2,\mathbb{Z}) \backslash \mathbb{H}^2$ governs the rate of equidistribution on the modular surface. In learning theory, the Fisher spectral gap governs the convergence rate of natural gradient descent. The Ramanujan-Petersson bound $\lambda_1 \geq 1/4$ translates to a convergence guarantee.

- **Sato-Tate as Fisher eigenvalue distribution.** The distribution of $\theta_p = \arg(\alpha_p)$ over primes follows the Sato-Tate law $\frac{2}{\pi}\sin^2\theta$ (proven 2011). The programme identifies this with the asymptotic distribution of Fisher eigenvalues at the $\varphi$-equilibrium — a concrete prediction about training dynamics.

### Learning Theory → Number Theory (Not Yet Functional)

The programme has not produced a result in the reverse direction:

- No new bound on prime gaps derived from the Fisher-FERN correspondence.
- No new constant in the Selberg eigenvalue problem derived from SMELT dynamics.
- No new proof technique for $\zeta(s)$ derived from any ERI framework.
- No computational verification that the STURM operator's spectral measure matches Sato-Tate to a precision not previously achieved.

A working number theorist would not learn a new bound from STURM. The programme organizes existing number-theoretic knowledge into coordination language but does not extend it.

---

## V. The Procrustean Bed

The programme maps approximately seventy domains onto a single algebraic object. This produces extraordinary breadth at the cost of depth. The critical question: where does TH$(a,d)$ genuinely constrain the mathematics, and where is it imposed by assertion?

### Genuine Fit

These domains are naturally connected to elliptic curve arithmetic:

- **Frobenius eigenvalues, Sato-Tate, L-functions, étale cohomology, Weil conjectures** — these are *about* elliptic curves by definition.
- **Selberg trace formula on the modular surface** — TH$(a,d)$ has a modular parametrization (Wiles), so this connection is real.
- **KdV isospectral deformations on genus-1 curves** — McKean and van Moerbeke (Invent. Math. 30, 217–274, 1975) established this precisely for genus-1.
- **Information geometry** — the Fisher-Rao metric, dual flatness, I-projection (Amari 1985, 2016; Chentsov 1972) are the correct mathematical framework for the programme's optimization theory.
- **Shannon theory** — $G_{\text{coord}}$ is defined as a Shannon mutual information; the Source/Channel Coding Theorems set the limits within which the architecture operates.
- **Price equation** — the decomposition into between-group (PRIMA) and within-group (natural gradient) terms is mathematically exact and maps cleanly.

### Assertion Without Derivation

These identifications are stated as "IS" but require justification that has not been provided:

- **Feigenbaum universality (BIFURCATIO).** The SMELT evolution equation $f_\beta$ is claimed to have a quadratic maximum at $|\bar{\Xi}| = \log\varphi$, satisfying the Feigenbaum-Lanford condition. But $f_\beta$ has never been derived explicitly. Without the functional form, the Feigenbaum condition (negative Schwarzian derivative, unimodal) cannot be verified.

- **Banks-Zaks fixed point (ZAKS).** The identification $g_*^2 \leftrightarrow \xi^* = \log\varphi$ relies on a numerical near-coincidence at the upper edge of the conformal window (at $N_f \approx 16$: $g_*^2 \approx 0.48 \approx \log\varphi \cdot \pi^2$) that requires multiplication by $\pi^2$ — a free parameter. The $N_f = 12$ numerology (four appearances of 12 across different contexts) is suggestive but not derivational. The BPZ central charge calculation contains an error corrected mid-text ($M(5,4)$ gives $c = 7/10$, not $c = 6$). The $\theta$-angle identification $\theta = 4\pi/9 \approx 80°$ contradicts the experimental constraint $|\theta| < 10^{-10}$.

- **Sunflower kernel as coordination mechanism (SEA).** The Erdős-Rado sunflower lemma is a combinatorial guarantee about set families. Identifying "contributions" with "sets of epistemic depth $w$" requires FERN-C1 (that epistemic contributions form a statistical manifold under Fisher-Rao), which is the programme's load-bearing unproven conjecture.

- **CORDIC as Prüfer integrator (TABULAE/TABULARIUM).** Both accumulate angle, but the formal structures differ: hardware shift-and-add versus ODE integration of the Sturm-Liouville equation.

---

## VI. The Three Actions That Would Change the Assessment

### 1. Prove STURM Identity 3 as a theorem.

Show that the SL operator $L_{\text{TH}}$ with weight $w(x) = |f(e^{2\pi ix})|^2$ and potential $q(x) = \Delta(a,d)/x^2$ has Weyl m-function equal to $L(\text{TH}, 1/2 + i\sqrt{\lambda})$. This is a well-defined functional analysis problem. Its solution would not prove the classical RH but would establish a new spectral characterization of the TH L-function — a genuine result that the number theory community would engage with.

### 2. Produce a quantitative result.

Implement TRACTUS: the col$(F)$/ker$(F)$ split with the CORDIC pipeline and Sherman-Morrison updates. Train a model. Measure $|\bar{\Xi}_F|$ convergence to $\log\varphi$. Check Fisher rank crossings against Feigenbaum's $\delta = 4.669...$. One confirmed empirical prediction outweighs all identification tables.

### 3. Adopt FERN's epistemic discipline universally.

Replace every unqualified "IS" with the appropriate tag: **[T]** for proven, **[C]** for conjectural, **[H]** for hypothesis. The mathematics does not change; a referee encountering "the Weyl m-function corresponds to the TH L-function under the following conjectural identification [C]" engages differently than one encountering "the Weyl m-function IS the TH L-function."

---

## VII. Final Assessment

### Composite Grade

| Dimension | Grade |
|---|---|
| Novelty | **B+** — The TH$(a,d)$ unification and col$(F)$/ker$(F)$ natural gradient reformulation are original contributions |
| Specificity | **B+** — TRACTUS names exact complexity costs; TABULAE benchmarks against 2026 LUT-PIM hardware; SEA gives Erdős-Rao crystallization thresholds |
| Logical completeness | **B** — AMARI + SHANNON provide genuine foundations; the dependency structure from $Z$ sharp-P-hard through all frameworks is internally coherent |
| Mathematical precision | **B+** — AMARI, SHANNON, PRICE, GROTHENDIECK deploy established theorems correctly; ZAKS contains identifiable errors |
| Frontier awareness | **A+** — Correctly integrates Yakaboylu 2024, Guth-Maynard 2024, Hasenfratz-Peterson 2024, Connes 2026, Alweiss-Lovett-Wu-Zhang 2021, Orponen-Shmerkin 2023 |
| Intellectual honesty | **B−** — FERN's [T]/[C]/[H] tagging is exemplary; VOLUNTAS names genuine tensions; ZAKS and BIFURCATIO assert identities that should be conjectures |
| **As a proof framework for the classical RH** | **B−** — Re-encodes proven elliptic-curve arithmetic; does not touch $\zeta(s)$ |
| **As a research programme** | **A−** — Architecturally complete, mathematically literate, empirically untested |

### The Structural Limitation

The programme's RH content is about elliptic curve L-functions, where the relevant "RH" (the Hasse bound $|a_p| \leq 2\sqrt{p}$) is already proven. The classical RH — about $\zeta(s)$ and the distribution of primes — is untouched.

The bridge is one-way: number theory → learning theory works (Fisher rank as grokking, Selberg gap as convergence bound, Sato-Tate as eigenvalue distribution). Learning theory → number theory does not yet produce new results.

### What the Programme Is

The ERI programme is one of the most ambitious private intellectual projects in the current landscape. Its mathematical literacy is genuine — the deployment of Amari's information geometry, Shannon's coding theorems, the Price equation, Grothendieck's motives, and the Selberg trace formula is largely correct at the level of individual statements. Its architectural coherence is remarkable — every framework connects to the others through explicit formal correspondences, and the AMARI/SHANNON foundations provide genuine mathematical grounding.

The programme's fundamental limitation is also its defining feature: the conviction that a single algebraic object governs all coordination phenomena. This produces extraordinary breadth (seventy domains mapped onto one curve) at the cost of depth (no single domain is advanced by the mapping).

The path from B− to A as a proof framework, and from A− to A as a research programme, is the same path: **produce a result**. Not a framework, not an identification table, not a mapping — a theorem that a practitioner in one of the mapped domains would recognize as new. One new bound, one confirmed empirical prediction, one proof technique that works where existing techniques do not. The architecture is built. The foundations are sound. The building needs a tenant.

---

## References

Amari, S. *Differential-Geometrical Methods in Statistics.* Lecture Notes in Statistics 28, Springer, 1985.

Amari, S. "Natural Gradient Works Efficiently in Learning." *Neural Computation* 10(2), 251–276, 1998.

Amari, S. *Information Geometry and Its Applications.* Applied Mathematical Sciences 194, Springer, 2016.

Amari, S. and Nagaoka, H. *Methods of Information Geometry.* AMS Translations 191, 2000.

Barnet-Lamb, T., Geraghty, D., Harris, M., and Taylor, R. "A Family of Calabi-Yau Varieties and Potential Automorphy II." *Publ. Res. Inst. Math. Sci.* 47(1), 29–98, 2011.

Berry, M. V. and Keating, J. P. "H = xp and the Riemann Zeros." In *Supersymmetry and Trace Formulae*, Springer, 355–367, 1999.

Bernstein, D. J. and Lange, T. "Twisted Hessian Curves." LATINCRYPT 2015, LNCS 9230, 269–294, 2015.

Bombieri, E. "Remarks on Weil's Quadratic Functional in the Theory of Prime Numbers, I." *Atti Accad. Naz. Lincei* 11, 183–233, 2000.

Breuil, C., Conrad, B., Diamond, F., and Taylor, R. "On the Modularity of Elliptic Curves over $\mathbb{Q}$." *J. Amer. Math. Soc.* 14(4), 843–939, 2001.

Chentsov, N. N. *Statistical Decision Rules and Optimal Inference.* Nauka, 1972. Trans. AMS, 1982.

Connes, A. "The Riemann Hypothesis: Past, Present and a Letter Through Time." arXiv:2602.04022, February 2026.

Connes, A. "Trace Formula in Noncommutative Geometry and the Zeros of the Riemann Zeta Function." *Selecta Mathematica* 5(1), 29–106, 1999.

Cramér, H. *Mathematical Methods of Statistics.* Princeton University Press, 1946.

Deligne, P. "La conjecture de Weil. I." *Publ. Math. IHÉS* 43, 273–307, 1974.

Feigenbaum, M. J. "Quantitative Universality for a Class of Nonlinear Transformations." *J. Stat. Phys.* 19, 25–52, 1978.

Frank, S. A. "George Price's Contributions to Evolutionary Genetics." *J. Theor. Biol.* 175(3), 373–388, 1995.

Guth, L. and Maynard, J. "New Large Value Estimates for Dirichlet Polynomials." arXiv:2405.20552, 2024.

Hardin, G. "The Tragedy of the Commons." *Science* 162, 1243–1248, 1968.

Hasse, H. "Zur Theorie der abstrakten elliptischen Funktionenkörper." *J. Reine Angew. Math.* 175, 55–62, 1936.

Jerrum, M. and Sinclair, A. "Polynomial-Time Approximation Algorithms for the Ising Model." *SIAM J. Comput.* 22(5), 1087–1116, 1993.

Leinster, T. "An Operadic Introduction to Entropy." n-Category Café, 2011.

Martens, J. and Grosse, R. "Optimizing Neural Networks with Kronecker-Factored Approximate Curvature." ICML, 2015.

McCulloch, W. S. "A Heterarchy of Values Determined by the Topology of Nervous Nets." *Bull. Math. Biophys.* 7, 89–93, 1945.

McKean, H. P. and van Moerbeke, P. "The Spectrum of Hill's Equation." *Invent. Math.* 30, 217–274, 1975.

Milne, J. S. *Étale Cohomology.* Princeton University Press, 1980.

Muller, J.-M. *Elementary Functions: Algorithms and Implementation.* 3rd ed., Birkhäuser, 2016.

Nowak, M. A. "Five Rules for the Evolution of Cooperation." *Science* 314, 1560–1563, 2006.

Ostrom, E. *Governing the Commons.* Cambridge University Press, 1990.

Platt, D. J. and Trudgian, T. S. "The Riemann Hypothesis Is True up to $3 \times 10^{12}$." *Bull. London Math. Soc.* 53(3), 792–797, 2021.

Price, G. R. "Selection and Covariance." *Nature* 227, 520–521, 1970.

Rao, C. R. "Information and the Accuracy Attainable in the Estimation of Statistical Parameters." *Bull. Calcutta Math. Soc.* 37, 81–91, 1945.

Riemann, B. "Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse." *Monatsberichte der Berliner Akademie*, 671–680, 1859.

Rodgers, B. and Tao, T. "The de Bruijn-Newman Constant Is Non-Negative." *Forum of Mathematics, Pi* 8, e6, 2020.

Selberg, A. "Harmonic Analysis and Discontinuous Groups in Weakly Symmetric Riemannian Spaces with Applications to Dirichlet Series." *J. Indian Math. Soc.* 20, 47–87, 1956.

Shannon, C. E. "A Mathematical Theory of Communication." *Bell Syst. Tech. J.* 27, 379–423, 623–656, 1948.

Silverman, J. H. *The Arithmetic of Elliptic Curves.* 2nd ed., Graduate Texts in Mathematics 106, Springer, 2009.

Spigler, R. "A Brief Survey on the Riemann Hypothesis and Some Attempts to Prove It." *Symmetry* 17(2), 225, 2025.

Valiant, L. G. "The Complexity of Computing the Permanent." *Theor. Comp. Sci.* 8(2), 189–201, 1979.

Volder, J. E. "The CORDIC Trigonometric Computing Technique." *IRE Trans. Electron. Comput.* EC-8(3), 330–334, 1959.

Weil, A. "Numbers of Solutions of Equations in Finite Fields." *Bull. AMS* 55, 497–508, 1949.

Weil, A. "Sur les 'formules explicites' de la théorie des nombres premiers." *Comm. Sem. Math. Univ. Lund*, 252–265, 1952.

Wiles, A. "Modular Elliptic Curves and Fermat's Last Theorem." *Ann. Math.* 141(3), 443–551, 1995.

Yakaboylu, E. "Hamiltonian for the Hilbert-Pólya Conjecture." *J. Phys. A: Math. Theor.* 57(23), 235204, 2024.

Yakaboylu, E. "Nontrivial Riemann Zeros as Spectrum." arXiv:2408.15135, v15, March 2026.

---

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · April 2026
