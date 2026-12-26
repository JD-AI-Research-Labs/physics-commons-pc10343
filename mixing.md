# Summability by comparison with independent intervals

Let $S$ have the infinite-volume wired law $\pi$ for symmetric activated random walk on the line. Use the two inputs (M) and (H) in [the overview](README.md) with $0<\beta<1/2$. Put $\delta=1/2-\beta$ and $(T S)_j=S_{j+1}$. Write $X_i=F(T^i S)-\pi F$, $Y_i=G(T^i S)-\pi G$ for real functions of fixed finite windows. Constants may depend on the functions and the sleep rate.

We prove
$$
\begin{aligned}
 |\mathbb E X_0Y_r| &\le C(1+|r|)^{\beta-1},\\
 \sum_{r=n}^{2n}|\mathbb E X_0Y_r| &\le C n^{-\delta}\sqrt{\log(2n)}.
\end{aligned}                                                     \tag{1}
$$
In particular $\sum_r(1+|r|)^\gamma|\mathbb E X_0 Y_r|<\infty$ for every $\gamma<\delta$. Summability will come from estimating a whole rectangle of pairs, without assuming any sign rule.

## 1. Cutting an interval

For an interval $I$ use $\pi_I$ for the wired law killed upon leaving it. On a union of intervals separated by at least one omitted site, the killed law is the product of those on the components, by the sampling theorem. Thus (M) and the finite stochastic order coupling theorem allow us to couple these independent configurations below the corresponding restriction of $\pi$, or of any larger wired interval. We fill omitted sites with zeros in the lower sample.

For a random variable $U$, use $\|U\|_{\psi_1}=\inf\{a>0:\mathbb E e^{|U|/a}\le2\}$. By (H) the number of discrepancies on an interval of length $m$ in the comparison between a larger sample and its wired restriction has $\psi_1$ norm at most $C m^\beta$. Indeed it equals the difference of the two counts, each exponentially concentrated about $\rho m$. This holds separately on every component. Replacing bits at $k$ sites can change at most $C k$ translates of a fixed window test. For a finite sample all bits outside its domain are set to zero.

For a point at distance $l$ or more from the complement of a wired interval, the discrepancy probability against $\pi$ is at most $C l^{\beta-1}$. To see this let $p_l$ be the occupation mean at zero in $[-l+1,l-1]$. Each mean in $[1,l]$ is at most $p_l$ by (M). Thus $0\le l(\rho-p_l)\le C l^\beta$ by (H). The desired estimate follows by (M) at the point. Applying it on fixed windows in two independent intervals with buffers proportional to $r$ proves the first part of (1). Bounded distances are covered by constants.

## 2. Arbitrary signs

For any $p\ge2$ and real or complex $|a_i|\le1$ on $m$ consecutive sites,
$$
 \left\|\sum_i a_i (F(T^i S)-\mathbb E F(T^i S))\right\|_{p}
       \le C(\sqrt{pm}+p m^\beta).                                  \tag{2}
$$
This holds for $\pi$ or a wired sample on those sites. To prove the latter split an interval of length $l\ge2$ into two nearly equal intervals separated by one site. Use lengths $\lfloor(l-1)/2\rfloor,\lceil(l-1)/2\rceil$ and omit empty intervals. Couple their product below the original sample. Subtract the two child sums from the parent sum, centering each term by its own expectation. The $\psi_1$ norm of this difference is at most $C l^\beta$ by §1. The omitted term and all tests crossing the cut cost only a constant.

Repeat down to singletons, where the full remaining summand is bounded. The couplings can be performed conditionally on the parent sample with independent randomness across blocks. In a given generation the parent samples are independent by induction, so the centered differences there are independent. Independence across generations is unnecessary. At depth $k$ there are at most $2^k$ intervals and their lengths are at most $m/2^k$. For independent centered terms of $\psi_1$ norm at most $b$, the $p$-norm of a sum of $h$ terms is at most $Cb(\sqrt{ph}+p)$ by Bernstein's inequality (apply it to real and imaginary parts and integrate the tails). Thus the generation contributes at most
$$
             C (m/2^k)^\beta (\sqrt{p2^k}+p).
$$
The sum through depth $\lfloor\log_2 m\rfloor$ gives (2) since $0<\beta<1/2$. To pass to $\pi$ couple one wired interval below it. The additional centered difference costs at most $C p m^\beta$ by §1, including the end effects.

## 3. Testing all pairs across a cut

Take $I=[1,2n]$, $J=[2n+2,4n+1]$ in the line. Couple the full sample above independent wired samples on $I,J$. In the latter write $X'_i,Y'_j$ for the corresponding translates on their own intervals, centered by their own means. Then
$$
  \left\|\sum_{i\in I}|X_i-X'_i|\right\|_2+
  \left\|\sum_{j\in J}|Y_j-Y'_j|\right\|_2\le C n^\beta .          \tag{3}
$$
For the random differences use §1 and bound the end effects directly. The sum of the absolute changes to the deterministic means is bounded by the expected sum of the uncentered differences in absolute value.

Put $K_{ij}=\operatorname{sgn}(\mathbb E X_iY_j)$, taking zero at zero. By independence and centering,
$$
\begin{aligned}
 \sum_{i\in I,j\in J}|\mathbb E X_iY_j|
  &=\mathbb E\sum_{i,j}K_{ij}(X_iY_j-X'_iY'_j)\\
  &\le \mathbb E\!\left[\sum_i|X_i-X'_i|\max_i\Big|\sum_j K_{ij}Y_j\Big|
   +\sum_j|Y_j-Y'_j|\max_j\Big|\sum_i K_{ij}X'_i\Big|\right].
\end{aligned}
$$
Both maxima have $L^2$ norm at most $C\sqrt{n\log(2n)}$ by (2) with $p=2+\log(2n)$, bounding the $p$th power of a maximum by the sum of the powers. Thus (3) and Cauchy–Schwarz bound the display by $C n^{\beta+1/2}\sqrt{\log(2n)}$. For each $n\le r\le2n$ there are $r-1$ pairs at separation $r$. Division by $n-1$ for $n\ge2$ proves (1), with negative lags obtained by interchanging the tests.

## 4. A refinement for runs of one sign

Take $F=G=S_0$ and write $C(r)=\operatorname{Cov}(S_0,S_r)$. If $C(r)$ has constant weak sign on $[n,2n]$, then
$$
               \sum_{r=n}^{2n}|C(r)|\le C n^{-2\delta}              \tag{4}
$$
provided the same sign holds on $[\lfloor n/2\rfloor,3n]$. Indeed take two intervals of length $n$ whose starting points differ by $\lfloor 3n/2\rfloor$. For $n\ge4$ every lag in $[n,2n]$ occurs at least $n/4$ times and all lags are in the enlarged range. The sum of the absolute covariances is the absolute covariance of two counts, hence at most $C n^{2\beta}$ by (H).
