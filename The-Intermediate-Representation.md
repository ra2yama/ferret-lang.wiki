# **AST Inspo**

I took inspiration for the intermediate representation from an Abstract Syntax Tree (AST), as the middle step between parsing and interpreting. However, I decided to incorporate the evaluation in the same tree structure, so I can call a recursive method on my tree and have it evaluate (for this reason, I'm not sure how abstract it is).

There are a few interfaces and classes that make up the functionality of the intermediate representation.

# **Namespace**
Namely, one of the most heavily used classes is the Namespace class, which represents the values at various scopes of the program. It makes heavy use of mutation and the idea that different Objects can point to the same HashMap Object. Each Namespace holds a list of HashMaps, and when a new scope (and Namespace) is introduced, a new HashMap is created and added to the list. This ensures that any mutations to outside scopes both inside and outside the scope mutate the same HashMap Object.

# **IExpression**
Every class in the tree structure (excluding Namespaces) should inherit this interface in some form. This ensures that every node of the tree has the method `IValue eval(Namespace namespace)`, which allows the tree to be evaluated.

# **IValue**
This interface extends IExpression and accounts for everything that represents a value in the program (i.e. most everything).

# **Sequence, Function, and FunctionCall**
Since the language supports first class functions, there has to be an IValue function that evaluates to itself. That's what the Function class serves as. FunctionCalls serve to run the function bodies, passing them the appropriate arguments through a separate call() method. The bodies are stored as Sequences, which only inherit IExpression (and not IValue), and represent a sequence of expressions.

Generic functions are always created with `{}`

Sequences always return the IValue of the last IExpression in their list.

**NOTE:** FunctionCall arguments are evaluated eagerly (which might change in the future). This might produce some strange side effects when calling functions in if functions for example.

```
if (true print("yes") print("no")); # will print both yes and no, because functioncall arguments are evaluated eagerly, before the if condition is even considered

# the correct way to do it would be:

if (true {print("yes")} {print("no")}); # this wraps both the true and false case in generic functions, which get called by the if function
```


# **TODO:**

~~change eval return type to an IValue~~ \
~~take out the params from eval
in fact, make eval take in a namespace, and when it's called in a sequence, pass it down.
not everything needs a namespace, only when it's called~~

~~(maybe) have each function/sequence hold a list of Namespaces, so that the global can always modify and reference back to the same thing, while local don't have to be global~~ 

change function calls to allow for References as function bodies (take an IValue that has to eval() to a Function)

Do Namespaces never need to be stored?? Only passed down through the eval()???

order of things to implements in run engine:

CONDITIONALS/RECURSION

LISTS/MAPS

OPERATORS

LOOPS

also,

run mutation checks:

```
my-var true;

mutater (a-var) > {
  a-var false;
}

mutater(my-var); # -> false

my-var; # -> ??? hopefully false
```