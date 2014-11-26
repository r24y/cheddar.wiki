This page will constitute the Cheddar specification, whenever I get around to finishing it.

# Modules
Each Cheddar file is its own module. You can either `require` or `import` other modules. `require`d modules will be namespaced; `import`ed modules will be added to the local namespace.


### Example
> **foo.ch**
>
>     import ./bar;
>     require ./baz;
>
>     entry func main(){
>       grok();
>       baz.doSomething();
>     }
>
> **bar.ch**
>
>     // When you declare a function "public", it gets
>     // exported so other modules can use it
>     public func grok(){
>       stdio.println("grok() called");
>     }
>
> **baz.ch**
>
>     // This function is declared public, but because foo.ch
>     // uses "require" instead of "import", must be called as
>     // baz.doSomething() from within foo.ch.
>     public func doSomething(){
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
>     entry func main(){
>       bar.grok();
>       doSomething();
>     }

# Variables
Variables are declared with the `var` keyword. Constants are declared with either `val` or `const`.

    var x = 5;
    val y = 4;
    y = 3;    // compiler error; can't reassign a constant

# Expressions
Everything in Cheddar is an expression.

    var x = 5;
    var y = x + 2;
    var z = if (x == 7) {
      "Great!";
    } else {
      "Not so great!";
    }; // z now contains the string "Great!"

Declare a variable's type with a colon followed by the type name.

    var greeting:String;
    greeting = "Hello, world!";
    greeting = 5; // compiler error

# Conditional
If/else just like in C-family languages.

    if (sky.color == BLUE) {
      stdio.println("Everything's ok.");
    } else {
      stdio.println("Better get an umbrella.");
    }

# Error handling
Try/catch just like Java, but you still get to return a value if you want.

    x = try {
      1/0;
    } catch(ex:DivideByZeroException) {
      stderr.println("Can't do that!");
      Double.NaN;
    };

# Types
A type is declared with the `type` keyword.

    type Complex {
      real:Double;
      imag:Double;
    }

Types can be declared `public` and therefore exported.

# Functions
A function is declared with the `func` keyword.

    func abs(c:Complex) {
      return sqrt( c.real*c.real + c.imag*c.imag );
    }

Functions can be declared `public` and therefore exported.

For simple functions, it might make sense to use the arrow notation:

    func abs(c:Complex) => sqrt( c.real*c.real + c.imag*c.imag );

A function written in arrow notation implicitly returns its last expression. Since an expression can consist of multiple expressions wrapped in curly braces, you can also use arrow notation on more complex functions:

    func abs(c:Complex) => {
      val r = c.real;
      val i = c.imag;
      sqrt( r*r + i*i );
    }

One special function is `main()`: to serve as the entry point for a program, it must be written with the `entry` keyword:

    entry func main(){
      stdio.println("Hello, world!");
    }

## Calling functions

Any function may be called the way its signature is written:

    z = abs(c);

However, you can also use dot notation to call a function. The callee is placed as the first argument:

    z = c.abs();

In addition, you can also specify a function as being `pure`, or having no side effects. If you do this, and it has no arguments, then you can call it with dot notation with no parentheses, as if it were a field:

    pure func abs(c:Complex) => sqrt( c.real*c.real + c.imag*c.imag );
    z = c.abs

# Operators
An operator is similar to a function, and is declared with the `operator` keyword. Operators must be declared `infix`, `prefix`, or `postfix`, depending on whether they are unary or binary and their placement.

    public infix operator +(a:Complex, b:Complex) {
      return Complex( a.real + b.real, a.imag + b.imag );
    }

Operators can be declared `public` and therefore exported. Operators can also be declared `pure`, but right now this has no effect other than communicating its purity to another programmer. This will likely be incorporated into a doctool, if one ever gets written.

An operator identifier matches one of the following regexes:

* `/^\\?[A-Za-z_$][A-Za-z0-9_$]*$/` alphanumeric with optional backslash at the start
* `/^[:symbol:]+$/` entirely symbolic

# Standard I/O
> _In the future:_ `process` will refer to an object similar to NodeJS's [`process`](http://nodejs.org/api/process.html). `process.stdin`, `process.stdout`, and `process.stderr` will all be provided. Right now, though, the `stdio` methods will all be implemented as dumbly as possible.

`stdio.println(msg:String)` prints the given message to stdout.

`stdio.readln()` blocks and reads from stdin until a newline character is found.

`stdio.read()` reads a single byte.

`stderr.println(err:String)` prints the given message to stderr.