# Spectral behavior and negative correlations

Use (M), (H) and (I) from [the overview](README.md), and $\delta=1/2-\beta$. Define $C(r)=\operatorname{Cov}_\pi(S_0,S_r)$ for $r\in\mathbb Z$ and $C^-(r)=\max\{-C(r),0\}$. By [the absolute summability estimate](mixing.md) the structure factor
$$
           f(\theta)=\sum_{r\in\mathbb Z} C(r)e^{ir\theta}
$$
is continuous. It is the limit of
$$
        f_m(\theta)=m^{-1}\mathbb E\left|
                 \sum_{j=1}^m e^{ij\theta}(S_j-\rho)\right|^2
        =\sum_r (1-|r|/m)_+ C(r)e^{ir\theta}.
$$
Hence $f$ is real, even and nonnegative. By (H), $f(0)=0$.

## 1. Square-root regularity

With angular distance on the circle, we have
$$
 \big|\sqrt{f(\theta)}-\sqrt{f(\phi)}\big|\le C|\theta-\phi|^\delta,
 \qquad f(\theta)\le C|\theta|^{2\delta}\quad(-\pi\le\theta\le\pi).
                                                               \tag{5}
$$
For an integer $m\ge1$ let $a_m(\theta)$ be the $L^2$ norm of the same normalized Fourier sum under $\pi_{[1,m]}$, with the sites centered by their own means. The discrepancy estimate in [§1](mixing.md#1-cutting-an-interval) gives
$$
      |a_m-\sqrt{f_m}|\le C m^{-\delta},\qquad
      |a_{2m+1}-a_m|\le C m^{-\delta},
$$
uniformly in angle. For the second estimate, split into two intervals of length $m$ and the middle site. The centered sum on the two independent intervals has norm $\sqrt{2m/(2m+1)}\,a_m$ with the larger normalization. The discrepancy costs $O(m^{-\delta})$, and $a_m$ is bounded by the signed moment estimate (2) of the same proof. Iterating over lengths $m,2m+1,4m+3,\ldots$ shows $|a_m-\sqrt f|\le C m^{-\delta}$.

Here is a short inverse approximation argument to deduce (5). Write $A=\sqrt f$. By the two approximations,
$$
  |f_m(t)-f(t)|+|f_{2m}(t)-f_m(t)|
             \le C m^{-\delta}(A(t)+m^{-\delta}).
$$
Fix $t_0$ and $0<\varepsilon<1/2$. Set
$$
     H=\sup_t \frac{|A(t)-A(t_0)|}
                       {(\operatorname{dist}(t,t_0)+\varepsilon)^\delta}.
$$
For $m\le1/\varepsilon$ and $\operatorname{dist}(t,t_0)\le 1/m$, we have
$$
    |(f_{2m}-f_m)'(t)|\le
           C m^{1-\delta}(A(t_0)+(1+H)m^{-\delta}).
$$
Indeed, reproduce this trigonometric polynomial by convolution with the kernel $\sum_{j\in\mathbb Z}\chi(j/m)e^{ijx}$, where $\chi$ is smooth, compactly supported and one on $[-2,2]$. Its derivative has modulus at most $C m^2(1+m|x|)^{-3}$ for $|x|\le\pi$, by the triangle inequality and three summations by parts. Insert the preceding pointwise bound under the differentiated convolution and use $A(t-x)\le A(t_0)+H(2/m+|x|)^\delta$.

Take $t$ at distance $h\le1/2$ from $t_0$. With $b=h+\varepsilon$ choose a dyadic $M\le1/b$ larger than $1/(2b)$. Integrate the derivative estimates along the arc and sum for dyadic $m<M$. Both geometric series grow towards $M$ since $2\delta<1$, and $f_1$ is constant. Applying the pointwise approximation at $M$ to both ends gives
$$
 |A(t)^2-A(t_0)^2|\le C b^\delta(A(t)+A(t_0))
                       +C(1+H)b^{2\delta}.
$$
If the sum of the two values is positive, divide by it and use that it dominates their absolute difference. The resulting quadratic inequality gives
$$
 |A(t)-A(t_0)|/b^\delta\le C(1+\sqrt{1+H}).
$$
The same bound holds trivially if both values vanish or $h>1/2$, using boundedness in the latter case. Thus $H\le C(1+\sqrt{1+H})$ and $H$ is bounded independently of $\varepsilon,t_0$. Letting $\varepsilon$ go to zero proves (5).

## 2. Reciprocal bound

We recall the interpolation argument of [ARW-Critical, diffuse, §4](https://github.com/nitromannitol/ARW-Critical/blob/ba9ff0c6878d8b4bc0741859bd93dfb69c22888a/supplementary/stationary-state/diffuse.tex). For normalized angular measure $dm=d\theta/(2\pi)$,
$$
                         \int \frac{dm}{f}<\infty .                \tag{6}
$$
Indeed, for a trigonometric polynomial $P(\theta)=\sum c_j e^{ij\theta}$, (I) implies
$$
 \int |P|^2 f\,dm
   = \mathbb E\left|\sum_j c_j(S_j-\rho)\right|^2
   \ge |c_0|^2\,s(1-\rho),
 \qquad s=\lambda/(1+\lambda).
$$
Condition on all bits except zero and use $p(1-p)\ge s(1-p)$ for the conditional occupation probability $p$. Trigonometric polynomials are dense in $L^2(f\,dm)$. The functional $P\mapsto c_0=\int P\,dm$ is thus represented there by some $g$, and uniqueness of Fourier coefficients gives $\overline g f=1$ almost everywhere. This proves (6).

## 3. Negative tail at every scale

The summation identity $f(0)=0$ gives
$$
          f(t)=-2\sum_{r\ge1} C(r)(1-\cos rt).
$$
Write $B_R=\sum_{r>R} C^-(r)$. First,
$$
 \sum_{m\ge1}\frac{2^{-m}}{B_{2^m}+2^{-2m}
                   \sum_{r\le 2^m,\ r\ge1} r^2 C^-(r)}<\infty .       \tag{7}
$$
Indeed for $R=2^m$ the denominator, times a fixed constant, bounds $f$ throughout $[1/(2R),1/R]$. Apply (6) on these disjoint bands. In particular
$$
              \limsup_{r\to\infty}
              \frac{r^2 C^-(r)}{\log r\,\log\log r}=\infty.         \tag{8}
$$
A finite limsup would bound the denominator by $O(2^{-m}m\log m)$, contradicting (7). Thus large negative correlations recur even if other lags have arbitrary signs.

To control the entire negative tail at each scale we also prove
$$
            \sum_{m\ge1}\frac{2^{-m(1+2\beta)}}{B_{2^m}}<\infty,
       \qquad \lim_{R\to\infty} R^{1+2\beta} B_R=\infty .           \tag{9}
$$
Set $b_R=2 f_{2R}-f_R$. Its weight on a Fourier coefficient is one for $|r|\le R$, decreases linearly to zero at $2R$, then vanishes. For $|t|\le1/(2R)$ we claim
$$
      f(t)\le |b_R(t)-b_R(0)|+4B_R
             \le C R^{1+2\beta}t^2+4B_R .
$$
The first inequality follows by subtracting the weighted sum from the identity for $f(t)$. For the second, for $k=0,1,2$ and $a\in\{R,2R\}$, summation by parts gives
$$
 \left\|\sum_{j=1}^a j^k e^{ijt}(S_j-\rho)\right\|_2
                   \le C a^{k+\beta}
$$
by (H), since the coefficient sequence has maximum and total variation at most $C a^k$. Differentiate the squared norms twice and use Cauchy–Schwarz. This gives $|b_R''|\le C R^{1+2\beta}$ and evenness gives $b_R'(0)=0$. Integrate $1/f$ on the disjoint bands $[x/2,x]$ with $R=2^m$, $x=R^{-1-2\beta}/2$. Their integrals are at least $c x/(x+B_R)$. These lower bounds are summable, so $x/B_R$ is eventually finite, tends to zero and is summable as well. Monotonicity between dyadic radii gives the full limit in (9).

## 4. Implications for the proposed exponent

Suppose $|C(r)|=r^{-\alpha+o(1)}$ with no zeros for all large $r$. Then
$$
             1+\delta\le\alpha\le2 .
$$
The first inequality uses the lower bound on every term of a dyadic block implicit in the hypothesis, compared with (1). The upper bound follows from (8). If the correlations have eventual constant sign, that sign is negative by (8), and (4) improves the first inequality to $\alpha\ge1+2\delta$. No eventual sign, absence of zeros or existence of a single exponent is assumed in (5)–(9).
