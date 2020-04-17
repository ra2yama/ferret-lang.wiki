Parse (mentally) the below CFG like a regular expression.

```
program -> expression* EOF;
expression -> definition | value ";" ;

value -> functionCall | primary | operation | IDENTIFIER | function;

definition -> (IDENTIFIER | collectionAccess) (value | collectionCreate) ";" ;
functionCall -> (IDENTIFIER | function) parameters ;
function -> ("(" parameters? ")" ">")? block ;
parameters ->

collectionAccess -> (IDENTIFIER | collectionCreate) ":" (NUMBER | value) ;
collectionCreate -> ((functionCall | NUMBER | collectionAccess) "..." (functionCall | NUMBER | collectionAccess))
 | ("[" (value ":" value)* | (value)* "]") ;

block -> "{" expression* "}" ;

operation -> (primary | IDENTIFIER) collectionAccess ";" ;
primary -> boolean | NUMBER | STRING | collectionAccess | collectionCreate;

boolean -> true | false ;

```