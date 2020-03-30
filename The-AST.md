**The types of nodes in the AST are:**
- FunctionCall
- Operation
- Definition

Sequence bodies are also ast nodes

to do:

~~change eval return type to an IValue~~ \
take out the params from eval \
in fact, make eval take in a namespace, and when it's called in a sequence, pass it down.
not everything needs a namespace, only when it's called

(maybe) have each function/sequence hold a list of Namespaces, so that the global can always modify and reference back to the same thing, while local don't have to be global \\

change function calls to allow for References as function bodies (take an IValue that has to eval() to a Function)