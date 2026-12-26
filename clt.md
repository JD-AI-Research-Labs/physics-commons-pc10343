# Gaussian fluctuations and the exact exceptional observables

Use the notation of [the summability proof](mixing.md). For a real function $F$ of finitely many bits set $X_j=F(T^jS)-\pi F$ and
$$
     f_F(t)=\sum_{r\in\mathbb Z} e^{irt}\mathbb E X_0X_r .
$$
By (1) this series converges absolutely. Define $Z_n(t,\cdot)$ by linear interpolation of
$$
     Z_n(t,k/n)=n^{-1/2}\sum_{j=1}^k e^{ijt}X_j,\qquad 0\le k\le n .
$$

**Theorem.** At any fixed finite list of distinct frequencies $t\in[0,\pi]$, these processes converge jointly in the uniform topology to independent Brownian motions multiplied by $\sqrt{f_F(t)}$. Use standard real Brownian motions at $0,\pi$ and $(B_1+iB_2)/\sqrt2$ with independent real standard Brownian motions at the other frequencies.

At zero frequency, $f_F(0)=0$ holds exactly for the functions
$$
      F=c+aS_0+G-G\circ T                                           \tag{10}
$$
with real constants $c,a$ and a local real function $G$. At $0<t\le\pi$ we have $f_F(t)=0$ exactly when
$$
      F=G-e^{it}G\circ T                                             \tag{11}
$$
for some local complex function $G$. These are identities on all configurations. In particular for $F=S_0$ all modes except zero have positive variance.

## 1. Independent blocks

By absolute summability, the variance of a sum of $k$ terms with unit modulus coefficients is at most $Ck$. A modulated sum on a consecutive interval of length $k$ has variance divided by $k$ tending to $f_F(t)$ as $k\to\infty$, by the triangular coefficient formula. For products of two such sums use the lag $r$ in the double sum. For each fixed $r$ the sum of phases over the overlapping indices is bounded if their frequencies do not cancel modulo $2\pi$. If they cancel and the intervals are disjoint, the overlap after shifting by $r$ has size at most $|r|$. Divide by $n$ and use dominated convergence over the lags. This gives the stated limiting covariance matrices of the real and imaginary parts on any fixed partition into time increments. In particular the complex second moment without conjugation vanishes in the limit at nonreal frequencies.

Choose $1/(2-2\beta)<a<1$, put $m=\lfloor n^a\rfloor$, and split $[1,n]$ into consecutive blocks of length at most $m$, with one omitted site between blocks and the last possibly short. Couple the full field above independent wired blocks as in [§1](mixing.md#1-cutting-an-interval). Use on the blocks the corresponding translates with outside bits zero, each centered at its own expectation. For any fixed linear combination of the real and imaginary parts of the increments, the unnormalized error costs
$$
           O((1+n/m)(1+m^\beta))=o(\sqrt n)
$$
in $L^2$, by counting discrepancies and boundary terms. Thus the independent centered sums have the same limiting covariance after normalization. By (2) of the summability proof the sum of their fourth moments divided by $n^2$ is at most $C(1+n/m)m^2/n^2=o(1)$. The independent array central limit theorem proves joint convergence of the increments, with vanishing-variance combinations handled directly in $L^2$.

For tightness, (2) bounds the fourth moment of a normalized increment over $k$ steps by $C(k/n)^2$. Linear interpolation gives a bound $C|u-v|^2$ between arbitrary times $u,v$, by splitting off the two fractional steps and using the fourth power of the interpolation fraction on each. This proves tightness by the moment criterion.

## 2. A local rearrangement test

Fix $z=e^{it}$. Suppose two configurations $b,b'$ which are zero off finite sets and contain the same total number of ones satisfy
$$
         D=\sum_{j\in\mathbb Z} z^j
           \big(F(T^j b)-F(T^j b')\big)\ne0.                        \tag{12}
$$
We show $f_F(t)>0$.

The following argument extends the matched-pair conditioning in [ARW-Critical, diffuse, §5](https://github.com/nitromannitol/ARW-Critical/blob/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a/supplementary/stationary-state/diffuse.tex) to fixed cells. In a finite wired interval split the sites into cells, each an interval of bounded length. Sample the law by starting empty and queuing one active input per site. At each step deliver one queued particle, stabilize the receiving cell with exits held out, and append the emitted particles to the queue at their destination sites, discarding sink losses. Use fixed ordering rules. This gives the exact wired sample by postponement of arrivals and Abelian stabilization.

Record each input and the multiset of directed exit edges at each update, including sink edges. Conditional on the entire record the cells' terminal words are independent. Indeed any fixed feasible record determines the queue throughout. The condition that it is realized is one event per cell, prescribing the outputs for its assigned input list, on independent stack families. The number of sleepers after each update is also fixed by the record.

For a cell of fixed length $l$, every final word of the prescribed count has conditional probability at least $b_l>0$ depending only on $l,\lambda$. Consider its last update, which exists because of the initial queue. Given any compatible preceding state and that last input, first gather all particles as active particles at the left endpoint. One can walk the new particle through the cell visiting all sites without sleep, then move each awakened particle left as necessary. Send out the prescribed numbers at the left and right edges, by forced jump paths. Place the survivors at the chosen sites from right to left, with a final successful sleep at each and no later visits to it. This takes boundedly many legal instructions for fixed $l$ and every required outcome has positive probability. The resulting uniform lower bound for the joint event of that exit multiset and word applies also after conditioning on the exits. Average over the compatible previous states. The paths used to demonstrate positive probability may use any legal order, since final bits and exit counts are order independent.

Now choose a large fixed length $l$. Embed the two alternatives of (12) in the center of the cell, with a common zero collar wider than twice the diameter of the window of $F$. For every count $k$ between $\epsilon l$ and $(1-\epsilon)l$, we can pad them identically with extra ones outside the collar to reach count $k$, for fixed $\epsilon>0$ and all sufficiently large $l$. Translate the embedding identically each time. Switching alternatives changes the complex weighted sum by a number of modulus $|D|$, irrespective of the rest of the system, provided all affected translates lie among the summands.

For the sum over $[1,n]$ choose disjoint such cells well inside it separated by gaps wider than the window diameter. There are at least $c_l n$ of them for large $n$. Regard leftover sites as singleton cells and use an ambient wired interval large enough for all tests. Condition also on the terminal words of unselected cells. The sum is now a constant plus independent functions of the selected cell words since no translate sees two selected cells. Conditional variance (mean squared complex deviation) thus adds. A selected cell of the indicated count contributes at least $b_l^2|D|^2$, using half the expected squared difference of two independent copies. By (H) and $0<\rho<1$, for a suitable $\epsilon$ and large fixed $l$ each selected cell has such a count with probability at least $1/2$ uniformly in the ambient interval. Taking expectations gives a variance lower bound $c n$. Let the ambient interval tend to the line at each fixed $n$, then take $n\to\infty$ to conclude $f_F(t)>0$.

## 3. Identifying the obstruction

If $f_F(t)=0$, (12) is impossible. Subtract the value $c=F(\mathbf0)$ and put
$$
    W(b)=\sum_j z^j(F(T^j b)-c)
$$
for every finite perturbation of zero. It depends only on the number of ones. For $z\ne1$, translating the perturbation by one multiplies $W$ by $z$ without changing the count, so $W$ vanishes. For $z=1$, compare with the same number of widely separated individual ones. No translate sees two of them, so $W$ equals a fixed $a$ times their number.

In either case we are left with a local function $H$ vanishing on zeros for which every finite perturbation has zero weighted total. Here $H=F-c$ for $z\ne1$, and $H=F-c-aS_0$ for $z=1$. We spell out the finite graph argument giving $H=G-zG\circ T$. Use a window $[-h,h]$ containing the support of $H$, $h\ge1$. Vertices are words of length $2h$, and a word of length $2h+1$ gives an edge between its prefix and suffix with value $H$ on that word. Every closed walk from the zero vertex to itself has weighted sum zero, weighting its consecutive edges by $1,z,z^2,\ldots$. Indeed, pad this walk by zeros at both ends to obtain a finite perturbation, and shift the indices. For each vertex $v$, take the weighted sum of any path from $v$ to the zero vertex, starting with weight one. Its value $g(v)$ is independent of the path, by prepending a common path from zero to $v$ and comparing the resulting closed walks. All connecting paths exist by appending bits. Thus an edge $v\to w$ has value $g(v)-z g(w)$. Taking $G$ on the prefix gives the claim. At $z\ne1$ absorb the subtracted constant into $G$ by adding $c/(1-z)$.

Conversely, weighted sums of $G-zG\circ T$ telescope to bounded end terms. At $z=1$ the additional centered count term has variance $O(n^{2\beta})$ by (H). Both forms therefore have zero limiting variance per site. Finally $F=S_0$ passes test (12) for $z\ne1$ by moving a single one by one step.
