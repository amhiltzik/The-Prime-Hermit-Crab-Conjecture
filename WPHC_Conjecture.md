# Prime Factorization as a Geometric Optimization Principle

## The Weak Prime Hermit Crab Conjecture and Its Asymptotic Constant

**A. M. Hiltzik** · December 2026 · Private review draft

*“As the natural numbers proceed to infinity, they must necessarily shift into higher-ordered convex hulls, optimized for cost, much like a hermit crab, when it outgrows its shell, must seek out another of the perfect size.”*

## Abstract

We formulate a minimum-weight basis problem for truncated additive arithmetic functions using expected convex hull half-perimeters. We prove support minimality, large-prime optimality, and, using the prime number theorem, a universal leading asymptotic cost. Exact optimality remains conjectural.

## 1\. Definitions

N >= 2 is an integer, q is prime, and F\_q is the field modulo q. V consists of functions f:{1,...,N}->F\_q with f(1)=0 and f(ab)=f(a)+f(b) whenever ab<=N. Write b\_p(n)=v\_p(n) mod q for each prime p<=N. Unique factorization gives f(n)=sum\_p f(p)b\_p(n); evaluation at primes proves independence. Thus dim V=pi\_count(N), the prime counting function. S\_f={n:f(n)!=0}. In particular S\_b\_p={n<=N:v\_p(n) is nonzero modulo q}; this need not contain every multiple of p. For p>sqrt(N) it does. The field q also affects the admissible coefficient combinations.
For a finite set S of positive integers, G(S) is the infinite-time average of the half-perimeter of conv{exp(it log n):n in S}. A segment has half-perimeter equal to its length; a singleton and empty set cost zero. Rational independence of prime logarithms (unique factorization) and continuous torus equidistribution imply G(S)=E\[half-perimeter of conv{Z(n):n in S}], where Z(p) are independent uniform unit complex numbers and Z(n)=product\_p Z(p)^v\_p(n). The integrand is continuous on the finite prime torus: finite hulls vary continuously in Hausdorff distance, and their half-perimeters are continuous by the support-function integral. G is monotone under inclusion, invariant under common integer scaling, and bounded by pi (the circle constant). Every distinct pair has uniform relative angle, so G(pair)=4/pi. For three distinct points, half the sum of three chord lengths gives G(triple)=6/pi.

## 2\. Conjecture (WPHC)

For any basis B of V define C(B)=sum\_{f in B} G(S\_f). Let C\_min=min\_B C(B) and C\_prime=sum\_p G(S\_b\_p). Conjecture: C\_min=C\_prime for every N,q. No uniqueness is asserted. Equivalent local condition: if f=sum\_r c\_r b\_r and c\_p!=0 then G(S\_f)>=G(S\_b\_p). Necessity: replace b\_p by f. Sufficiency: the invertible coefficient matrix of any basis has a nonzero determinant term, matching its vectors to distinct primes with nonzero coefficients. Sum the local inequalities. This is the minimum-weight vector matroid exchange criterion.

Tie lemma. If x in S has a prime divisor r dividing no other element of S, then Z(x) is uniform independently of the remaining points: condition on all phases except Z(r), and use invariance of uniform measure under the nonzero integer power v\_r(x). Replacing x by a point with the same private-prime property relative to the unchanged set preserves G. For N=23,q=2, f=b\_2+b\_11 swaps 22 for 11 in S\_b\_2, leaving T={2,6,8,10,14,18}; hence the local costs tie exactly.

## 3\. Support lemma

Under the same local condition, |S\_f|>=|S\_b\_p|. Partition integers into chains m*p^j, j=0,...,L, p not dividing m. Along a chain f=f(m)+j*c\_p. Its zeros occupy one residue class mod q; class zero is at least as frequent as any other in the initial interval. The zeros of b\_p occupy class zero. Sum over chains. Corollary: any cost nondecreasing solely with support cardinality is minimized by the prime basis. Also the local geometric inequality holds if |S\_b\_p|<=3, by the exact small-set costs and monotonicity.
Counterexample to increasing linear placement X: N=6,q=3, b\_2 support {2,4,6}, b\_3 {3,6}, b\_5 {5}. Replace b\_2 by b\_2-b\_3, support {2,3,4}. Sum of diameters decreases by X(6)-X(4)>0. For X(n)=n, 7 becomes 5.

## 4\. Saturation lemma

For k=|S|>=1, 0<=pi-G(S)<=pi^3/(2k). Proof: multiply all Z(n) by an independent uniform rotation U. Each pair is independent uniform: its ratio is a nontrivial character of the prime torus, hence uniform; the first rotated point is uniform independently of that ratio. Let K\_x count points in a fixed arc of fraction x of the circle. E K\_x=kx, Var K\_x=kx(1-x). Chebyshev gives Pr(K\_x=0)<=(1-x)/(kx) for x>0. Let D be distance in turns from a fixed direction to the nearest point. Pr(2D>x)=Pr(K\_x=0) for the centered arc. Cauchy's perimeter formula gives G=pi E cos(2pi D), including degenerate hulls by continuity. Integrating the derivative of cos(pi x) gives pi-G=pi^2 integral\_0^1 sin(pi x) Pr(K\_x=0) dx. Since sin(pi x)<=pi x, the bound follows by integrating (1-x)/k. In particular G tends uniformly to pi as k grows.

Worst-case sharpness. For S={1,2,4,...,2^(k-1)}, with probability 1/k the phase of 2 is within 1/(2k) turns of zero. All points then lie in a semicircle, whose convex hull has half-perimeter at most 1+pi/2 (not 2). Otherwise the cost is at most pi. Thus pi-G(S)>=(pi/2-1)/k. The uniform order 1/k cannot be improved using cardinality alone.

## 5\. Partial optimality

If |S\_f|<=k and N>=(2k+1)^2, every active prime r satisfies k>=floor(N/r)-floor(N/r^2)>=floor(N/r)/2 by the support lemma. Thus r>N/(2k+1)>=sqrt(N). No two active primes divide the same integer <=N, so S\_b\_p is contained in S\_f and monotonicity applies.
Large-prime theorem: if c\_p!=0 and p>=7^(1/3) N^(2/3), the local inequality holds without a support bound. The threshold implies p>sqrt(N), so S\_b\_p={p,2p,...,mp}. If no other active prime r has pr<=N, inclusion holds. Otherwise |S\_f|>=|S\_b\_r|>=floor(N/r)/2>=p/2. Saturation yields G(S\_f)>=pi-pi^3/p. Put m=floor(N/p). If m=1 the target costs zero. Otherwise its cost is at most m sin(pi/m), the regular polygon maximum (concavity of sine applied to circular gaps, allowing zero gaps). Taylor's inequality gives m sin(pi/m)<=pi-pi^3/(7m^2), since 1/6-pi^2/480>1/7. The threshold implies p>=7m^2, proving the claim.

## 6\. Asymptotic optimality

Determinant matching and the preceding theorem give 0<=C\_prime-C\_min<=pi\*pi\_count(7^(1/3) N^(2/3)). Chebyshev bounds for prime counting give O(N^(2/3)/log N). For N>=6 every prime p<=N/2 has at least two support points: p and 2p for odd p, and 2 and 6 for p=2. Thus C\_prime >= (4/pi) pi\_count(N/2), which is bounded below by a positive constant times N/log N by Chebyshev. Consequently C\_min/C\_prime tends to 1 uniformly in q, and the proportion of protected primes tends to one, without PNT. The prime number theorem (PNT) is used in section 7.

## 7\. Constant and asymptotic

Define g\_m=G({1,...,m}), delta\_m=g\_m-g\_(m-1) for m>=2. Define A=sum\_{m>=1} g\_m/\[m(m+1)]=sum\_{m>=2} delta\_m/m by telescoping. The series converge since 0<=g\_m<=pi, g\_m nondecreasing, and g\_1=0. Exact g\_2=4/pi, g\_3=6/pi. Monotonicity and boundedness give 8/(3pi)<=A<=7/(6pi)+pi/4. For p>sqrt(N), S\_b\_p={p,2p,...,mp}, m=floor(N/p), so G=g\_m independently of q. Smaller primes contribute at most pi sqrt(N). For each fixed m, PNT gives \[pi\_count(N/m)-pi\_count(N/(m+1))]/(N/log N) -> 1/\[m(m+1)]. For fixed cutoff M the first M families therefore converge to the corresponding partial series. The remaining normalized cost has limsup <=pi/(M+1), by PNT and boundedness. Let M grow. This proves C\_prime\~A N/log N, uniformly in q, and section 6 gives C\_min\~A N/log N and C\_min/pi\_count(N)->A. This does not prove PNT independently or the exact conjecture.

## 8\. Computation

A\_M=sum\_{m<=M} g\_m/\[m(m+1)]. Saturation gives 0<=pi/(M+1)-(A-A\_M)<=pi^3/(4M^2), using sum\_{m>M} 1/\[m^2(m+1)]<= integral\_M^infinity x^(-3) dx. To reproduce: use NumPy default\_rng(42), 32768 independent rows of uniform prime angles in turns, primes <=100, exponent matrix E\[p,n]=v\_p(n), angles=(U@E)%1. For each row and m, sort first m angles, sum sin(pi*d) over cyclic gaps d; substitute exact g\_2,g\_3 in the weighted partial sum. Average row sums (not independent estimates across m). Reported rerun: partial mean 1.0250467130369765, SE .00033717553233470783. Tail upper .031104877758314782, tail error <=.0007751569170074954. Hoeffding: row range width <=pi*(1/4-1/101), half-width width*sqrt(log(200)/(2*32768)); adding tail bounds yields nominal 99% interval \[1.04859425,1.06293377]. This is statistical, not certified floating-point arithmetic. Midpoint estimate 1.0557640. A normal-approximation 99% interval, using 2.576 SE and the full deterministic tail range, is \[1.054507,1.057021] (approximate, not a rigorous confidence guarantee). Claude independently reports reproducing the simulation. Deterministic quadrature or interval arithmetic remains future work.

## 9\. Dirichlet identity

F(N)=sum\_{p<=N} g\_floor(N/p)=sum\_{m<=N} delta\_m\*pi\_count(N/m). Set F(0)=0. For Re(s)>1, sum\_{n>=1}(F(n)-F(n-1))/n^s=H(s)P(s), H(s)=sum\_{m>=2}delta\_m/m^s, P(s)=sum\_p p^(-s). Absolute convergence and convolution justify the identity. A=H(1). |F-C\_prime|<=pi sqrt(N). Since delta\_m>=0 and sum delta\_m<=pi, H converges absolutely on Re(s)>=0. Along real s decreasing to 1, H(s)P(s)\~A log(1/(s-1)); a Tauberian alternative would require additional boundary hypotheses, not merely this real-axis asymptotic. No independent PNT proof is claimed.



## 10\. Obstruction and independent review

Universal interval minimality G(S)>=g\_|S| is false. Exactly, g\_4=11/pi-12/pi^2, whereas G({1,2,8,16})=8(4-sqrt(2))/(3pi), strictly smaller. For the first identity, condition on the angles of {1,2,4}; the extra point 3 is independent uniform. A gap of length d in turns contributes in expectation L(d)=(1-d)sin(pi d)+2(1-cos(pi d))/pi after insertion. The three gaps of {1,2,4} have, up to ordering, distributions uniform on \[0,1/2], \[0,1/2], \[0,1]. Hence g\_4=4 integral\_0^(1/2) L(d) dd+integral\_0^1 L(d) dd, giving the stated formula. For the second identity, sort the fractional parts of 0,t,3t,4t and integrate the sum of sin(pi d) over their cyclic gaps. The order changes only at 0,1/4,1/3,1/2,2/3,3/4,1. On each interval each gap is affine in t, giving the stated exact expression by elementary integration. The strict comparison follows, for example, from pi>3.14 and sqrt(2)>1.414. This rules out a universal interval comparison but not WPHC, which concerns admissible supports with an active prime. Improvements to the large-prime theorem must exploit structure beyond the general cardinality saturation bound if using that same proof strategy. The unresolved region includes small primes as well as the intermediate window above sqrt(N); supports of size at most three are already protected.

An independent AI review by Claude (Anthropic), supplied by the author, reports checking sections 1–9, reproducing the computation, and finding no significant violations in Monte Carlo enumeration of q=2,N<=26; q=3,N<=15; q=5,N<=13; q=7,N<=10, using 200,000 shared samples and follow-up runs for apparent ties. These are reported results, not independently rerun here or exhaustive exact certificates. The review identified the interval obstruction numerically and proposed the tie lemma and saturation sharpness example; the latter's semicircle bound is corrected above. Further targeted searches, structural saturation estimates, and priority checks remain open.

## Future research: weak and strong

The weak conjecture concerns optimality of prime generators; the strong conjecture asks whether independent geometric estimates can recover quantitative prime-distribution information. The labels express ambition, not a proved implication. A provisional SPHC objective is to establish the minimum-cost asymptotic without PNT and justify an inversion recovering prime counting. The finite-time cost G\_T retains gaps: for fixed T>0 and h>0, p G\_T({p,p+h}) tends to hT/2, by the small-angle chord formula. This applies to all integer pairs, not just primes, and does not prove twin prime infinitude.

## Attribution and status

A. M. Hiltzik originated the motivating conjecture, analogy, and research direction. Claude (Anthropic) supplied an independent AI review and suggested additional results, as described in section 10. ChatGPT (OpenAI) substantially assisted mathematical formalization, proof development, computation, and drafting. This is a private-review draft, not peer reviewed. Priority is unestablished; no equivalence with unrestricted arithmetic tensor geometry is claimed. The numerical estimate is statistical. The epigraph is the author’s revised formulation of the original Hermit Crab analogy.

## Background references (starting points, not a verified priority bibliography)

* K. Soundararajan and M. W. Xu, Central limit theorems for random multiplicative functions, arXiv:2212.06098.
* B. Efron, The convex hull of a random set of points, Biometrika 52 (1965), 331–343.
* R. Schneider, Convex Bodies: The Brunn–Minkowski Theory, 2nd ed., Cambridge University Press, 2014 (perimeter and mean width).
* T. M. Apostol, Introduction to Analytic Number Theory, Springer, 1976 (prime counting and Dirichlet convolution).

