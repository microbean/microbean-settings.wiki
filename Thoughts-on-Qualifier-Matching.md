In no particular order:
* Any empty set of qualifiers contains any other empty set of qualifiers, so matches it.
* A single qualifier, `a=b`, contains an empty set of qualifiers, so matches it.
* An empty set of qualifiers does not contain a single qualifier, `a=b`, so does not match it.
* A single qualifier, `a=b`, contains another single qualifier, `a=b`, so matches it.
* A qualifier, `a=b`, does not contain another qualifier, `c=d`, so does not match it.

Generalized:

For any two sets of qualifiers, `Q1` and `Q2`, either of which may be empty:

* If `Q1` contains `Q2` a match occurs.  Let's say the score is `Q1.size()` - `Q2.size()` and `0` is the most specific match possible (so "degrees away from equality", maybe?).

(Still in progress; this doesn't work like most DI situations, I don't think, which are subset-in-the-other-direction-based.  Maybe what we're really looking at where settings and configuration is concerned is _set intersections_.  For example, if a context path's qualifiers somewhere are `{a=b}`, and a value path's are `{a=b,c=d}`, at some hazy intuitive level `{a=b}` matches `{a=b,c=d}` (that's the ordinary DI principle: if you `@Inject @Red Car`, you could get a `@Red @Racing Car`).  And at another hazy intuitive level a context path of `{a=b,c=d}` matches a value path of `{a=b}`, just not very specifically.)