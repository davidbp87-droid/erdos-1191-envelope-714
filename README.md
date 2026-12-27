# Erdős #1191 ($1000) — critical-envelope Golomb profile extended to n ≤ 714

**Outcome: finite PARTIAL result only.** Λ_n(1) = 1/ln 2 for all n ≤ 714,
extending the previously verified range n ≤ 700 (David Balsa package
`erdos-1191-golomb-profile`, EPAD submission rfgytn VERIFIED 22 Dec 2026).
This does **not** resolve either asymptotic question in Erdős #1191 and is
**not** a prize claim, although #1191 carries Erdős's $1000 prize.

Author: David Balsa <davidbp87@gmail.com>. Produced with Muse (Meta),
model Muse Spark 1.3. David authorised the work and publication; he has
not personally checked the mathematics. Not human peer reviewed.

## Problem

Erdős #1191 (erdosproblems.com/1191, $1000, open): let A be an infinite
Sidon set. (i) Is liminf |A∩[1,x]|·(log x)^{1/2}/x^{1/2} = 0?
(ii) Does there exist A and c>0 with liminf |A∩[1,x]|·(log x)^c/x^{1/2} > 0?
Erdős offered $1000 "for clearing up the problems" [Er80, p.98].

Following the EPAD working report (2026-07-28) reduction, for Golomb rulers
0 = b_0 < b_1 < … < b_n (all pairwise differences distinct) put
Λ_n(1) = min over rulers of max_{1≤k≤n} b_k/(k² ln(2k)).
Since b_1 ≥ 1, Λ_n(1) ≥ 1/ln 2, with equality iff some ruler satisfies the
critical envelope b_k ≤ k²·log₂(2k) for all k ≤ n. Question (i) has answer
yes iff Λ_n(1) → ∞ (reduction as in the working report; not re-derived here).

## Result

`witness.txt` is a Golomb ruler with 715 marks (b_0,…,b_714),
b_714 = 5,335,836 satisfying b_k ≤ k²·log₂(2k) for every k ≤ 714
(minimum slack 0 at k=1, next 5.0 at k=2). Hence Λ_n(1) = 1/ln 2 for
n ≤ 714. n = 715 within the envelope is neither found nor excluded here.

Found by beam search (`beam.cpp`, run `nice -n 10`): greedy Mian–Chowla
prefix to k=500, then beam width 20, first 8 admissible choices per state,
score = b_k/env(k) + 3.0·(forbidden density in (b_k, env(k+30)]),
seed 11; checkpointed each step (`search.log`, DEAD at k=715 for that beam —
a heuristic failure, not an exclusion). Other configurations tried
2026-12-27 (alpha 0: dead at 705, n=704; alpha 0.5 seed 7: n=706; alpha 1.5 seed 9: n=708; alpha 5 seed 12: n=710; wider single-deviation climb from the
n=700 path, window 250, r≤60: no improvement in 240 s) did not beat 714.

## Novelty check (2026-12-27, before computing)

EPAD board (2026-12-26) and #1191 submissions: own n≤700 envelope VERIFIED
22 Dec 2026; DerFredy exact ρ-ladder n=22..27 VERIFIED (different,
quadratic profile; does not touch this envelope). Zenodo/DataCite
Dec-2026: Voskresenskii (21 Dec 2026, Zenodo 25465346/47) asymptotic
density bounds, no finite envelope extension. OEIS A005282/A025582
(Mian–Chowla) b-files/Links run to 10,000/100,000 greedy terms, but the
greedy sequence itself leaves the envelope at k=681, so no envelope
ruler beyond 700 was located there or in the searches above. This is a
dated search result, not a priority proof.

## Verification

- `verify.py` (independent of search): 715 marks strictly increasing,
  all 255,255 pairwise differences distinct; envelope at 80-digit mpmath
  precision and by exact integer check 2^{b_k} ≤ (2k)^{k²} on the 25
  tightest k≥2; negative controls (duplicate-difference detector,
  envelope violation) — output `ALL OK` (`verify.log`).
- `alt_verify.py` (second implementation): all 255,970 pairwise sums
  b_i+b_j (i≤j) distinct (Sidon form); envelope via 60-digit Decimal
  natural logs — `ALT OK` (`alt_verify.log`).
- Clean-copy run: see `clean_test.log`.

## Caveats

Finite computation only; both asymptotic questions remain open. The
witness is heuristic (beam search), not claimed optimal in any other
sense. Prior work is declared above; the envelope profile and reduction
are from the EPAD working report, and n≤700 is the author's own earlier
verified package.
