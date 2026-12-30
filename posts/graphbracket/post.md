---
title: "Bracket Abstraction over Combinator Graphs"
description: "Explore bracket abstraction, SKI combinators and graph reduction, and implement combinator graph transformations in Haskell for MicroHs partial evaluation."
keywords: "haskell, bracket abstraction, combinator graphs, combinatory logic, ski combinators, graph reduction, lambda calculus, functional language compilation, microhs, microhaskell, partial evaluation, lazy evaluation, pattern matching, haskell views"
url: "https://www.krook.dev/posts/graphbracket/post.html"
image: "https://www.krook.dev/resources/me.jpg"
date-iso: "2026-12-29"
bibliography: references.bib
csl: ../distributed-haskell/ieee.csl
link-citations: true
header-includes:
  - |
    <style>
      .post img.graph-diagram { width: auto !important; }
    </style>
---

## Introduction

Having spent the past six months preparing for and defending my PhD thesis, I finally have some time for hacking.
My current research involves combinator graph reduction and all the interesting mechanisms that entails.
Recently, I needed to implement bracket abstraction, a well-known algorithm for compiling lambda terms to combinators, over a graph.
Implementing the algorithm was no problem, but the heap operations obscured the concise rules of the classical version.

In this post, I introduce bracket abstraction and graph reduction, then show how I separate the abstraction rules from the operations that inspect and build the graph.
The result is a function that feels “beautifully functional”, and something I would be happy to show my advisors!

## Combinators

Combinatory logic is more than a hundred years old. In 1920, Moses Schönfinkel gave a lecture on the subject to the Göttingen Mathematical Society. Heinrich Behmann prepared it for publication in 1924[@schonfinkel1924bausteine]. A central topic of combinatory logic is the treatment and elimination of quantified variables. Haskell Curry[@curry1930grundlagen] encountered Schönfinkel’s paper while working on similar problems and went on to spend much of his career developing the theory.

There are many combinators, with many uses. For now, I will introduce three: S, K, and I. Together, they are known as the SKI combinators. Their defining equations are:

```
I x     = x
K x y   = x
S f g x = f x (g x)
```

Fast forward to 1979. David Turner described how to compile applicative languages to combinators and evaluate the resulting programs with a graph-based runtime, using sharing to support lazy evaluation. His paper [@DBLP:journals/spe/Turner79] is a gem, and I encourage anyone interested in the subject to read it. It has been hugely influential in how we execute functional programs today.

In my work on partial evaluation, I need to apply bracket abstraction to combinator graphs at runtime.
Let us first look at the algorithm as it is commonly presented in the literature, operating on tree-shaped expressions.

## Bracket Abstraction

Suppose a compiler for a lazy functional language such as Haskell has lowered a program to a simple lambda calculus with primitives:

```haskell
data Exp
    = Var String
    | Lam String Exp
    | App Exp Exp
    | Lit Int
    | Add
```

Bracket abstraction, developed in combinatory logic by Schönfinkel and Curry, turns an expression with bound variables into an equivalent combinator expression. Turner described an optimized version of the algorithm for compiling applicative languages. We extend `Exp` with constructors for the combinators:

```haskell
data Exp
    = Var String
    | Lam String Exp
    | App Exp Exp
    | Lit Int
    | Add
    | S
    | K
    | I

bracket :: String -> Exp -> Exp
bracket x (Var y) | x == y = I
bracket x (Lam y e)        = bracket x (bracket y e)
bracket x (App e1 e2)      = App (App S (bracket x e1)) (bracket x e2)
bracket _ e                = App K e
```

Notice that the right-hand sides of bracket contain no `Lam`. The output contains no bound variables, so an evaluator no longer has to worry about variable capture, renaming, or other such nonsense.

There is a cost, however. The reduction rule for `S` uses `x` twice. With a tree-shaped representation, the two copies cannot share their work, so `x` may be reduced twice.

The size of the generated expressions is another problem. Each application produces two new applications and an `S`, in addition to the results of the recursive calls. Consider this simple example:

```haskell
λx. λy. a y x
```

Bracket abstraction produces:

```haskell
S (S (K S) (S (S (K S) (S (K K) (K a))) (K I))) (S (K K) I)
```

Bracket abstraction can produce exponential growth in the nesting depth of lambdas. To combat this, Turner used simplification rules to produce shorter expressions during abstraction. For example, `S (K e1) (K e2)` simplifies to `K (e1 e2)`, reducing four applications and five nodes to two applications and three nodes. Some simplifications use additional combinators. Two of them, B and C, have these definitions:

```
B f g x = f (g x)
C f y x = f x y
```

For example, `S (K f) g` can be shortened to `B f g`, and `S f (K y)` to `C f y`. MicroHs uses further combinators to keep expressions compact. Here are its simplification equations; you do not need to understand every rule to follow the implementation below:

```haskell
S K e              = I
S (K e1) (K e2)    = K (e1 e2)
S (K e1) I         = e1
S (K e1) e2        = B e1 e2
S e1 (K e2)        = C e1 e2
S (B e1 e2) e3     = S' e1 e2 e3

C (B e1 e2) e3     = C' e1 e2 e3
C op e             = flip-op e
C (C I e2) e3      = P e2 e3

B (B K) P          = O
B Y (B K e)        = e
B C (C I)          = P
B I e              = e

K I                = A
C I                = U
B B                = B'
Y (K e)            = e
K x y              = x
```

Applying these rules to the large expression above simplifies it to `B (S a) K`. Turner writes that his optimisations are “an integral part of the abstraction algorithm and the long-winded form of the code never comes into existence”. MicroHs follows the same idea and simplifies expressions during abstraction.

For our example, this produces `C a` rather than `B (S a) K`: by the time we abstract over `x`, the inner abstraction has already simplified to `C a x`.

The following is a simplified but functional version of this combined abstraction and simplification machinery. I have changed some types for readability and left out a final simplification pass:

```haskell
infixl 9 :@

data Exp
  = Var String
  | Lam String Exp
  | Exp :@ Exp
  | Lit Int
  | Prim String               -- ^ Primitive operations, such as @+@
  | S | K | I | B | C | Y
  | S' | B' | C' | C'B
  | A | U | Z | P | R | O
  | K2 | K3 | K4
  deriving (Eq, Show)

-- | Eliminate all lambdas.
compile :: Exp -> Exp
compile (f :@ a)  = compile f :@ compile a
compile (Lam x e) = bracket x e
compile e         = e

-- | @bracket x e@ is a lambda-free term equivalent to @\\x. e@.
bracket :: String -> Exp -> Exp
bracket x (Var y) | x == y = I
bracket x (f :@ a)         = s (bracket x f) (bracket x a)
bracket x (Lam y e)        = bracket x (bracket y e)
bracket _ e                = K :@ e

-- | Smart constructors: build an @S@, @B@, or @C@ application, simplified.
s :: Exp -> Exp -> Exp
s K             _         = I
s (K :@ e1)     (K :@ e2) = K :@ (e1 :@ e2)
s (K :@ e1)     I         = e1
s (K :@ e1)     e2        = b e1 e2
s e1            (K :@ e2) = c e1 e2
s (B :@ e1 :@ e2) e3      = S' :@ e1 :@ e2 :@ e3
s e1            e2        = S :@ e1 :@ e2

b :: Exp -> Exp -> Exp
b (B :@ K) P             = O
b Y        (B :@ K :@ e) = e
b C        (C :@ I)      = P
b I        e             = e
b e1       e2            = B :@ e1 :@ e2

c :: Exp -> Exp -> Exp
c (B :@ e1 :@ e2) e3 = C' :@ e1 :@ e2 :@ e3
c (C :@ I :@ e2)  e3 = P :@ e2 :@ e3
c e1              e2 = C :@ e1 :@ e2

```

There is no need to read every rule. What matters here is how directly the code expresses the equations.

MicroHs compiles each top-level definition separately. References between definitions remain as named references, so the resulting program retains that sharing rather than expanding every referenced definition into each use.

## Graph Reduction

Bracket abstraction operates on a tree, and the reduction rules can duplicate work. In his 1971 doctoral thesis[@wadsworth1971], Christopher Wadsworth described graph reduction for the lambda calculus, using sharing to avoid repeated reduction of expressions. Turner cites Wadsworth’s work and applies graph reduction to combinators.

The idea is to construct a graph representing the combinator expression and mutate it as we apply reduction rules. When we overwrite a subgraph with its evaluated form, later visits to that node can reuse the result. Recall the rule for `S`:

```haskell
S f g x = f x (g x)
```

The right-hand side mentions `x` twice. We start with a graph for `S f g x`:

![Graph of S f g x](graphics/Bracket%20Abstraction%20over%20Graphs/sfgx.png){.graph-diagram}

We then apply the rule by mutating the graph, making both occurrences point to the same `x`:

![Graph of f x (g x), with both occurrences of x shared](graphics/Bracket%20Abstraction%20over%20Graphs/fxgx.png){.graph-diagram}

When we reduce `x` to a value, we update its node in place, so subsequent visits can reuse the result. We have also overwritten the root of the original graph. Anyone holding a pointer to `S f g x` will now see `(f x) (g x)`.

Now consider `K`:

```haskell
K x y = x
```

Its graph looks like this:

![Graph of K x y](graphics/Bracket%20Abstraction%20over%20Graphs/kxy.png){.graph-diagram}

Applying the rule requires a little care. It discards the second argument and returns the first, but it does not modify `x`. To make a pointer to `K x y` lead to `x`, we overwrite the original root with an _indirection node_ that points to `x`:

![Graph of K x y reduced to an indirection to x](graphics/Bracket%20Abstraction%20over%20Graphs/x.png){.graph-diagram}

Following the original pointer to `x` now takes two reads. That may seem costly, but indirection nodes are _collapsed_ during garbage collection.

Finally, consider `Y`, the combinator that encodes recursion:

```haskell
n@(Y f) = f n
```

The rule names the application `Y f` as `n` and refers to that same application on the right-hand side. The diagrams show the effect:

![Graph of Y f](graphics/Bracket%20Abstraction%20over%20Graphs/yf.png){.graph-diagram}

![Cyclic graph of f n after reducing n = Y f](graphics/Bracket%20Abstraction%20over%20Graphs/fn.png){.graph-diagram}

The rewritten graph contains a cycle. This lets us encode recursive functions and reduce them at runtime.

Graph reduction is a lot of fun, and I could go on about it. But that is not what this post is about, so I will stop here and refer the curious reader to Turner’s paper.

## Bracket Abstraction on a Graph

I am currently doing some exciting research on partial evaluation of combinator graphs, and I frequently need to apply bracket abstraction and simplification to a _graph_ rather than a tree. The algorithm is not much more difficult, but the graph representation requires some care:

- Turner's bracket function takes an expression and returns another expression. In my implementation, the result is represented by new nodes on the heap.
- My graphs can contain cycles, so the traversal must detect them to avoid looping forever.

Evaluation and abstraction take place in an `Eval` monad, which models a heap of cells. It provides operations for reading, updating, and allocating cells. We can imagine an API like this:

```haskell
data Eval a -- a Monad

newtype Ptr = Int

data Node
    = App Ptr Ptr
    | Ind Ptr
    | Lit Lit -- Lit type omitted
    | Prim String

alloc     :: Node -> Eval Ptr
mkApp     :: Ptr -> Ptr -> Eval Ptr
update    :: Ptr -> Node -> Eval ()
nodeAt    :: Ptr -> Eval Node -- follows indirections, for simplicity
```

I often build graphs containing a dummy node and later abstract over the graph to remove it. To represent these nodes, I add a `Dummy String` constructor to `Node`. Dummies play the same role as variables in Turner's algorithm.

Showing the entire implementation with this API would take too much space, so let us focus on the last group of simplification rules:

```haskell
c :: Exp -> Exp -> Exp
c (B :@ e1 :@ e2) e3 = C' :@ e1 :@ e2 :@ e3
c (C :@ I :@ e2)  e3 = P :@ e2 :@ e3
c e1              e2 = C :@ e1 :@ e2
```

Using the heap API, we might implement these rules as follows:

```haskell
c :: Ptr -> Ptr -> Eval Ptr
c l r = do
  nl <- nodeAt l
  case nl of
    App f e2 -> do
      nf <- nodeAt f
      case nf of
        App g e1 -> do
          ng <- nodeAt g
          case ng of
            Prim "B" -> do            -- C (B e1 e2) r = C' e1 e2 r
              c' <- alloc (Prim "C'")
              x  <- mkApp c' e1
              y  <- mkApp x e2
              mkApp y r
            Prim "C" -> do
              ne1 <- nodeAt e1
              case ne1 of
                Prim "I" -> do        -- C (C I e2) r = P e2 r
                  p <- alloc (Prim "P")
                  x <- mkApp p e2
                  mkApp x r
                _ -> noRule
            _ -> noRule
        _ -> noRule
    _ -> noRule
  where
    noRule = do                       -- C l r
      k <- alloc (Prim "C")
      x <- mkApp k l
      mkApp x r
```

This version works, but the graph operations obscure the simple equations. The function reads cells, checks whether a rule applies, and builds the result. Each read also needs a fallback for a node that does not match.

Cycles add another concern: the traversal must remember which cells it has abstracted and reserve a result cell before visiting each node's children. That machinery matters, but I will leave it out here.

Can we retain the concise equations when abstracting over a graph? **Yes!** We can separate the algorithm into three phases: reading, rule matching, and building.

### View

To obtain a pure view of the heap, I take inspiration from Philip Wadler's 1987 POPL paper, _Views: A Way for Pattern Matching to Cohabit with Data Abstraction_[@DBLP:conf/popl/Wadler87]. A view lets us observe a value through a representation different from its underlying one.

For example, suppose we want to match both the first and last elements of a list. We can write a function that returns those elements along with the list between them:

```haskell
ends :: [a] -> Maybe (a, [a], a)
ends (x : rest@(_ : _)) = Just (x, init rest, last rest)
ends _                  = Nothing
```

The result is a `Maybe` because a list may be too short to have both a first and a last element. We can call `ends` in a pattern guard. For example, this function checks whether a list is a palindrome:

```haskell
palindrome :: Eq a => [a] -> Bool
palindrome xs
  | Just (x, mid, y) <- ends xs = x == y && palindrome mid
  | otherwise                   = True
```

The guard `Just (x, mid, y) <- ends xs` computes an alternative representation of the list and matches against it.

We can do something similar with the heap. We extract the pure heap object from `Eval` and construct a lazy view of its graph. First, we define the shapes that our rules need to inspect:

```haskell
-- | The shape of a cell
data Shape
    = Comb String -- ^ Primitive combinator
    | Ap V V      -- ^ Application
    | Pending     -- ^ Reserved cell whose contents are not yet decided
    | Other       -- ^ Any node that the rules never need to know about
```

The `Ap` constructor refers to `V`, our type for views:

```haskell
-- | The view of a cell.
data V = V
    { vPtr   :: Ptr   -- ^ Pointer into the heap
    , vShape :: Shape -- ^ Shape of the graph at that pointer
    }
```

The underlying heap object of the `Eval` monad has an API like this:

```haskell
data Heap

lookup :: Ptr -> Heap -> Node
alloc  :: Node -> Heap -> (Ptr, Heap)
update :: Ptr -> Node -> Heap -> Heap
-- more, unimportant for this post
```

The view function takes a heap, a pointer, and a list of cells that have been reserved for results but not yet filled. My implementation uses this list when abstracting cyclic graphs, so the rules do not inspect a result before it exists. The examples below leave out the machinery for cycles and therefore always pass an empty list. The function returns a `V`:

```haskell
-- | View a cell of the heap
view :: [Ptr] -> Heap -> Ptr -> V
view pending h = go []
  where
    -- seen guards against cycles of indirections
    go seen p
        | p `elem` pending = V p Pending
        | p `elem` seen    = V p Other
        | otherwise = case H.lookup p h of
            Ind q   -> go (p : seen) q
            -- The recursive calls to go are lazy
            App f a -> V p (Ap (go [] f) (go [] a))
            Prim c  -> V p (Comb c)
            _       -> V p Other

```

The function looks up a heap node and constructs a `V`. Its recursive calls for application nodes are lazy, so it only looks as far into the graph as a consumer demands.

Pattern synonyms let us match the shape without mentioning the pointer:

```haskell
infixl 9 :@
  
-- | Match an application
pattern (:@) :: V -> V -> V
pattern f :@ a <- V _ (Ap f a)

-- | Match a primitive combinator
pattern Cmb :: String -> V
pattern Cmb c <- V _ (Comb c)

pattern S, K, I, B, C, P, Y :: V
pattern S <- Cmb "S"
pattern K <- Cmb "K"
pattern I <- Cmb "I"
pattern B <- Cmb "B"
pattern C <- Cmb "C"
pattern P <- Cmb "P"
pattern Y <- Cmb "Y"
```

We can now match the shape of a heap graph:

```haskell
-- | Does the graph have the shape S K I?
isSKI :: V -> Bool
isSKI (S :@ K :@ I) = True
isSKI _             = False

checkSKI :: Ptr -> Eval Bool
checkSKI p = do
    h <- gets heap
    return (isSKI (view [] h p))
```

The function `isSKI` can inspect the graph without knowing about pointers, heaps, or the `Eval` monad. Internally, `view` uses an unsafe heap lookup, which crashes if the cell is not allocated. A safe lookup returning `Maybe` is available, but nesting many such lookups makes the code harder to read.

### Build

Now that we can read the heap, we turn to writing it. A rule should describe what it wants to allocate without writing anything itself. We represent that description with a `Term`:

```haskell
-- | A term to build
data Term
    = TPtr Ptr
    | TComb String
    | TApp Term Term
  deriving (Eq, Show)
  
infixl 9 .@
  
-- | Application
(.@) :: Term -> Term -> Term
(.@) = TApp
  
-- | A primitive combinator
comb :: String -> Term
comb = TComb
  
-- | Refer to a viewed cell
ptr :: V -> Term
ptr = TPtr . vPtr
```

The `.@` operator constructs applications in a `Term`; it is distinct from the `:@` pattern used for views. Once a rule has constructed a `Term`, `build` performs the heap operations:

```haskell
-- | Allocate a term on the heap
build :: Term -> Eval Ptr
build (TPtr q)   = return q
build (TComb c)  = asks (prim c . snd) -- return Ptr to primitive node
build (TApp x y) = do
    x' <- build x
    y' <- build y
    mkApp x' y'
```

### Rules

We can now express the rules as pure functions from views to terms. The resulting equations look much like their counterparts in the MicroHs compiler:

```haskell
-- | S e1 e2, optimised
optS :: V -> V -> Term
optS K _                 = comb "I" -- S K e = I
optS (K :@ e1) (K :@ e2) = comb "K" .@ (ptr e1 .@ ptr e2)
optS (K :@ e1) I         = ptr e1
optS (K :@ e1) e2        = optB e1 e2
optS e1 (K :@ e2)        = optC e1 e2
optS (B :@ e1 :@ e2) e3  = comb "S'" .@ ptr e1 .@ ptr e2 .@ ptr e3
optS e1 e2               = comb "S" .@ ptr e1 .@ ptr e2
  
-- | C e1 e2, optimised
optC :: V -> V -> Term
optC (B :@ e1 :@ e2) e3 = comb "C'" .@ ptr e1 .@ ptr e2 .@ ptr e3
optC (C :@ I :@ e2) e3  = comb "P" .@ ptr e2 .@ ptr e3
optC e1 e2              = comb "C" .@ ptr e1 .@ ptr e2
  
-- | B e1 e2, optimised
optB :: V -> V -> Term
optB (B :@ K) P      = comb "O"
optB Y (B :@ K :@ e) = ptr e
optB C (C :@ I)      = comb "P"
optB I e             = ptr e
optB e1 e2           = comb "B" .@ ptr e1 .@ ptr e2
```

The rules are much clearer now, but they still use different notation on each side.
A `V` already has the shape of a term, so we can take this one step further: instead of defining a separate `Term`, we can use `V` to describe either an existing heap cell or a new piece of graph.

```haskell
data V = V
    { vPtr   :: Maybe Ptr
    , vShape :: Shape
    }
-- the function `view` needs to be updated to wrap
-- the pointers in `Just`
```

A view produced from the heap carries a pointer. A newly constructed term has no pointer. By making the pattern synonyms bidirectional, we can use the same notation to inspect a view and construct a term:

```haskell
pattern f :@ a <- V _ (Ap f a) where
    f :@ a = V Nothing (Ap f a)

pattern Cmb c <- V _ (Comb c) where
    Cmb c = V Nothing (Comb c)

pattern S = Cmb "S"
pattern K = Cmb "K"
-- and so on

-- | Reuse a viewed cell or build a new term
build :: V -> Eval Ptr
build (V (Just p) _)     = return p
build (V Nothing (Comb c)) = asks (prim c . snd)
build (V Nothing (Ap f a)) = do
    f' <- build f
    a' <- build a
    mkApp f' a'
build _ = error "build: invalid term"
```

The builder reuses the pointer when one is present. Otherwise, it builds the graph described by the shape, recursively building its children. The rules now use the same notation on both sides:

```haskell
optS :: V -> V -> V
optS K               _         = I
optS (K :@ e1)       (K :@ e2) = K :@ (e1 :@ e2)
optS (K :@ e1)       I         = e1
optS (K :@ e1)       e2        = optB e1 e2
optS e1              (K :@ e2) = optC e1 e2
optS (B :@ e1 :@ e2) e3        = S' :@ e1 :@ e2 :@ e3
optS e1              e2        = S :@ e1 :@ e2

-- optB and optC adapted similarly
```

These rules look just like the equations we started with.
The trade-off is that `V` now serves two purposes: it is both a view of an existing graph and a description of a graph to build.
The types no longer separate those phases as clearly, and build has a failure case.
Whether the simpler rules are worth that trade-off is up to the reader; I will keep my `Term` version!

All that remains is to walk the graph. For an acyclic graph, the following function is sufficient (for the version with a shared `V` type):

```haskell
-- | Abstract the named dummy out of an acyclic graph
abstract :: String -> Ptr -> Eval Ptr
abstract d p = do
    n <- nodeAt p
    case n of
        Dummy d' | d' == d -> build I
        App f a -> do
            f' <- abstract d f
            a' <- abstract d a
            h  <- gets heap
            build (optS (view [] h f') (view [] h a'))
        _ -> do
            h <- gets heap
            build (K :@ view [] h p)
```

This version loses sharing. My implementation remembers which cells it has already abstracted, preserving sharing and handling cycles. It also skips parts of the graph that cannot reach the dummy. These details do not change the rules, so I have left them out of this post.

## Conclusions

Implementing bracket abstraction over graphs is not especially difficult, but the heap operations buried Turner's concise equations. Separating the view, rules, and construction brought those equations back.

I was fortunate to have John Hughes as my PhD co-advisor, and his paper _Why Functional Programming Matters_[@DBLP:journals/cj/Hughes89] comes to mind. He argues that lazy evaluation lets us compose a producer with a consumer that demands only the parts it needs. This implementation is faithful to this philosophy, where the lazy view lets the rules inspect only those parts of the graph necessary.

## Acknowledgements

Lennart Augustsson pointed out that the equations using `Term` might be improved further, which led to the version with `V` as both the view into the graph, and description of yet-to-be-constructed graphs. Thanks!