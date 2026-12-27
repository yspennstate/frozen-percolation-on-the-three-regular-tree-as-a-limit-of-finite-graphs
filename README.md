# Frozen percolation on the three-regular tree as a limit of finite graphs

[Paper (PDF)](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.25566140](https://doi.org/10.5281/zenodo.25566140) (all versions).

Yitzchak Shmalo

In frozen percolation on the three-regular tree, constructed by D. Aldous, edges open at random times and a cluster stops growing when it becomes infinite. B. Ráth, J. Swart and T. Terpai ([Frozen percolation on the binary tree is nonendogenous](https://arxiv.org/abs/1910.09213), Problem 2) asked for finite graphs on which the model with clusters frozen by rare lightning converges locally to this process.

- Every sequence of finite graphs that converges locally to the three-regular tree has this property, if the lightning rate tends to 0 slowly enough. How slowly depends on the graphs. On random three-regular graphs with n vertices a rate of at least C/log n is enough, with an absolute constant C.
- Two processes on the same graph can have the same opening times and lightning that differs only in a proportion δ. If δ is fixed, the limit is the pair of processes that Ráth, Swart and Terpai used to show that the process on the tree is not determined by the opening times. If δ is about exp(-Λ/λ), where λ is the lightning rate, the two limit processes agree up to a time that is computed explicitly from Λ, and separate after it.
- If the lightning of the two processes is independent up to a fixed time and the same afterwards, the limit is the pair that separates at time 1/2, the earliest possible time.

For random three-regular graphs the full range of lightning rates between 1/n and 1/log n is open; see Section 8.

The paper is `paper/main.pdf`, with source `paper/main.tex`.
