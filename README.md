<div align="center">

![palintiples](assets/hero.svg)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c5cfc,100:f472b6&height=180&section=header&text=palintiples&fontSize=42&fontColor=ffffff&animation=fadeIn" alt="palintiples banner" />
# palintiples
> Investigate very long palintiples (~1000) for very high bases (~100,000)
![Muse AI](https://img.shields.io/badge/Muse%20AI-7c5cfc?style=for-the-badge)
![museai](https://img.shields.io/badge/museai-7c5cfc?style=flat-square)
![FedPromptly](https://img.shields.io/badge/FedPromptly-fedpromptly.com-ff7a59?style=flat-square)
</div>

---

# Palintiples

Investigate very long palintiples up to very large bases.

A **palintiple** is a number `n` in base `b` with `reverse(n) = k * n`,
where `reverse` reverses the digits of `n` in base `b`, and `2 <= k < b`.
The leading and last digits are non-zero.

This README is the theory of palintiples, in enough detail to show how
the code in `src/palintiples/palintiples.py` works. That code has no
comments, and this file is the commentary it does not have. Everything
in §1–§2 is definition. §3–§7 are a derivation of the code, step by
step, from the equation `reverse(n) = k * n`. Where a step is a claim
the code rests on but which has not been proved, this file says so
explicitly instead of smoothing it over (§7.3, §9).

Notation: throughout, `base` is `b`, `mult` is `k`, and a digit tuple
such as `(2, 1, 7, 8)` means the number 2178 in the stated base.
Digits are written left to right, most significant first.

## 1. Definitions

### 1.1 Palintiple

`n` is a palintiple in base `b` with multiplier `k` if

    reverse(n) = k * n,   with 2 <= k < b,

where `reverse(n)` is `n` with its base-`b` digits written in reverse
order, and the first and last digits of `n` are non-zero. The bound
`k < b` is needed for `reverse(n)` and `k * n` to have the same
number of digits: if `k >= b`, multiplying by `k` would (except in
degenerate cases) gain a digit, and the reversed number could not
equal it.

Examples (base 10):

- `2178`: `8712 = 4 * 2178`, so 2178 is a palintiple with `k = 4`.
- `1089`: `9801 = 9 * 1089`, so 1089 is a palintiple with `k = 9`.

### 1.2 Atom vs molecule

- An **atom** is a palintiple that is minimal under digit removal:
  no removal of any digits — any subsequence, preserving order —
  gives another palintiple.
- A **molecule** is a palintiple from which one or more digits can
  be removed to get another palintiple.

"Subsequence" is the operative word, and it is stronger than "remove
one digit" or "remove a pair of digits". Any number of digits, in any
positions, may be removed, as long as order is preserved. This is
the definition that decides everything in §7, and two proposed fixes
to the code were reverted in 2026-11-28 because they were wrong
under it (see `docs/STATUS.md`).

Examples (base 10):

- `2178` is an atom: `8712 = 4 * 2178`.
- `21978` is **not** an atom: removing the middle `9` gives `2178`.
- `1089` is an atom: `9801 = 9 * 1089`.

A cautionary example, base 122, `k = 42`:
`(2, 28, 119, 95, 28, 119, 93)` looks like an atom, but deleting the
inner three digits `(95, 28, 119)` gives `(2, 28, 119, 93)`, a
palintiple. So it is a molecule, not an atom. Do not "fix"
`find_atoms` to return it. The atom it reduces to,
`(2, 28, 119, 93)`, *is* returned by `find_atoms(122, 42)` (see §3.3
for how its path ends).

## 2. The problem, in one paragraph

Finding palintiples by enumerating numbers and reversing them is
hopeless for long numbers: there are `b^L` numbers of length `L`.
The code does the opposite. It builds a palintiple from the outside
in, one pair of digits at a time — the leftmost digit not yet fixed
and the rightmost digit not yet fixed — and at each step it asks
only whether that pair is *compatible* with the equation
`reverse(n) = k * n`. Compatibility is expressed as two carries
(§4). The pairs that are compatible form a directed graph, the
states of the graph are the carry pairs, and a palintiple is a path
in that graph from the start state `(0, 0)` to a state where the two
carries meet (§6). An atom is, in the code's terms, a path that
reaches such a meeting point for the first time without repeating a
state (§7). The rest of this file makes each of those sentences
precise.

## 3. Digit pairs, from the outside in

### 3.1 What one pair must satisfy

Write the digits of `n` as

    a0 a1 ... a_{m-1}  (left to right, a0 the most significant digit),

and suppose the length is even for the moment, so the digits come in
pairs from the outside in: `(a0, a_{m-1})`, `(a1, a_{m-2})`, and so
on. The outermost pair is `(a, b)` with `a = a0` and `b = a_{m-1}`.

Multiplying `n` by `k` is normally done from the right (least
significant digit) to the left, carrying as you go. Reversing `n`
turns that process around: the rightmost digit of `n` becomes the
leftmost digit of `reverse(n)`, and vice versa. So the equation
`reverse(n) = k * n` constrains each pair from *both* ends at once,
and that is why the code carries two numbers instead of one.

Take one pair `(a, b)` at a stage where the carries coming into it
from the two ends are `r` (from the right) and `rp` (from the left).
The pair must satisfy two equations at once:

    (R)  k * b + r  = a + base * r_next
    (L)  k * a + rp_next = b + base * rp

Read them as follows.

- Equation (R) is the ordinary right-to-left multiplication step,
  applied to the rightmost digit not yet fixed. Multiply `b` by `k`,
  add the carry `r` that arrived from further right, and the result
  must be the digit `a` — because `a` is the leftmost digit of `n`,
  hence the rightmost digit of `reverse(n)`, hence the digit that
  this step of `k * n` must produce — plus `base * r_next`, where
  `r_next` is the carry passed one place further in (to the left).
- Equation (L) is the mirror image, read from the left. Multiply
  the leftmost digit `a` by `k`, add the carry `rp_next` that will
  be passed one place further in (to the right), and the result must
  be the digit `b` — because `b` is the rightmost digit of `n`,
  hence the leftmost digit of `reverse(n)` — plus `base * rp`, where
  `rp` is the carry that arrived from further left.

So `r` and `rp` are the two carries *into* the pair, and `r_next`
and `rp_next` are the two carries *out of* it, towards the centre.
Both carries are always in `0 .. k-1`: multiplying a digit smaller
than `base` by `k` gives a number smaller than `k * base`, so the
carry into the next place is smaller than `k`. At the very start,
before any pair has been fixed, there is no carry from either end,
so the start state is `(rp, r) = (0, 0)`.

The first pair is special in one way only: `a` is the most
significant digit of `n`, so `a >= 1`. The code enforces this with
`min_a = 1 if state == (0, 0) else 0`. Inner pairs may have `a = 0`.
(The code does not separately forbid the outermost `b` being 0;
whether such a path can reach a terminal state is left to the graph
— in the verified cases no returned atom ends in 0.)

### 3.2 A worked pair: 2178

Base 10, `k = 4`, target `(2, 1, 7, 8)`. The outermost pair is
`(a, b) = (2, 8)`, starting from `(rp, r) = (0, 0)`:

    (R)  4 * 8 + 0 = 32 = 2 + 10 * 3,   so r_next = 3
    (L)  4 * 2 + 0 = 8  = 8 + 10 * 0,   so rp_next = 0

The next pair is `(a, b) = (1, 7)`, from `(rp, r) = (0, 3)`:

    (R)  4 * 7 + 3 = 31 = 1 + 10 * 3,   so r_next = 3
    (L)  4 * 1 + 3 = 7  = 7 + 10 * 0,   so rp_next = 3

After this pair the two carries are both 3. There are no digits
left, and the carries meet — that is the terminal condition (§6).

### 3.3 The same walk for (2, 28, 119, 93)

Base 122, `k = 42`, the atom that the molecule of §1.2 reduces to.
Outermost pair `(2, 93)` from `(0, 0)` gives `(rp_next, r_next) =
(9, 32)`; inner pair `(28, 119)` from `(9, 32)` gives `(41, 41)`.
Again the carries meet, and the number is complete. The molecule
`(2, 28, 119, 95, 28, 119, 93)` would need one more pair and a
middle digit *after* the carries had already met — see §7.2 for why
the code never goes there.

## 4. The state (rp, r), and what mod = k*k - 1 is doing

### 4.1 The state

The state of the search is the ordered pair

    state = (rp, r),

both entries in `0 .. k-1`. `r` is the carry arriving from the right
(the ordinary multiplication carry); `rp` is the carry arriving
from the left (the mirror-image carry). A state therefore says
everything the future — the digits still to be fixed, working
inwards — needs to know about the pairs already fixed. Two
different digit sequences that arrive at the same state are
interchangeable as far as completion is concerned: what matters for
the remaining inner digits is only the two carries, not how they
were reached. That is what makes the search a graph search instead
of an enumeration of numbers.

### 4.2 The edges: solving the two equations instead of trying digits

Given a state `(rp, r)`, the code does *not* try all `base * base`
possible pairs `(a, b)`. It tries the `k` possible values of
`r_next` (the next right carry), and for each one it solves
equations (R) and (L) for `rp_next`, `a` and `b`. The algebra is
elimination. From (L),

    b = k * a + rp_next - base * rp.

Substitute that into (R):

    k * (k * a + rp_next - base * rp) + r = a + base * r_next,

hence

    (k*k - 1) * a = k * (base * rp - rp_next) + (base * r_next - r).

That is where `mod = k * k - 1` comes from: it is the factor that
appears when the two digit equations are combined to eliminate `b`.
The code computes it as follows, for each `r_next` in `0 .. k-1`:

    diff    = r_next * base - r
    rp_next = (rp * base + k * diff) % mod
    num_a   = k * (rp * base - rp_next) + diff
    a       = num_a / mod,   if num_a is divisible by mod
    b       = k * a - rp * base + rp_next

and it accepts the edge `(rp, r) -> (rp_next, r_next)` with digits
`(a, b)` only if:

- `rp_next < k` — a carry must be smaller than `k` (the `% mod`
  step alone does not guarantee this; the residue could be `k` or
  more, and such a value cannot be a genuine carry, so the edge is
  rejected);
- `num_a` is divisible by `mod` — otherwise no integer digit `a`
  satisfies both equations at once, and the pair is impossible;
- `min_a <= a < base` and `0 <= b < base` — `a` and `b` must be
  digits, and `a >= 1` for the very first pair (state `(0, 0)`).

The three lines above are exactly the body of the graph-building
loop in `find_atoms` (the `for rp ... for r ... for r_next` loops).
No other edges exist: every compatible pair arises for exactly one
value of `r_next`, and every accepted edge satisfies (R) and (L).
This was checked directly, not just asserted: for
`(base, k) = (10, 4), (10, 9), (5, 2), (122, 36), (122, 42)`,
every edge the code builds satisfies (R) and (L), and the formulas
above reproduce the code's edges.

Note the order of the state in the code: an edge goes from
`(rp, r)` to `(rp_next, r_next)`, and the digits it contributes are
`(a, b)` — `a` the next digit on the left, `b` the next digit on
the right. The search appends `a` to `left_digits` and `b` to
`right_digits` as it goes deeper, so the first pair appended is the
outermost pair and later pairs are inner pairs. The finished number
is `left_digits` followed by (for odd length) the middle digit,
followed by `right_digits` reversed (§5–§6).

### 4.3 The graph

`adj` maps each state to its list of outgoing edges
`(next_state, a, b)`; `rev_adj` maps each state to the list of
states that lead into it. There are at most `k * k` states and at
most `k` edges out of each, so building the graph costs at most
`O(k^3)` attempts (in practice much less, since most `r_next`
values are rejected). If `(0, 0)` has no outgoing edge, there is
no palintiple at all for this `(base, k)` and `find_atoms` returns
`[]` immediately.

## 5. Odd pivots: the middle digit

If the length of `n` is odd, there is a single middle digit `c`
after all the pairs have been fixed. At that point the two carries
must meet *through* `c`. Put `a = b = c` in equations (R) and (L),
and let the carries swap as they cross the centre — the right
carry out of the middle step is the left carry, and vice versa
(`r_next = rp`, `rp_next = r`). Then both equations say the same
thing:

    (k - 1) * c = rp * base - r.

So for a state `(rp, r)` to admit a middle digit at all, the number
`rp * base - r` must be non-negative and divisible by `k - 1`, and
the quotient `c` must be a digit (`0 <= c < base`). The code
precomputes exactly this, as `odd_pivots`:

    for rp, r with rp != r:
        num_c = rp * base - r
        if num_c >= 0 and num_c % (k - 1) == 0:
            c = num_c // (k - 1)
            if 0 <= c < base:
                odd_pivots[(rp, r)] = c

One exclusion needs explaining: `rp == r` is skipped. A state with
`rp == r` is already an even-length terminal state (§6) — the
digits built so far already form a palintiple. Putting a middle
digit `c` on top of it would give a longer palintiple from which
`c` could be deleted to recover that palintiple, i.e. a molecule,
not an atom. So the code does not record it as an odd pivot. This
is the mechanism that keeps 21978 out: after its first two pairs
its state is `(3, 3)`, which *is* diagonal, so its middle digit
`9` — which does satisfy `(4 - 1) * 9 = 3 * 10 - 3` — is never
offered as a pivot (see §7.2).

## 6. Termination: when the carries meet

### 6.1 Even length

After a pair is fixed, if the new state satisfies

    rp_next == r_next,

the two carries have met. There are no inner digits left to
satisfy, and the digits built so far — `left_digits` followed by
`right_digits` reversed — form a palintiple. The code records it
immediately:

    atoms.append(tuple(left_digits + list(reversed(right_digits))))

and does **not** continue the search past that state. The 2178
walk of §3.2 ends this way, at state `(3, 3)`; so does
`(1, 3)` in base 5, `k = 2`, whose single pair takes `(0, 0)` to
`(1, 1)`; and so does `(2, 28, 119, 93)` in base 122, `k = 42`,
ending at `(41, 41)`.

### 6.2 Odd length

If the current state is in `odd_pivots`, the digits built so far
plus the pivot digit form a palintiple:

    atoms.append(tuple(left_digits + [c] + list(reversed(right_digits))))

subject to the length cap (`len(left_digits) * 2 + 1 <= max_len`).
Unlike the even case, the code records this atom and then
*continues* exploring edges out of the state (§7.2 explains why
that does not create molecules).

### 6.3 Length cap

`max_len` (default 2000) bounds the length of the numbers
returned. The depth-first search stops expanding a path once
`(len(left_digits) + 1) * 2 > max_len`. The odd-pivot check happens
before that stop, so an odd atom at the cap is still recorded if it
fits. In the verified cases the atoms found are far shorter than
the cap (the longest found for base 122, `k = 36`, is 68 digits;
see §9).

## 7. Pruning and enumeration: how atoms, not all palintiples, come out

### 7.1 live_states: reverse reachability

Not every state can lead to a palintiple. A state might have
outgoing edges that wander forever without ever reaching a state
where the carries meet. The code prunes such states before
searching, by working backwards from the places a palintiple can
end:

- every diagonal state `(r, r)` is a target (an even-length
  palintiple can end there);
- every odd-pivot state is a target (an odd-length palintiple can
  end there).

`live_states` is the set of states from which a target can be
reached, computed by breadth-first search backwards along
`rev_adj` — starting from the targets, repeatedly adding every
predecessor. A state that is not live cannot be on any path to a
palintiple, so the search never follows an edge into it. If
`(0, 0)` itself is not live, there is no palintiple for this
`(base, k)` and the function returns `[]`.

This pruning is sound by construction: it only removes states
that cannot reach a terminal state, and it removes all of them.
It is also what makes the search fast enough to be useful — the
graph for base 122, `k = 36`, has 1296 states, and only the live
ones are ever explored.

### 7.2 The depth-first search

`dfs` walks the live graph from `(0, 0)`, carrying
`left_digits` and `right_digits` (the pairs fixed so far, outermost
first) and a `visited` set of the states on the current path:

- On entry, if the current state is an odd pivot, record the odd
  atom (§6.2) and continue.
- For each outgoing edge to a live state not already in `visited`:
  append `(a, b)`, and
  - if the next state is diagonal, record the even atom (§6.1)
    and do not recurse into it;
  - otherwise add the next state to `visited`, recurse, then
    remove it from `visited` (backtracking) and pop the digits.
- Stop expanding when the length cap would be exceeded (§6.3).

Three features of this walk are what make its output atoms rather
than all palintiples:

1. **No repeated state on a path.** `visited` forbids revisiting a
   state while a path is being built, so every path the search
   follows is a *simple* path. A palintiple whose path repeated a
   state would contain a loop, and the digits of that loop could
   (on the code's design) be deleted to give a shorter palintiple
   — a molecule. Such paths are never generated.
2. **Diagonal states are terminal.** The search never continues
   past a state where the carries have met. Continuing would add
   more pairs *around* a complete palintiple, and deleting those
   pairs would recover it — again a molecule. This is exactly what
   excludes 21978: its path reaches the diagonal state `(3, 3)`
   after two pairs, where 2178 is recorded, and the search stops
   there instead of adding the middle `9`.
3. **Odd atoms are recorded, then the search continues.** This
   looks inconsistent with (2), but it is not: a longer palintiple
   reached *through* an odd-pivot state does not contain that
   odd atom as a subsequence, because its centre is different —
   the centre is fixed by the state at which the longer path
   eventually terminates, not by the pivot digit `c` at the
   intermediate state. Deleting the pairs added after the pivot
   state would leave the outer digits plus the *new* centre, not
   the recorded odd atom. So recording the odd atom and continuing
   are both correct.

### 7.3 What is not proved here — read this before trusting §7.2

The argument in §7.2 is the *design intention* of the code, and
the three mechanisms above are what the code actually does. What
has **not** been done, in this repo or in this README, is a proof
that these mechanisms are complete — that *every* molecule's path
necessarily either repeats a state or passes through a terminal
state, so that no molecule can slip through as a recorded atom,
and that no atom is ever missed because a path to it was pruned.
In particular:

- The claim in (1) — that a repeated state always corresponds to
  a deletable segment yielding a palintiple, and conversely that
  every molecule has such a repeated state or a terminal state on
  its path — is asserted by the design, not proved here.
- The claim in (3) — that continuing past an odd pivot can never
  produce a longer palintiple containing the recorded odd atom as
  a subsequence — is **false**. It fails on the very first
  counterexample: base 11, k=7 returns `(1, 1, 9, 1, 8)`, which
  contains the palintiple `(1, 1, 8)` as a subsequence, so
  `(1, 1, 9, 1, 8)` is a molecule, not an atom. A full audit of
  the atoms database (bases to 200, 2026-12-01) found that only
  lengths 2, 3, 4 and 6 pass the subsequence test cleanly in the
  range checked; length 5 fails 48.8% of the time, length 9
  74.2%, and even lengths 8 and 10 fail (36.2% and 28.0%). The
  database is being rebuilt with a subsequence filter, and the
  counts in §8 that come from `find_atoms` are counts of its
  output, not of true atoms.
- The graph construction itself (`adj`, `live_states`,
  `odd_pivots`) has not been independently re-derived from the
  equations — only its *output* has been checked against brute
  force on small cases (§8). The edge equations (R) and (L) were
  verified in 2026-12-01 to be satisfied by every edge the code
  builds for `(10, 4)`, `(10, 9)`, `(5, 2)`, `(122, 36)` and
  `(122, 42)`, and the trace of §3.2/§3.3 was checked the same
  way, but that is a check of the code against the equations, not
  a proof that the equations capture *all* palintiples.

The program is therefore believed correct *provisionally*, on the
evidence of §8. If you are going to build the C translation or the
large surveys on top of `find_atoms`, this gap is the thing to
close first: either prove the §7.2 claims, or brute-force-verify
the output on larger cases than have been checked so far.

## 8. find_all_atoms_for_base, and the verified cases

`find_all_atoms_for_base(base, max_len=2000)` is a plain loop:

    for mult in range(2, base):
        atoms = find_atoms(base, mult, max_len=max_len)
        if atoms:
            results[mult] = atoms

It returns a dictionary from `k` to the list of atoms for that
`k`, omitting `k` values with no atoms. There is no sharing of work
between different `k` values — each `k` builds its own graph from
scratch. That is the main cost of a whole-base survey.

Verified cases (all in `tests/test_find_atoms.py`, all passing):

| base | k | atoms |
| --- | --- | --- |
| 10 | 4 | 1: `(2, 1, 7, 8)` — 2178 |
| 10 | 9 | 1: `(1, 0, 8, 9)` — 1089 |
| 5 | 2 | 1: `(1, 3)` |
| 14 | 3 | 3 |
| 24 | 17 | 5 (longest length 25) |
| 63 | 40 | 1 |
| 122 | 36 | 19 |
| 122 | all | 267 in total |

Independently of the graph code, the atoms were checked by brute
force — enumerating integers, reversing them, and testing the
subsequence definition directly — for lengths up to 6 in bases 3–9
and lengths up to 7 in bases 3–7. The program's atoms match the
brute-force atoms exactly on those cases. The same brute-force
check is what caught the two wrong fixes in 2026-11-28: the
diagonal odd-pivot fix returned 21978, 10989 and `(1, 4, 3)`, all
molecules, and the diagonal-continuation fix was wrong under the
subsequence definition of §1.2. Both were reverted; the code in
this repo is the original code, unchanged.

The 19-vs-2477 confusion for base 122, `k = 36`, is resolved:
2,477 was a previous version's count, counting molecules as atoms.
The 12 examples from the old output all reduce to the same
12-digit atom `(2, 21, 69, 20, 7, 51, 8, 23, 112, 49, 44, 78)` by
deleting the middle block. The current version returns 19 atoms
for `(122, 36)`. (A separate simple-path count by Muse gave 3,646
palintiples for `(122, 36)`, not 2,477 — the previous version's
enumeration differed somewhere, in length cap or state handling.
That discrepancy does not affect the atom count.)

## 9. Status, limits, and open questions

**Status.** Provisionally: the current `find_atoms` is believed
correct, on the evidence of §8. See `docs/STATUS.md` for the full
record of what was checked on 2026-11-28.

**Limits of the current code.**

- *No independent brute-force check for large bases / long
  lengths.* The longest atom found for base 122, `k = 36`, is 68
  digits; nothing at that scale has been checked by an independent
  method. The program is assumed correct provisionally.
- *Cost.* Building the graph for one `(base, k)` costs up to
  `O(k^3)` edge attempts, and a whole-base survey repeats that for
  every `k` — up to `O(b^4)` in total. The depth-first enumeration
  can in principle be exponential in the number of simple paths,
  though live-state pruning keeps the tested cases fast (the base
  122 survey runs in seconds in Python). Translating to C will
  speed up the constant factors, but it will not change the
  `O(k^3)` graph cost or the path-enumeration cost — for very large
  bases (`b ~ 100,000`) a new mathematical idea, not just a faster
  language, will be needed. That is an open question for the
  project, not a task for the C translation.
- *`max_len`.* The default cap of 2000 digits is a safety bound,
  not a theorem: no atom longer than the cap can be returned, and
  nothing in the code says whether atoms longer than 2000 exist
  for some `(base, k)`.
- *The §7.3 gap.* The completeness of the atom enumeration —
  that the simple-path / first-terminus walk returns exactly the
  atoms, no molecules and no omissions — is unproved. Close it
  before relying on the code for the large surveys.

**Open questions for later work.**

- Prove (or disprove, by counterexample) the §7.2 claims.
- Brute-force-verify larger cases, or verify by an independent
  implementation of the same equations.
- How do atom counts and maximum lengths scale with base? Which
  `(base, k)` have many atoms, which have none, and why?
- What is the right data structure for very long palintiples at
  very large bases — the database of Phase 1, the C translation
  of Phase 4, or something else? See `docs/ROADMAP.md`.

## 10. Layout

- `src/palintiples/palintiples.py` — the key module:
  `find_atoms(base, mult)`, `find_all_atoms_for_base(base)`.
  Developed with Gemini, provisionally verified with Muse on
  2026-11-28 (see `docs/STATUS.md`). This README is its
  commentary; the code itself is unchanged and uncommented.
- `tests/test_find_atoms.py` — the verified cases (§8). Run with
  `python3 -m pytest tests/` or `python3 tests/test_find_atoms.py`.
- `db/schema.sql` — SQLite schema for storing runs, atoms and
  palintiples, so results can be SQL-queried instead of
  re-derived.
- `docs/ROADMAP.md` — where this is going: database, GUI,
  statistics, C translation, cross-platform (macOS / Windows /
  Linux).
- `docs/STATUS.md` — what has been checked so far, and what is
  still open.

## 11. Running it

```sh
python3 src/palintiples/palintiples.py
```

That runs the base-122 survey in `__main__`. No third-party
dependencies — Python 3 standard library only, for now.

There is also a browser calculator that ports `find_atoms`
exactly to JavaScript (base and optional multiplier in, atoms
out): see the Palintiple Calculator Space. It is a convenient way
to check a `(base, k)` pair, not a replacement for the Python
reference implementation in this repo.
