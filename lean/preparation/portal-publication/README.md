# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Recognizing polygon visibility graphs with a prescribed boundary cycle

## Original statement

    Is there a deterministic polynomial time algorithm deciding whether a given simple graph $G$ with specified Hamiltonian cycle $C$ is the vertex visibility graph of a simple polygon with boundary order $C$? Two vertices must be adjacent in $G$ exactly when their entire closed segment lies in the closed polygon.

## Source or original work

    Joseph S. B. Mitchell and Joseph O’Rourke give this wording in Problem 17 of Computational Geometry Column 42. They collected previously published problems. TOPP tentatively attributes the question to ElGindy. Its original proposer and proposal year remain unverified.

## Definitions and assumptions

    Take at least three vertices in their cyclic order. The input adjacency matrix is symmetric with zero diagonal and includes the cycle edges. The polygon has distinct vertices, no holes and no boundary intersections except consecutive edges meeting at their shared endpoint. Boundary contact counts as visible.
