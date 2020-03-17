# **Special Characters**

# ***remember to use .equals always >:-(***

`#` - a comment\
`{}` - denotes a generic function, see generic function description\
`[a b]` - denotes a list\
`[a: b]` - denotes a map, see maps\
`()` - denote parameters to a function

_Operators are normal functions_

_spaces separate items in a list/parameters_
_all lines followed by a semicolon ';'_

# **Variables**

Types: booleans, numbers, strings, functions, lists, maps

setting/mutating variables is done by saying:\
  `var_name var_value;`
  
   e.g.
```
a 1; # creates a new variable a, set to 1 # this gets added to the local namespace
b a; # b = a
b +(a b); # b = a + b # -> 2
```

_namespaces are represented in the interpreter as a map, and are copied within functions and classes_
  _parent namespace? child namespace?_

# **Lists/Maps:**

lists are written as `[]`\
  e.g. 
    `my-list [0 1 2 3]; # a list of 0, 1, 2, 3`
  
and are accessed with `list:index`\
  e.g. 
```
my-list:3 # -> 3
["dog" "carrot" "orange"]:2 # -> "orange"
```
maps are written as `[:]`, and should be used (for now) in place of OOP.\
  Entries are written as alternating keys and pairs

  e.g.
```
my-map [key1: "pair1" key2: "pair2"]; # the colons are what differentiates a map from a list # empty maps can be made with [:]

a-map [:];
a-map << key: "value";

a-map; # -> [key: "value"]
```
values are accessed with `map:key`
  e.g. `my-map:key2 # -> "pair2"`

# **Functions**
  Generic functions are denoted by `{ function_body }`, and Function calls are denoted by `{ function_body }( parameters )`

  Note that if a generic function is assigned to a variable, it can be called as `function_name( parameters )`.

  It's important to keep in mind that any parentheses after a function will be interpreted as a function call, and thus will try to evaluate. Any function without parentheses will be interpreted as a function datatype.

# **Function Parameters**
  Parameters in Ferret can have two forms: named and unnamed.

  Named parameters take the form of `(a b) > { function_body }`, whereas unnamed parameters can be used as `{ @1 @2 @3 ...}` where @n represents the nth parameter given to the function.

  e.g.
```
(a) > {*(2 a)} (2) # -> 4 # generic function 1
# or...
{*(2 @1)} (2) # -> 4 # generic function 2

f (a b) > {
  +(*(a b) 45)
} # a named function, f, that adds 45 to the product of two numbers
# or...
f {
  +(*(@1 @2) 45)
} # a function with unnamed parameters

f(15 2) # -> 75

```


# **Default Functions:**
  operators: `+, -, *, /, <, >, <=, >=, =, !=, ^`\
    _operators serve as normal functions taking in two parameters_

  `value => function` e.g. ```a => {+(@1 2)} print # threading function that passes it along the chain, each feeding into the next```

  `list >>> {*(@1 @2)}` # accumulates a list (foldl) into one value

  `list << value` # adds to a list or map
    e.g.
    `[1 2] << 3 # -> [1 2 3]`

  `and (boolean boolean...) -> boolean`
    returns true if both expressions return true
  
  `or (boolean boolean...) -> boolean`
    returns true if any expression is true

  `not (boolean) -> boolean`
    returns the opposite of the given boolean

  `++ (number) -> number`
    returns the given number + 1

  `-- (number) -> number`
    returns the given umber - 1

  `print (string) -> void`
    prints the given string to the java console

  `add (value list) -> list`
    MUTATES the given list by adding the given value to the end
  
  `add (string value map) -> list`
    MUTATES the given list by adding the given value to the end

