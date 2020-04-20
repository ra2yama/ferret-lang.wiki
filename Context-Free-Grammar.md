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

definition -> (IDENTIFIER | collectionAccess) value ";" ;
functionCall -> (IDENTIFIER | function) arguments ;
function -> ("(" parameters? ")" ">")? block ;
parameters -> "(" (IDENTIFIER (" " IDENTIFIER)*)? ")"
arguments -> "(" (value (" " value)*)? ")"

collectionAccess -> (IDENTIFIER | collectionCreate) ":" (NUMBER | value) ;
collectionCreate -> ((functionCall | NUMBER | collectionAccess | IDENTIFIER) "..." (functionCall | NUMBER | collectionAccess | IDENTIFIER)) 
| ("[" (value ":" value)* | (value)* "]") ;

block -> "{" expression* "}" ;

operation -> collectionInsert ";" ;
primary -> BOOLEAN 
         | NUMBER 
         | STRING 
         | collectionAccess 
         | collectionCreate;

collectionInsert -> (IDENTIFIER | collectionCreate | collectionAccess) "<<" (value) ";" ;

boolean -> true | false ;
```