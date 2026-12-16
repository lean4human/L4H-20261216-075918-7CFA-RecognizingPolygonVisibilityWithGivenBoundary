# Recognizing polygon visibility graphs with a prescribed boundary cycle

## Original statement

Is there a deterministic polynomial time algorithm deciding whether a given simple graph $G$ with specified Hamiltonian cycle $C$ is the vertex visibility graph of a simple polygon with boundary order $C$? Two vertices must be adjacent in $G$ exactly when their entire closed segment lies in the closed polygon.

## Source or original work

Joseph S. B. Mitchell and Joseph O’Rourke give this wording in Problem 17 of Computational Geometry Column 42. They collected previously published problems. TOPP tentatively attributes the question to ElGindy. Its original proposer and proposal year remain unverified.

## Definitions and assumptions

Take at least three vertices in their cyclic order. The input adjacency matrix is symmetric with zero diagonal and includes the cycle edges. The polygon has distinct vertices, no holes and no boundary intersections except consecutive edges meeting at their shared endpoint. Boundary contact counts as visible.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Visibility Graph Recognition

https://raw.githubusercontent.com/edemaine/topp/f351b28cdf824f3863ab526ae230303789cee27f/Problems/P.000017

File SHA-256: 33f1970836d4de5fea765dd48936eccc2ef877e592a5561be38e93a78de7f9f0

Problem 17, Statement, simple polygons

Given a visibility graph $G$ and a Hamiltonian circuit $C$,
determine in polynomial time whether there is a simple polygon whose
vertex visibility graph is $G$, and whose boundary corresponds to $C$.
