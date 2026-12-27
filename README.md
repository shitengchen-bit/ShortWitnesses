# Short Witnesses for Hamiltonian Paths

**First draft.** [Read the paper (PDF)](ShortWitnessesRevised.pdf) · [LaTeX source](ShortWitnessesRevised.tex)

How many bits does it take to describe a Hamiltonian path to a polynomial-time decoder that already knows the graph?

## Main result

We show that $O(n\log\log n)$ bits suffice with public randomness, refuting [Aggarwal's Quasilinear Witness Hypothesis](https://arxiv.org/abs/2612.19657) (Hypothesis 2.4). This bound does not settle the Linear Witness Hypothesis.

The proof gives a randomized polynomial-time algorithm that finds a Hamiltonian path with probability at least $2^{-O(n\log\log n)}$ on every sufficiently large directed or undirected $n$-vertex graph containing one.

## Proof idea

1. **Isolate a tour.** Add a universal vertex to turn paths into cycles. Randomly thin the outgoing arcs at each vertex so that, with sufficient probability, exactly one Hamiltonian cycle survives.
2. **Explain why few colors suffice.** The exchange digraph records which vertices can take over one another's successors. Robust expansion would allow a second tour. We use the resulting failures of expansion to partition the exchange digraph into $O(\log^{16} n)$ acyclic color classes.
3. **Recover the tour.** Guess colors on both sides of a bipartite graph and keep only edges joining equal colors. With the right guesses, any competing perfect matching would create a monochromatic directed cycle. The surviving tour is therefore the unique perfect matching.

Finally, public randomness generates pairwise independent random tapes indexed by short strings. A witness selects a tape on which the algorithm succeeds.

## Feedback

Proof checks, corrections, and suggestions are welcome. Please [open an issue](https://github.com/shitengchen-bit/ShortWitnesses/issues) and mention the relevant section or proof step.
