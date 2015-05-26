This page will constitute the Cheddar specification, whenever I get around to finishing it.

> **Note: at the moment this page is terribly inconsistent with itself. It's really just a brain dump at the moment, and I may or may not ever clean it up.**

# Modules
Each Cheddar file is its own module. You can either `require` or `import` other modules. `require`d modules will be namespaced; `import`ed modules will be added to the local namespace.


### Example
> **foo.ch**
>
>     import ./bar;
>     require ./baz;
>
>     // `main` needs to be exported.
>     export main::IO<()> = {
>       grok();
>       baz.doSomething();
>     }
>
> **bar.ch**
>
>     // When you `export` a function, it gets
>     // exported so other modules can use it
>     export grok::IO<()> = {
>       stdio.println("grok() called");
>     }
>
> **baz.ch**
>
>     // This function is exported, but because foo.ch
>     // uses "require" instead of "import", must be called as
>     // baz.doSomething() from within foo.ch.
>     export doSomething::IO<()> = {
>       stdio.println("doSomething() called");
>     }
>
> **quux.ch**
>
>     // This relies on the same modules as foo.ch, but since
>     // they're included differently, the invocations are different.
>     require ./bar;
>     import ./baz;
>
>     export main::IO<()> = {
>       bar.grok();
>       doSomething();
>     }

# Variables
You can define constants using `let`.

    let x = 5;
    let y = 4;
    y = 3;    // compiler error; can't reassign

# Expressions
Everything in Cheddar is an expression.

    let x = 5;
    let y = x + 2;
    let z = if (y == 7) {
      "Great!";
    } else {
      "Not so great!";
    }; // z is "Great!"

# Conditional
If/else just like in C-family languages.

    if (sky.color == BLUE) {
      stdio.println("Everything's ok.");
    } else {
      stdio.println("Better get an umbrella.");
    }

Guards just like Haskell.

    let z
      | x > 50 = "Pretty big."
      | otherwise = "Not so big."

# Error handling
Try/catch just like Java, but you still get to return a value if you want.

    x = try {
      1/0;
    } catch(ex::DivideByZeroException) {
      stderr.println("Can't do that!");
      Double.NaN;
    };

# Types
A type is declared with the `type` keyword.

    type Complex = {
      real::Double
      imag::Double
    }

Types can be declared `public` and therefore exported.

# Functions
A function is declared with just parens and curly braces.

    abs::Complex = (c::Complex){
      return sqrt( c.real*c.real + c.imag*c.imag );
    }

You can omit the return type and have the type checker infer it (advanced feature, implement later):

    abs = (c::Complex) {
      return sqrt( c.real * c.real + c.imag * c.imag );
    }

Functions can be declared `export`ed.

For simple functions, it might make sense to use the arrow notation:

    abs(c:Complex) => sqrt( c.real*c.real + c.imag*c.imag );

A function written in arrow notation implicitly returns its last expression. Since an expression can consist of multiple expressions wrapped in curly braces, you can also use arrow notation on more complex functions:

    abs(c:Complex) => {
      let r = c.real;
      let i = c.imag;
      sqrt( r*r + i*i );
    }

## Calling functions

Any function may be called the way its signature is written:

    let z = abs(c);

However, you can also use dot notation to call a function. The callee is placed as the first argument:

    let z = c.abs();

In addition, you can also specify a function as being `pure`, or having no side effects. If you do this, and it has no arguments, then you can call it with dot notation with no parentheses, as if it were a field:

    pure func abs(c:Complex) => sqrt( c.real*c.real + c.imag*c.imag );
    z = c.abs

# Operators
An operator is similar to a function, and is declared with the `operator` keyword. Operators must be declared `infix`, `prefix`, or `postfix`, depending on whether they are unary or binary and their placement.

    public infix operator +(a:Complex, b:Complex) {
      return Complex( a.real + b.real, a.imag + b.imag );
    }

Operators can be declared `public` and therefore exported. Operators can also be declared `pure`, which means it cannot modify its operands. The `pure` keyword will also likely be picked up on in
a doctool, if one ever gets written.

An operator identifier matches one of the following regexes:

* `/^\\?[A-Za-z_$][A-Za-z0-9_$]*$/` alphanumeric with optional backslash at the start
* `/^[:symbol:]+$/` entirely symbolic

# Standard I/O
> _In the future:_ `process` will refer to an object similar to NodeJS's [`process`](http://nodejs.org/api/process.html). `process.stdin`, `process.stdout`, and `process.stderr` will all be provided. Right now, though, the `stdio` methods will all be implemented as dumbly as possible.

`stdio.println(msg:String)` prints the given message to stdout.

`stdio.readln()` blocks and reads from stdin until a newline character is found.

`stdio.read()` reads a single byte.

`stderr.println(err:String)` prints the given message to stderr.