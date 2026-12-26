# Research and audit record

## Scope and sources, 26 December 2026

[PC-10343](https://openrsi.foundation/openrsi-physics/commons/p/PC-010343/) is an open, expert-reviewed conjecture in the founding catalogue. Its test concerns the connected correlation at **each** large separation for symmetric nearest-neighbor walks. The catalogue contributions and GitHub issue search showed no competing result on this entry when checked.

* [Forien, end of §1](https://arxiv.org/pdf/2502.02579#page=4) asks about stationary power laws. [Johnson, Junge and Meisel](https://arxiv.org/abs/2609.31843) study density regularity, avalanches and remixing. [Hoffman, Johnson, Junge and Meisel](https://arxiv.org/abs/2605.00207) give avalanche estimates. Passage from these dynamical questions to the decay of equal-time covariances requires a separate argument.
* [Meisel's dissertation](https://academicworks.cuny.edu/gc_etds/6881/) reports exponential spatial decay in the biased model. The symmetric case would therefore benefit even from a rigorous distinction between rapid and slow decay.
* The [ARW-Critical collection](https://github.com/nitromannitol/ARW-Critical/tree/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a) supplies the central preceding results. These are AI-generated, unverified texts. See [the overview](README.md) for precise dependencies. In particular, exponential decay is already excluded implicitly by sublinear count variance combined with unbounded count variance. The new goal was a quantitative upper bound on the **absolute** sum, and a lower estimate on the negative part allowing either sign.

## Derivation

A fixed-site comparison with disjoint samples gave a bound weaker than summability. For the simultaneous test across a cut, we considered using the covariance matrix itself as coefficients. Using its entrywise signs instead reduces the needed concentration to arbitrary bounded coefficients. Splitting into separated intervals makes each generation independent and gives the required moment estimate by summing centered discrepancies. This estimate also permits Gaussian approximation on any fixed collection of Fourier modes.

We used the reciprocal spectral argument from the diffuse-count manuscript. Applying it on short disjoint bands gives (7) of the spectral proof. To retain short lags with exactly unit weight we used twice the longer triangular average minus the shorter one. The resulting signed estimate gives (9). For the classification of vanishing fluctuations, we extended the two-site conditioning from the same manuscript to fixed words of equal weight and used the directed overlap graph.

## Verification

The source cross-check covered the precise finite-domain range of (M), the exponential tail, centering and exponent of (H), and the one-sided conditional bound (I). These external results are inputs. We have no independent formal verification of their manuscripts. Independent agent review of all three proofs found no mathematical error. Wording was tightened about the scope of the cross-correlation bounds and the tail statement.

The final mathematical audit rechecked the following points.

1. An omitted separating site is present at every split. Finite samples have the required product law on the two components. Same-generation independence and the centering costs suffice for (2) and (3). The multiplicity at separation $r$ across the cut is $r-1$.
2. Fourier approximation respects the offset of the second block since the centered sums are independent. Differentiated convolution works on the circle, and both dyadic series in the regularity argument converge in the indicated direction. The two triangular kernels preserve every lag through $R$. The reciprocal estimate is used only on disjoint bands. No sign hypothesis enters the two negative-part conclusions.
3. The block length exponent can be chosen strictly between $1/(2-2\beta)$ and one. The fourth-moment sum vanishes after normalization. The frequency pairing excludes conjugate duplicates. Conditional exit lists factor across cells, including the last update, and the two padded words retain distinct weighted totals. In the finite graph argument the zero-frequency exception is exactly a constant plus a multiple of the bit, modulo a local difference.
4. The statements and scope in the overview agree with the proofs. No limit of the logarithmic decay exponent or eventual nonvanishing is claimed. This is a partial result with no computation or machine certificate.

No outstanding finding in this audit.
