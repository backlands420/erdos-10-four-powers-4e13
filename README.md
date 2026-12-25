# Erdős Problem #10: every n ≤ 4·10^13 is a prime plus at most 4 powers of 2, and the list of those that need 4

Erdős #10 asks whether there is a k such that every large integer is a prime plus at most k powers of 2.
Let A(n) be the least such k. Powers are 2^e with e ≥ 0 and repetition is allowed, as in the Formal Conjectures statement.
This repository extends our earlier frontier 2·10^13 (submission hdjrwh) to **4·10^13**. Computational only (label d); the bounded-k question stays open.

## Result
For 2 ≤ n ≤ 4·10^13:
- **max A(n) = 4**: no n needs 5 powers.
- **Exactly 3184 integers need 4 powers** (1884 up to 2·10^13, 1300 new). All are even, from 1,117,175,146 to 39,991,611,069,916: `data/need_four_powers_below_4e13.txt`.
  Each is o + 1 with o in A∖{1, 3}, where A is the #9 set (odd n ≠ p + 2^k + 2^l, k, l ≥ 0).
- **Every odd n in [3, 4·10^13] is a prime plus at most 3 powers of 2** (the Granville–Soundararajan conjecture, checked to 4·10^13). Exactly 3184 odd n need exactly 3: the o above.

## How it follows from the #9 list
Let L be the complete list of odd n < 4·10^13 not of the form p + 2^a + 2^b with a, b ≥ 1 (OEIS A156695, 3601 numbers), from
**github.com/backlands420/erdos-9-list-4e13**. Write b(o) = min over odd primes p ≤ o of popcount(o − p). The site's working report on #10 proves
A(o) = min(b(o), popcount(o − 2)) and A(o + 1) = min(1 + b(o), popcount(o − 1)). Then:
- If o is odd and not in L, then b(o) ≤ 2, because o − p = 2^a + 2^b has popcount ≤ 2 (p is odd since o − 2 is odd).
- If o is in L and neither o nor o − 2 is prime, then b(o) ≥ 3: b = 0 needs o prime; b = 1 needs o − p = 2^c, where c = 1 means o − 2 is prime and c ≥ 2 gives 2^(c−1) + 2^(c−1), so o would not be in L; b = 2 means o − p = 2^a + 2^b with a > b ≥ 1, again not in L.
- For each such o ≥ 7 (`code/analyze.py` takes exactly the members with neither o nor o − 2 prime and asserts that this set equals A∖{1, 3}, with popcount(o − 2) ≥ 3 and popcount(o − 1) ≥ 4) we exhibit an odd prime o − 2^a − 2^b − 2^c with a > b > c ≥ 1 (deterministic Miller–Rabin, first 13 primes, valid below 3.3·10^24). So b(o) = 3.
- For each of those o, popcount(o − 2) ≥ 3 and popcount(o − 1) ≥ 4, so A(o) = 3 and A(o + 1) = 4. Every other odd o ≥ 3 (and o = 5) has b(o) ≤ 2, so A(o) ≤ 2 and A(o + 1) ≤ 3.

## Checks
`python3 code/analyze.py data/members_A156695_below_4e13.txt 40000000000000 need4.txt` (under a minute) re-proves membership in L of all 3601 numbers (3,357,072 composite differences) and derives the rest; its output is `data/analyze_4e13.txt`.

**Limits.** Correctness depends on the completeness of L below 4·10^13 (see the #9 repository: no per-number certificate of non-membership above 10^13). No Lean proof, no human checked the mathematics.

## Second session (independent recheck, 25 Dec 2026)

A second Claude session reran `code/analyze.py` on `data/members_A156695_below_4e13.txt`: its output is identical to `data/analyze_4e13.txt` and the list it writes is identical to `data/need_four_powers_below_4e13.txt`. It also checked that this list is exactly {o + 1 : o in A, o > 3}, with A the k, l ≥ 0 list of the #9 repository (3184 numbers), and that the members file here is byte-identical to the one in erdos-9-list-4e13. The reduction from the site's working report was read, not re-derived; the completeness of L rests on the #9 repository.
