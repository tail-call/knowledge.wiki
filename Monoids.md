# Monoids
> A coherence theorem asserts: "Every diagram commutes" [1]

In category theory, ***monoids***, or monoidal categories,  are "categories with multiplication", as originally named by their creator, [Jean Bénabou](https://en.wikipedia.org/wiki/Jean_B%C3%A9nabou), in 1963

A category theory is basically a language of diagrams [[source](https://math.ucr.edu/home/baez/)], so monoids are actually diagrams disguised as equation-like things. Even better, equation-like things and diagrams are _isomorphic_, so any diagrammatic reasoning you have to do may be augmented by categorical reasoning.

Category theory was introduced in [3], the paper titled _General Theory of Natural Equivalences_. So another way of thinking about it is: categories are _natural equivalences_, and category theory is a theory of them.

As [Bob Coecke](https://en.wikipedia.org/wiki/Bob_Coecke) put it:

> ...monoidal categories constitute the actual algebra of practicing physics. [2]

One can also say that monoidal categories constitute the algebra of practicing informatics.

## Examples

Taken from [1], p.171:

|Monoidal category|Monoids therein|
|-----------------|---------------|
|$<\textbf{Set}, \times, 1>$| (ordinary) Monoids|
|$<\textbf{Top}, \times, {}_{*} >$| Topological monoids|
|$<C^C, \circ, \mathrm{Id}>$| Monads|
|$<\textbf{Ab}, \otimes, \textbf{Z}>$| Rings|
|$<K\textendash\textbf{Mod}, \otimes_{K}, K>$| $K$-algebras|
|$<\mathrm{Graded} \mathrm{modules}, \ldots>$| Graded algebras|
|$<DG\textendash{K}\textendash\mathbf{Mod}, \otimes_K, K>$| Differential graded $K$-algebras|
|$<B^\mathrm{op}, \otimes^{\mathrm{op}}, e>$| Comonoids in $B$|
|$<K\textendash\mathbf{Mod}^\mathrm{op}, \otimes^{\mathrm{op}}, K>$| $K$-coalgebras|
|$<\textbf{Cat}, \times, \mathbf{1}>$| Strict monoidal categories|
|$<O\textendash\mathbf{Grph}, \times_{O}, O \rightarrow O>$| Categories|

Inside each pair of <> is listed:
- A category's symbol (like $\textbf{Set}$ or $\textbf{Top}$)
- A symbol for a product-like operation in the monoid
- A symbol for a one-like object in a product-like operation in the monoid

How you can apply a monoid structure to your models?
- 

# References

1. "Categories for working mathematician", a book
2. "Introducing categories to the practicing physicist", Bob Coecke, 2008. URL: https://arxiv.org/abs/0808.1032v1
3. Eilenberg, S. and Mac Lane, S. (1945) General theory of natural equivalences. Transactions of the American Mathematical Society, 58, 231–294.