# HLTH-20022, Conjecture 3.6: counterexample search (none found)

Statement: x_{n+1} = x_n f(x_{n-1}) + h_n, with h_n >= 0 p-periodic and f satisfying A1-A3. The p-periodic solution is globally attracting for every p > 2.

Searched, with no second attractor found:
- f = Pielou b/(1+t), b/(1+t)^0.5, Skellam b(1-e^-t)/t;
- b from 1.2 to 2000, p from 3 to 12, quotas from 1e-4 to 5 (log scale, 30% zeros);
- 64 initial conditions per trial, runs up to 4e4 + 400b steps;
- Newton on the k-fold p-step map (k = 1, 2, 3, 6) with 2x2 multipliers, 1000 trials;
- a drift scan on 75 single- or double-quota Skellam configurations.

Results:
- Pielou and b/(1+t)^0.5: every trial converged.
- Skellam with large b and one nonzero quota: x f(x) ~ b, so the unforced linearisation is a rotation of order 6 with
  |lambda|^2 = 1 - b e^-x*. The orbits sit on a one-parameter family of nearly neutral cycles.
  - The measured drift points to the p-cycle from both sides, about -1e-4 from above and +1e-5 to +4e-8 from below.
  - The cycle determinant is 1/prod(1 + h_n x_{n-1}/(b x_n)) < 1.
  - So this is slow convergence, not a second attractor.

**Trap (why float scans fail here).** In double precision, 1 - e^-x rounds to exactly 1 for x > ~36.7. Skellam's f then
becomes b/t, the neutral family has exactly zero drift, and orbits freeze, for instance at (64.62, 60.0). That produces
false counterexamples.

Not covered: Skellam with b > ~40 and small, unequal quotas, where the drift is below float resolution. Deciding it
needs 60-digit arithmetic along the family.
