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