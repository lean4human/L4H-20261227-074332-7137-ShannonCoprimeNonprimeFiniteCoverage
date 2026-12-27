# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Positive even numbers below 12658 in the first ten thousand terms of Shannon’s sequence

## Original statement

    For every positive even integer $k<12658$ there is an index $1\le n\le10000$ with $a(n)=k$.

## Source or original work

    Scott R. Shannon reported the finite range on February 21, 2026 and supplied the table of ten thousand terms.

## Definitions and assumptions

    Set $a(1)=1$ and for $j\ge1$ write
    $$S_j=\sum_{i=1}^j a(i),\qquad P_j=\prod_{i=1}^j a(i).$$
    For each $n\ge2$, take $a(n)$ to be the least positive integer $k$ absent from $a(1),\ldots,a(n-1)$ such that
    $$\gcd(S_{n-1}+k,P_{n-1}k)=1$$
    and neither $S_{n-1}+k$ nor $P_{n-1}k$ is prime. Both quantities include the candidate. The search ranges over all unused positive integers.
