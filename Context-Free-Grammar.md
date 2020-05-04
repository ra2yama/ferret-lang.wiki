Parsing uses the recursive descent algorithm.

```
The CFG syntax is similar to a regular expression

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


collectionInsert -> collectionCreate ("<" (collectionAccess)? "<" collectionAccess)? ;
collectionCreate -> "[" collectionAccess* "]" | value ("..." value)? ;
collectionAccess -> collectionCreate (":" collectionAccess)? ;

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