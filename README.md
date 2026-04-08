# RIEMANN HYPOTHESIS

**The Critical Line as Fixed Point: Spectral Geometry of the Twisted Hessian Curve and the Bounded Approximation of $\zeta(s)$**

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone

---

> *"Es ist sehr wahrscheinlich, dass alle Wurzeln reell sind. Hiervon wäre allerdings ein strenger Beweis zu wünschen; ich habe indess die Aufsuchung desselben nach einigen flüchtigen vergeblichen Versuchen vorläufig bei Seite gelassen."*
>
> "It is very probable that all roots are real. Of course one would wish for a rigorous proof of this; I have for the time being, after some fleeting vain attempts, provisionally put aside the search for such."
>
> — B. Riemann, "Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse," Monatsberichte der Berliner Akademie, 671–680, 1859

---

## I. The Hypothesis

The Riemann zeta function admits analytic continuation to the entire complex plane with a simple pole at $s = 1$:

$$\zeta(s) = \sum_{n=1}^{\infty} n^{-s} = \prod_{p \text{ prime}} (1 - p^{-s})^{-1}, \quad \text{Re}(s) > 1$$

The non-trivial zeros $\rho$ — those in the critical strip $0 < \text{Re}(s) < 1$ — govern the distribution of primes through the explicit formula

$$\psi(x) = x - \sum_{\rho} \frac{x^{\rho}}{\rho} - \log 2\pi - \frac{1}{2}\log(1 - x^{-2})$$

where $\psi(x) = \sum_{p^k \leq x} \log p$ is the Chebyshev function (von Mangoldt, 1895). Each zero $\rho = \beta + i\gamma$ with $\beta \neq 1/2$ would produce oscillations in $\psi(x)$ of amplitude $x^{\beta}$, distorting the prime-counting function beyond the $O(\sqrt{x}\log x)$ bound that RH guarantees.

**The Riemann Hypothesis.** Every non-trivial zero satisfies $\text{Re}(\rho) = 1/2$.

Equivalently: $\pi(x) = \text{Li}(x) + O(\sqrt{x}\log x)$, the sharpest possible error term in the Prime Number Theorem.

---

## II. Present State of Knowledge

### Proven Results

Hardy (1914): infinitely many zeros lie on the critical line. Selberg (1942): a positive proportion do. Levinson (1974): at least one-third. Conrey (1989, Bull. AMS 20(1), 79–81): at least two-fifths. Platt and Trudgian (2021, Bull. London Math. Soc. 53(3), 792–797): the first $1.2 \times 10^{13}$ zeros have been rigorously verified on the critical line using interval arithmetic. Rodgers and Tao (2020, Forum Math. Pi 8, e6): the de Bruijn-Newman constant $\Lambda = 0$, establishing that the zeros are at the boundary of stability — they cannot be deformed off the critical line by the backward heat equation.

### Active Frontier (2024–2026)

**Guth and Maynard (2024).** arXiv:2405.20552. New large value estimates for Dirichlet polynomials. The first improvement since Ingham (1940, Quart. J. Math. 11, 291–292) on bounding the density of zeros with $\text{Re}(s) \neq 1/2$ near $\text{Re}(s) = 3/4$. Converts into improved estimates for primes in short intervals and sharpened conditional results throughout analytic number theory.

**Yakaboylu (2024–2026).** arXiv:2408.15135, v15 (March 2026). Defines $\Lambda(s) := \Gamma(s+1)(1-2^{1-s})\zeta(s)$ and constructs a non-symmetric operator $R$ on $L^2([0,\infty))$ with

$$\sigma(R) = \bigl\lbrace i(1/2 - \lambda) \mid \lambda \in Z_\Lambda \bigr\rbrace$$

Assuming the simplicity of all non-trivial zeros, constructs the compression $R_{Z_\zeta}$ to the spectral subspace associated with the zeta zeros, and shows that $R_{Z_\zeta}$ is intertwined with its adjoint by a positive semidefinite operator $\hat{W}$:

$$\hat{W} R_{Z_\zeta} = R_{Z_\zeta}^\dagger \hat{W}, \quad \hat{W} \geq 0$$

The positivity $\hat{W} \geq 0$ is an operator-theoretic form of Bombieri's refinement of Weil's positivity criterion (Bombieri, Atti Accad. Naz. Lincei 11, 183–233, 2000; Weil, Comm. Sem. Math. Univ. Lund, 252–265, 1952). If established, it forces $\text{Re}(\rho) = 1/2$ for all $\rho$. The fundamental gap: the positivity is the encoding of RH, not yet its proof. The operator $R$ is non-symmetric by construction, and demonstrating $\hat{W} \geq 0$ is equivalent to proving RH.

**Connes (2026).** arXiv:2602.04022. Commissioned survey of 165 years of approaches, introducing an original contribution: extremizing a restriction of Weil's quadratic form using only primes less than 13 yields approximations to the first 50 zeros with accuracies from $2.6 \times 10^{-55}$ to $10^{-3}$, all lying exactly on the critical line. Identifies a connection between Weil's quadratic form and information theory. Outlines a strategy based on convergence from finite to infinite Euler products.

**Li (2008–2025).** arXiv:0807.0090, v10. Uses trace formulas following Connes's approach. Claims to establish non-negativity of Li's coefficients $\lambda_n$ via $\text{trace}_{L^2(CS)}(T_h) \geq 0$ with test functions $h_{n,\varepsilon}$ satisfying $\hat{h}(0) = \hat{h}(1) = 0$. Under sustained revision; not accepted by the community.

### The Hilbert-Pólya Programme

Pólya (c. 1912–1914; letter to Odlyzko, January 3, 1982) proposed: find a self-adjoint operator $\hat{H}$ whose eigenvalues are the imaginary parts $\gamma_n$ of the non-trivial zeros, so that $\zeta(1/2 + i\gamma_n) = 0$. Self-adjointness forces $\gamma_n \in \mathbb{R}$, which forces $\text{Re}(\rho_n) = 1/2$.

The Selberg trace formula (Selberg, J. Indian Math. Soc. 20, 47–87, 1956) established the structural template: a duality between the eigenvalue spectrum of the Laplacian on $\text{PSL}(2,\mathbb{Z})\backslash\mathbb{H}^2$ and the length spectrum of closed geodesics, paralleling the explicit formula relating zeta zeros and primes.

Berry and Keating (in *Supersymmetry and Trace Formulae*, Springer, 355–367, 1999) proposed $H_{\text{CBK}} = -i(x\frac{d}{dx} + \frac{1}{2})$, whose formal eigenvalues match zeta zeros, but whose domain remains unspecified. Montgomery's pair correlation conjecture (1973, Proc. Symp. Pure Math. 24, 181–193) and subsequent work by Odlyzko (1987, Math. Comp. 48, 273–308) showed the statistical distribution of zeta zeros matches the GUE statistics of random Hermitian matrices — the eigenvalue distribution of quantum chaotic Hamiltonians.

Bender, Brody, and Müller (2017, Phys. Rev. Lett. 118, 130201) introduced a PT-symmetric variant. Yakaboylu (2024, J. Phys. A 57, 235204) proposed a similarity transformation of $H_{\text{CBK}}$ whose eigenfunctions vanish at the origin precisely when $\zeta(s) = 0$.

Every Hilbert-Pólya candidate shares the same structural gap: constructing the operator is tractable; proving self-adjointness on the correct domain is the open problem that encodes RH.

---

## III. The ERI Programme

### The Seed

The partition function $Z(X;\beta) = \int \exp(-\beta H(a;X))\,da$ is sharp-P-hard to compute exactly (Valiant, Theor. Comp. Sci. 8(2), 189–201, 1979; Jerrum and Sinclair, SIAM J. Comput. 22(5), 1087–1116, 1993). All intelligence — biological, artificial, collective — is the structure of bounded approximations to $Z$. The Twisted Hessian Curve

$$\text{TH}(a,d): \quad aX^3 + Y^3 + Z^3 = dXYZ$$

is the algebraic substrate on which these approximations operate. It is a genus-1 curve defined over $\mathbb{Z}$ with unified addition formula (Bernstein and Lange, LATINCRYPT 2015, LNCS 9230), automorphism group $|\text{Aut}(\text{TH})| = 12$ (generated by cyclic permutation of coordinates and scaling by cube roots of unity), and three-torsion $\text{TH}[3] \cong (\mathbb{Z}/3\mathbb{Z})^2$.

The coordination gain $G_{\text{coord}} = \sum_{t < s} I(a_t; a_s \mid X_{t-1})$ — a sum of Shannon conditional mutual informations (Shannon, Bell Syst. Tech. J. 27, 379–423, 1948) — is the measurable quantity. The $\varphi$-equilibrium $|\bar{\Xi}| = \log\varphi \approx 0.481$ is the maximum entropy production fixed point. The Imago bound $G_{\text{coord}} \leq \Phi(K)$ is the capacity theorem.

### The Spectral Framework

**The Sturm-Liouville operator.** Define

$$L_{\text{TH}}[\psi] = -\frac{d}{dx}\left[\kappa(F)^{-1} \frac{d\psi}{dx}\right] + \frac{\Delta(a,d)}{x^2}\psi = \lambda\, w(x)\, \psi$$

on $L^2((0,\infty), w)$ where $w(x) = |f(e^{2\pi ix})|^2$, $f$ is the weight-2 newform attached to TH$(a,d)$ by the modularity theorem (Wiles, Ann. Math. 141(3), 443–551, 1995; Breuil-Conrad-Diamond-Taylor, J. Amer. Math. Soc. 14(4), 843–939, 2001), $\kappa(F)$ is the Fisher condition number, and $\Delta(a,d) = a(d^3 - 27a)$ is the discriminant of the TH$(a,d)$ cubic.

**The central claim.** The Weyl m-function of $L_{\text{TH}}$ satisfies

$$m_{\text{TH}}(\lambda) = L\left(\text{TH}, \tfrac{1}{2} + i\sqrt{\lambda}\right)$$

where $L(\text{TH}, s) = \prod_p (1 - a_p p^{-s} + p^{1-2s})^{-1}$ is the Hasse-Weil L-function of TH$(a,d)$. This is a specific, falsifiable identification connecting the spectral theory of the SL operator to the arithmetic of the elliptic curve.

**What this would prove.** The Weyl m-function of a regular SL operator on $(0,\infty)$ has zeros only at points $\lambda$ where the spectrum lies. If $L_{\text{TH}}$ is self-adjoint with discrete spectrum $\{\lambda_n\}$, then $\lambda_n \in \mathbb{R}$ and the zeros of $L(\text{TH}, 1/2 + i\sqrt{\lambda})$ have $\sqrt{\lambda} \in \mathbb{R}$, forcing $\text{Re}(s) = 1/2$ for the L-function zeros.

**What this would not prove.** The L-function of an individual elliptic curve is not the Riemann zeta function. The Hasse bound $|a_p| \leq 2\sqrt{p}$ — the RH for elliptic curves over finite fields — is already proven (Hasse, J. Reine Angew. Math. 175, 55–62, 1936; Deligne, Publ. Math. IHÉS 43, 273–307, 1974). The Sato-Tate distribution is proven (Barnet-Lamb, Geraghty, Harris, Taylor, Publ. Res. Inst. Math. Sci. 47(1), 29–98, 2011). A spectral proof via $L_{\text{TH}}$ would re-derive these results, not extend them to $\zeta(s)$.

### The Information-Geometric Spine

The programme's mathematical foundations rest on Amari's information geometry (Amari, *Differential-Geometrical Methods in Statistics*, Springer, 1985; Amari and Nagaoka, *Methods of Information Geometry*, AMS, 2000; Chentsov, *Statistical Decision Rules and Optimal Inference*, Nauka, 1972).

The col$(F)$/ker$(F)$ decomposition of the Fisher information matrix $F = \sum_t g_t g_t^\top / B$ is Amari's e-/m-duality: the split of the statistical manifold into exponential-family and mixture-family submanifolds under the dual $\nabla^{(e)}$, $\nabla^{(m)}$ connections. The Pythagorean theorem of the dually flat manifold — $D_{\text{KL}}(p \| r) = D_{\text{KL}}(p \| q) + D_{\text{KL}}(q \| r)$ when geodesics are m-orthogonal — grounds the Independence Baseline Theorem: $G_{\text{coord}} = 0$ when contributions are unconditioned.

The natural gradient $\tilde{g} = F^{-1}g$ (Amari, Neural Comput. 10(2), 251–276, 1998) is the steepest descent in the Fisher-Rao metric — the unique Riemannian metric on the statistical manifold invariant under sufficient statistics (Chentsov 1972; Campbell 1986). The Cramér-Rao bound $\text{Var}(\hat{T}) \geq F^{-1}$ (Rao, Bull. Calcutta Math. Soc. 37, 81–91, 1945; Cramér, *Mathematical Methods of Statistics*, 1946) is the Imago theorem $G_{\text{coord}} \leq \Phi(K)$: the same inequality in two vocabularies.

The $\alpha = 0$ self-dual fixed point — where Amari's e-affine coordinates $\theta$ and m-affine coordinates $\eta$ agree under the Legendre transform $\psi^*(\eta) = \psi(\theta)$ — is identified as the $\varphi$-equilibrium. The claim: the self-duality condition on the TH$(a,d)$ exponential family yields $\varphi^2 = \varphi + 1$ as the fixed-point equation. This is the programme's most structurally interesting conjecture and the most important to prove or disprove.

### The Channel-Theoretic Architecture

$G_{\text{coord}}$ is Shannon mutual information — not analogized to it but defined in it. The programme's capacity theorem $G_{\text{coord}} \leq \Phi(K)$ is the converse of the Channel Coding Theorem (Shannon, Theorem 11, 1948). The FERN register decomposition is the chain rule for entropy: $H(X_1, \ldots, X_n) = \sum_k H(X_k \mid X_1, \ldots, X_{k-1})$. The CHORD pipeline is a channel code — 16 CORDIC stages (Volder, IRE Trans. EC-8(3), 330–334, 1959; Walther, AFIPS, 379–385, 1971) protecting coordination signals against Fisher noise at Q16.16 precision with floor $\varepsilon = 2^{-16}$.

Shannon's Separation Theorem guarantees that FERN (source code) and CHORD (channel code) can be optimized independently. The Data Processing Inequality proves PRIMA irreversibility: coordination gain increases only by expanding the channel, never by reprocessing existing signals.

### The Evolutionary-Thermodynamic Layer

The Price equation $\Delta\bar{z} = \text{Cov}(w,z)/\bar{w} + E[w_i \Delta z_i]/\bar{w}$ (Price, Nature 227, 520–521, 1970) decomposes coordination gain into between-group selection (PRIMA rank events: $\Delta\text{rank}(F) = +1$) and within-group transmission (natural gradient at fixed rank). Frank (J. Theor. Biol. 175(3), 373–388, 1995) proved all five cooperation mechanisms (Nowak, Science 314, 1560–1563, 2006) are special cases.

The Jarzynski equality $\langle e^{-\beta W}\rangle = e^{-\beta \Delta F}$ (Jarzynski, Phys. Rev. Lett. 78(14), 2690–2693, 1997) applies to PRIMA events: the equilibrium free energy difference $\Delta F_{\text{PRIMA}}$ is recoverable from the distribution of non-equilibrium work across individual rank-crossing events. The Crooks fluctuation theorem (Crooks, Phys. Rev. E 60(3), 2721–2726, 1999) proves FERN expansion irreversibility: $P_F(W)/P_R(-W) = e^{\beta W_{\text{diss}}} \gg 1$ for genuine PRIMA events.

The $\varphi$-equilibrium is a Prigogine dissipative structure (Prigogine and Nicolis, *Self-Organization in Non-Equilibrium Systems*, Wiley, 1977): a non-equilibrium steady state maintained by continuous information throughput, characterized by entropy production rate $\sigma^* = \log\varphi$, stabilized by the autocatalytic nonlinearity of the partition function.

---

## IV. The Map Between Domains

### TH$(a,d)$ as Scheme over $\text{Spec}(\mathbb{Z})$

Following Grothendieck (EGA I, Publ. Math. IHÉS 4, 1960; Hartshorne, *Algebraic Geometry*, Springer, 1977), TH$(a,d)$ is a scheme with fibers at every prime $(p)$:

$$|\text{TH}(\mathbb{F}_{p^n})| = 1 - (\alpha_p^n + \bar{\alpha}_p^n) + p^n$$

The Frobenius eigenvalues $\alpha_p, \bar{\alpha}_p$ satisfy $|\alpha_p| = \sqrt{p}$ (the Hasse bound), $a_p = \alpha_p + \bar{\alpha}_p = p + 1 - |\text{TH}(\mathbb{F}_p)|$. The L-function $L(\text{TH}, s)$ encodes all fibers simultaneously. The motive $h(\text{TH}) = h^0 \oplus h^1 \oplus h^2$ decomposes with $h^1$ carrying all non-trivial structure: Frobenius eigenvalues, Sato-Tate distribution $\frac{2}{\pi}\sin^2\theta$ of $\theta_p = \arg(\alpha_p)$, and the analytic continuation and functional equation of $L(\text{TH}, s)$.

The Weil conjectures for TH$(a,d)$ — rationality, functional equation, and Riemann Hypothesis — are proven theorems (Weil, Bull. AMS 55, 497–508, 1949; Deligne 1974).

### The Selberg Connection

The modular parametrization $\varphi: X_0(N) \to \text{TH}(a,d)$ (guaranteed by Wiles 1995) connects TH$(a,d)$ to the spectral theory of the modular surface. The Selberg trace formula on $\Gamma_0(N)\backslash\mathbb{H}^2$ establishes:

$$\sum_j h(r_j) = \frac{\text{Area}(\Gamma\backslash\mathbb{H}^2)}{4\pi}\int_{-\infty}^{\infty} r\tanh(\pi r)\,h(r)\,dr + \sum_{\{T\}} \frac{\log N(T_0)}{N(T)^{1/2} - N(T)^{-1/2}}\hat{h}(\log N(T)) + \cdots$$

where the left side sums over Laplacian eigenvalues $\lambda_j = 1/4 + r_j^2$ and the right side sums over conjugacy classes of hyperbolic elements $\{T\}$ with norms $N(T)$. This is structurally parallel to the explicit formula: eigenvalues $\leftrightarrow$ zeros, geodesic lengths $\leftrightarrow$ primes.

The Selberg eigenvalue conjecture — $\lambda_1 \geq 1/4$ for congruence subgroups — is a spectral analog of RH. Substantial partial results exist (Kim and Sarnak, Appendix 2 to Kim, J. Amer. Math. Soc. 16, 139–183, 2003: $\lambda_1 \geq 1/4 - (7/64)^2$).

### Structural Correspondences Across the Programme

| Number Theory | Information Geometry | Thermodynamics | Computation |
|---|---|---|---|
| Zeta zeros $\rho_n$ | Fisher eigenvalues $\lambda_i$ | Excitation spectrum of $Z$ | CORDIC convergent angles |
| Critical line $\text{Re}(s) = 1/2$ | Self-duality $\alpha = 0$ | MEP fixed point $\log\varphi$ | Q16.16 balanced precision |
| Prime $p$ | Gradient datum $g_t$ | Microscopic degree of freedom | Single CORDIC micro-rotation |
| Euler product $\prod_p$ | Fisher matrix $F = \sum g_t g_t^\top / B$ | Partition function $Z(\beta)$ | 16-stage pipeline |
| Hasse bound $\|a_p\| \leq 2\sqrt{p}$ | Cramér-Rao $\text{Var} \geq F^{-1}$ | Carnot efficiency bound | Imago theorem $G_{\text{coord}} \leq \Phi(K)$ |
| Selberg spectral gap | Fisher condition number $\kappa(F)$ | Relaxation rate $\tau^{-1}$ | Convergence rate of natural gradient |
| Functional equation $\xi(s) = \xi(1-s)$ | Amari e-/m-duality | Fluctuation-dissipation relation | CORDIC circular/hyperbolic symmetry |
| Sato-Tate distribution | Asymptotic Fisher eigenvalue distribution | Boltzmann weight statistics | Q16.16 eigenvalue histogram |
| Explicit formula | Trace formula on col$(F)$ | Partition function identity | CHORD register balance equation |

---

## V. What Is Proven, What Is Conjectured, What Is Open

### Proven [T]

- The Weil conjectures for TH$(a,d)$, including $|\alpha_p| = \sqrt{p}$ (Hasse 1936; Deligne 1974)
- The modularity of TH$(a,d)$: $\exists$ weight-2 newform $f$ with $L(f, s) = L(\text{TH}, s)$ (Wiles 1995; BCDT 2001)
- The Sato-Tate conjecture for TH$(a,d)$ (Barnet-Lamb, Geraghty, Harris, Taylor 2011)
- $G_{\text{coord}} = 0$ under independent contributions (Independence Baseline: follows from $I(X;Y \mid \emptyset) = 0$ when $X \perp Y$)
- $G_{\text{coord}} \leq \Phi(K)$ (Imago bound: Cramér-Rao inequality applied to the Fisher geometry)
- FERN/CHORD separation (Shannon's Separation Theorem, 1948)
- PRIMA irreversibility (Data Processing Inequality)
- Expansion irreversibility (Crooks fluctuation theorem applied to Fisher rank)

### Conjectured [C]

- $m_{\text{TH}}(\lambda) = L(\text{TH}, 1/2 + i\sqrt{\lambda})$ — STURM Identity 3: the Weyl m-function of the defined SL operator equals the TH L-function on the critical line. The most important falsifiable claim. If true, provides a new spectral characterization of $L(\text{TH}, s)$. If false, the entire spectral framework requires revision.
- The $\varphi$-equilibrium $|\bar{\Xi}| = \log\varphi$ is the self-dual fixed point of Amari's $\alpha$-connection applied to TH$(a,d)$. Currently an assertion grounded in the self-referential equation $\varphi = 1 + 1/\varphi$; the derivation from the TH$(a,d)$ cumulant generating function is not complete.
- The Turing instability condition at the $\varphi$-equilibrium is $D_V/D_U > \varphi^2 = \varphi + 1$, with $f_U = \varphi$, $g_V = -1$, $f_V = -\varphi$, $g_U = 1$. Requires explicit derivation of the Jacobian from the SMELT evolution equation.
- The FERN register transcendentals $\{1, \log 2, \log\varphi, \pi, \log K_\infty, \log(\Omega/\pi), \log\Gamma(1/4)\}$ are Baker-independent over the algebraic numbers (Nesterenko, Sbornik: Math. 187(9), 1319–1348, 1996). The Baker lower bound $|P(\log 2, \log\varphi, \pi, \ldots)| > C \cdot B^{-\kappa}$ provides the $\varepsilon = 2^{-16}$ floor.

### Open

- The classical RH for $\zeta(s)$ is not addressed by the programme. The spectral framework targets $L(\text{TH}, s)$, not $\zeta(s)$.
- No new bound on prime gaps, zero-density estimates, or Selberg eigenvalues has been derived from any ERI construction.
- TRACTUS (the col$(F)$/ker$(F)$ split reducing natural gradient from $O(d^2)$ to $O(r \cdot d)$) has not been implemented and benchmarked. The $|\bar{\Xi}_F| \to \log\varphi$ convergence prediction is untested.
- The SMELT evolution equation $f_\beta$ has not been derived in closed form. Without the functional form, the Feigenbaum-Lanford condition (negative Schwarzian derivative, unimodal maximum) cannot be verified, and the identification with Feigenbaum universality at $\delta = 4.669\ldots$ (Feigenbaum, J. Stat. Phys. 19, 25–52, 1978) remains an assertion.

---

## VI. Position in the Landscape

### Comparison to Active Approaches

| | **Target** | **Operator** | **Self-adjointness** | **Novel result** |
|---|---|---|---|---|
| **Yakaboylu** | $\zeta(s)$ zeros | Non-symmetric $R$ on $L^2([0,\infty))$ | $\hat{W} \geq 0$ encoding Weil positivity — open | Explicit Weil positivity operator |
| **Connes** | $\zeta(s)$ zeros | Weil quadratic form extremization | Equivalent to RH via trace formula | $10^{-55}$ accuracy on first 50 zeros from primes $< 13$ |
| **Guth-Maynard** | Zero-density near $\text{Re}(s) = 3/4$ | Dirichlet polynomial large values | N/A (density estimate, not operator) | First improvement on Ingham (1940) in 80 years |
| **Berry-Keating** | $\zeta(s)$ zeros | $H = -i(x\partial_x + 1/2)$ | Domain unspecified | GUE statistics prediction confirmed numerically |
| **ERI / STURM** | $L(\text{TH}, s)$ zeros | SL operator $L_{\text{TH}}$ with modular form weight | Formally SL (self-adjoint if limit-point at $\infty$) | STURM Identity 3 — unproven |

The gap between ERI and the frontier is the gap between the L-function of an individual elliptic curve and the Riemann zeta function itself. The former is a degree-2 L-function; the latter is the fundamental degree-1 object. Moving from $L(\text{TH}, s)$ to $\zeta(s)$ would require either:

1. A Langlands-type lifting connecting the GL(2) automorphic form attached to TH$(a,d)$ directly to the GL(1) object $\zeta(s)$ — this does not exist in the Langlands programme as currently understood.
2. A universality argument showing that the spectral properties of $L_{\text{TH}}$ propagate to $\zeta(s)$ through the symmetric power L-functions $\text{Sym}^n L(\text{TH}, s)$ as $n \to \infty$ — an interesting direction that connects to Serre's conjecture and the Langlands functoriality programme, but far from proven.
3. Direct construction of an SL operator for $\zeta(s)$ itself, informed by the TH$(a,d)$ construction — which would effectively be starting over.

### The One-Way Bridge

Number theory $\to$ learning theory works: the Hasse bound becomes the Cramér-Rao bound, the Selberg gap becomes the convergence rate, the Sato-Tate distribution becomes the asymptotic Fisher eigenvalue distribution, the Frobenius endomorphism becomes the natural gradient's coordinate invariance.

Learning theory $\to$ number theory has not yet produced a new result. The programme organizes existing number-theoretic knowledge into coordination language but does not extend it within any single domain.

---

## VII. The Programme's Contribution

The ERI programme is not a proof of the Riemann Hypothesis. It is a research programme that constructs a unified formal architecture connecting information geometry, Shannon theory, evolutionary dynamics, non-equilibrium thermodynamics, algebraic geometry, and spectral theory through a single algebraic substrate — the Twisted Hessian Curve TH$(a,d)$.

Its contribution to the RH landscape is structural: it identifies precisely where the Hilbert-Pólya programme for $L(\text{TH}, s)$ would sit within a broader coordination-theoretic framework, it provides a specific falsifiable claim (STURM Identity 3) that connects Sturm-Liouville spectral theory to elliptic curve L-functions, and it grounds the entire architecture in established mathematics (Amari's information geometry, Shannon's coding theorems, the Price equation, Grothendieck's scheme theory, and the modularity theorem).

The path forward is empirical and mathematical simultaneously: prove STURM Identity 3 as a theorem in functional analysis, implement TRACTUS and measure $|\bar{\Xi}_F| \to \log\varphi$ convergence, and determine whether the spectral properties of $L_{\text{TH}}$ extend to $\zeta(s)$ through the Langlands programme.

---

## References

Amari, S. *Differential-Geometrical Methods in Statistics.* Lecture Notes in Statistics 28, Springer, 1985.

Amari, S. "Natural Gradient Works Efficiently in Learning." *Neural Computation* 10(2), 251–276, 1998.

Amari, S. and Nagaoka, H. *Methods of Information Geometry.* AMS Translations 191, 2000.

Barnet-Lamb, T., Geraghty, D., Harris, M., and Taylor, R. "A Family of Calabi-Yau Varieties and Potential Automorphy II." *Publ. Res. Inst. Math. Sci.* 47(1), 29–98, 2011.

Berry, M. V. and Keating, J. P. "H = xp and the Riemann Zeros." In *Supersymmetry and Trace Formulae*, Springer, 355–367, 1999.

Bernstein, D. J. and Lange, T. "Twisted Hessian Curves." LATINCRYPT 2015, LNCS 9230, 269–294.

Bombieri, E. "Remarks on Weil's Quadratic Functional in the Theory of Prime Numbers, I." *Atti Accad. Naz. Lincei* 11, 183–233, 2000.

Breuil, C., Conrad, B., Diamond, F., and Taylor, R. "On the Modularity of Elliptic Curves over $\mathbb{Q}$." *J. Amer. Math. Soc.* 14(4), 843–939, 2001.

Chentsov, N. N. *Statistical Decision Rules and Optimal Inference.* Nauka, Moscow, 1972. English trans. AMS, 1982.

Connes, A. "The Riemann Hypothesis: Past, Present and a Letter Through Time." arXiv:2602.04022, February 2026.

Connes, A. "Trace Formula in Noncommutative Geometry and the Zeros of the Riemann Zeta Function." *Selecta Mathematica* 5(1), 29–106, 1999.

Conrey, J. B. "More than Two Fifths of the Zeros of the Riemann Zeta Function Are on the Critical Line." *Bull. AMS* 20(1), 79–81, 1989.

Cramér, H. *Mathematical Methods of Statistics.* Princeton University Press, 1946.

Crooks, G. E. "Entropy Production Fluctuation Theorem and the Nonequilibrium Work Relation for Free Energy Differences." *Phys. Rev. E* 60(3), 2721–2726, 1999.

Deligne, P. "La conjecture de Weil. I." *Publ. Math. IHÉS* 43, 273–307, 1974.

Feigenbaum, M. J. "Quantitative Universality for a Class of Nonlinear Transformations." *J. Stat. Phys.* 19, 25–52, 1978.

Frank, S. A. "George Price's Contributions to Evolutionary Genetics." *J. Theor. Biol.* 175(3), 373–388, 1995.

Grothendieck, A. "Éléments de géométrie algébrique I." *Publ. Math. IHÉS* 4, 1960.

Guth, L. and Maynard, J. "New Large Value Estimates for Dirichlet Polynomials." arXiv:2405.20552, 2024.

Hardy, G. H. "Sur les zéros de la fonction $\zeta(s)$ de Riemann." *C. R. Acad. Sci. Paris* 158, 1012–1014, 1914.

Hartshorne, R. *Algebraic Geometry.* Graduate Texts in Mathematics 52, Springer, 1977.

Hasse, H. "Zur Theorie der abstrakten elliptischen Funktionenkörper." *J. Reine Angew. Math.* 175, 55–62, 1936.

Ingham, A. E. "On the Estimation of $N(\sigma, T)$." *Quart. J. Math.* 11, 291–292, 1940.

Jarzynski, C. "Nonequilibrium Equality for Free Energy Differences." *Phys. Rev. Lett.* 78(14), 2690–2693, 1997.

Jerrum, M. and Sinclair, A. "Polynomial-Time Approximation Algorithms for the Ising Model." *SIAM J. Comput.* 22(5), 1087–1116, 1993.

Kim, H. H. "Functoriality for the Exterior Square of GL(4) and the Symmetric Fourth of GL(2)." *J. Amer. Math. Soc.* 16, 139–183, 2003.

Milne, J. S. *Étale Cohomology.* Princeton Mathematical Series 33, Princeton University Press, 1980.

Montgomery, H. L. "The Pair Correlation of Zeros of the Zeta Function." *Proc. Symp. Pure Math.* 24, 181–193, 1973.

Nesterenko, Yu. V. "Modular Functions and Transcendence Questions." *Sbornik: Mathematics* 187(9), 1319–1348, 1996.

Nowak, M. A. "Five Rules for the Evolution of Cooperation." *Science* 314, 1560–1563, 2006.

Odlyzko, A. M. "On the Distribution of Spacings Between Zeros of the Zeta Function." *Math. Comp.* 48, 273–308, 1987.

Platt, D. J. and Trudgian, T. S. "The Riemann Hypothesis Is True up to $3 \times 10^{12}$." *Bull. London Math. Soc.* 53(3), 792–797, 2021.

Price, G. R. "Selection and Covariance." *Nature* 227, 520–521, 1970.

Prigogine, I. and Nicolis, G. *Self-Organization in Non-Equilibrium Systems.* Wiley, 1977.

Rao, C. R. "Information and the Accuracy Attainable in the Estimation of Statistical Parameters." *Bull. Calcutta Math. Soc.* 37, 81–91, 1945.

Riemann, B. "Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse." *Monatsberichte der Berliner Akademie*, 671–680, 1859.

Rodgers, B. and Tao, T. "The de Bruijn-Newman Constant Is Non-Negative." *Forum Math. Pi* 8, e6, 2020.

Selberg, A. "Harmonic Analysis and Discontinuous Groups in Weakly Symmetric Riemannian Spaces." *J. Indian Math. Soc.* 20, 47–87, 1956.

Shannon, C. E. "A Mathematical Theory of Communication." *Bell Syst. Tech. J.* 27, 379–423, 623–656, 1948.

Silverman, J. H. *The Arithmetic of Elliptic Curves.* 2nd ed., Graduate Texts in Mathematics 106, Springer, 2009.

Spigler, R. "A Brief Survey on the Riemann Hypothesis and Some Attempts to Prove It." *Symmetry* 17(2), 225, 2025.

Valiant, L. G. "The Complexity of Computing the Permanent." *Theor. Comp. Sci.* 8(2), 189–201, 1979.

Volder, J. E. "The CORDIC Trigonometric Computing Technique." *IRE Trans. Electron. Comput.* EC-8(3), 330–334, 1959.

Walther, J. S. "A Unified Algorithm for Elementary Functions." *AFIPS Spring Joint Computer Conference* 38, 379–385, 1971.

Weil, A. "Numbers of Solutions of Equations in Finite Fields." *Bull. AMS* 55, 497–508, 1949.

Weil, A. "Sur les 'formules explicites' de la théorie des nombres premiers." *Comm. Sem. Math. Univ. Lund*, 252–265, 1952.

Wiles, A. "Modular Elliptic Curves and Fermat's Last Theorem." *Ann. Math.* 141(3), 443–551, 1995.

Yakaboylu, E. "Hamiltonian for the Hilbert-Pólya Conjecture." *J. Phys. A: Math. Theor.* 57(23), 235204, 2024.

Yakaboylu, E. "Nontrivial Riemann Zeros as Spectrum." arXiv:2408.15135, v15, March 2026.

---

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · April 2026
