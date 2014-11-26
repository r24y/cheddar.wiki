**Spec 0.1** is the minimum implementation required to compile and run the following program:

```
// Compute the nth Fibonacci number.
func fib(n:Int):Int {
  return if (n < 1) {
    1;
  } else {
    fib(n-1) + fib(n-2);
  };
}

/* Entry point for the program. */
entry func main():Int {
  println(fib(8));
  println(fib(9));
  println(fib(10));
  return 0;
}
```

## Lexer token types
* Literal
  * IntLiteral: `/\d+/`
* Word
  * Identifier: `/[A-Za-z_]+/`
    * Variable
    * Type
  * `func`
  * `entry`
  * `return`
  * `if`
  * `else`
* Punctuation
  * Operator
    * `+`
    * `-`
    * `<`
  * Bracket
    * `(`
    * `)`
    * `{`
    * `}`
  * `:`
  * `;`

## Parser grammar

I'm just spitballing here and writing a sort of pseudocode grammar. A backslash before a word or symbol means a token that matches that literal. A capitalized word means a token of the given type.

```
program 
    = function-def program 
    | \entry function-def 
    ;

function-def 
    = \func Variable function-params \: Type statement 
    ;

function-params
    = \( arg-list \) 
    | \( \) 
    ;

arg-list 
    = arg \, arg-list 
    | arg 
    ;

arg 
    = Variable \: Type 
    ;

statement 
    = \{ statements \} 
    | expression 
    | \{ \} 
    ;

statements 
    = line-statement statements 
    | line-statement 
    ;

line-statement 
    = expression \; 
    ;

expression
    = \return non-return-expression
    | non-return-expression
    ;

non-return-expression
    = IntLiteral
    | \( expression \)
    | expression Operator expression
    | if-else-expression
    | function-call-expression 
    ;

if-else-expression
    = \if statement \else statement 
    ;
 
function-call-expression
    = Variable tuple
    ;

tuple
    = \( tuple-list \)
    | \( \)
    ;

tuple-list
    = expression \, tuple-list
    | expression
    ;

```

## Available functions and operators
* `println(:Int)`
* `(:Int) < (:Int)`
* `(:Int) + (:Int)`
* `(:Int) - (:Int)`