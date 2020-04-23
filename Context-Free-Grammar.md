Parse (mentally) the below CFG like a regular expression.

```
program -> expression* EOF;
expression -> definition 
            | value ";" ;

value -> primary 
       | operation 
       | IDENTIFIER 
       | function 
       | functionCall 
       | collectionAccess 
       | collectionCreate;

definition -> collectionAccess collectionAccess ";" ;
functionCall -> (IDENTIFIER | function) arguments ;
function -> ("(" parameters? ")" ">")? block ;
parameters -> "(" (IDENTIFIER (" " IDENTIFIER)*)? ")"
arguments -> "(" (value (" " value)*)? ")"

collectionAccess -> IDENTIFIER | (IDENTIFIER | collectionCreate) ":" (NUMBER | value) ;
collectionCreate -> value ("..." value)? | ("[" (value ":" value)* | (value)* "]") ;

block -> "{" expression* "}" ;

operation -> collectionCreate;
primary -> BOOLEAN 
         | NUMBER 
         | STRING 
         | collectionAccess 
         | collectionCreate;

collectionInsert -> (IDENTIFIER | collectionCreate | collectionAccess) "<<" (value) ";" ;

boolean -> true | false ;
```