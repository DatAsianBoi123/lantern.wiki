Functions in Lantern are a way to bundle reusable behavior. In fact, the entrypoint of every Lantern program is itself a function! It provides the behavior of the program when executed.

Functions are defined using the `fun` keyword and can have any number of parameters and a return type. For example, take a look at this function definition:

```la
fun add(a: int, b: int) -> int {
  val sum = a + b;
  return sum;
}
```

This function is named `add` and it takes two different parameters, `a` and `b`. In this case, both of these parameters are integers. We can use these parameters in the function body in a way similar to variables, such as performing operations on them. Additionally, it returns an `int` back to the caller using the `return` keyword. In the function body, we are doing a simple addition calculation and storing in the `sum` variable. Then, we return that sum and give it back to the caller. Calling this function should look familiar:

```la
fun main() {
  add(2, 5);
}
```

Function arguments match with its parameters sequentially. In the case above, calling the `add` function means assigning `2` to `a` and `5` to `b`.
Additionally, functions can be called *before they're defined*. Lantern is smart enough to know what function you're calling before you define it in the code:

```la
using std{};

fun main() {
  add(2, 5);
}

fun add(a: int, b: int) -> int {
  return a + b;
}
```

We can also store the result of the function (what it returns) in a variable:

```la
fun main() {
  val sum = add(2, 5);
  // sum is 7
}
```

Note that `sum` here is an `int`, since the `add` function returns an `int`.

Functions can also be used as values:

```la
fun main() {
  val add_function = add;

  val sum = add_function(5, 5);
  // sum is 10
}
```

Note that we don't use parenthesis after `add` since we are not calling the function. Instead, we are assigning the function itself to the variable `add_function`. Lantern automatically infers this type to be a special `fun(int, int) -> int` type. Later, we can call this variable like any other function.
Lantern has *first-class functions*: a function can take a function as an argument and/or return a function as a value.
For example, we can define a function with this signature:

```la
fun compose(f: fun(float) -> str, g: fun() -> float) -> str {
  return f(g());
}
```

Functions can be defined both top-level but also *in other functions*. Take the following example:

```la
fun foo() {
  println("Hello from top-level");
}

fun main() {
  foo();

  fun bar() {
    println("Hello from main()");
  }

  bar();
}

// Hello from top-level
// Hello from main()
```

In this case, we define 2 top-level functions: `foo` and `main`. Additionally, we define the function `bar` inside `main` and call this function.
If you try to call `bar` inside of `foo`, you will get an error: `unknown identifier foo`.
This is because of Lantern's *scoping rules*, which we will look at more later in this guide.
Another important thing to note is that functions *cannot* capture, or reference, variables defined outside of the function. Consider the following example:

```la
using std{};

fun main() {
  val a = 10;
  
  fun print_a() {
    println(a.to_str());
  }
}
```

Trying to run that gives us an error:

```
error: unknown identifier `a`
  in main.la:7:13:

      println(a.to_str());
              ^ unknown identifier `a`
```

The variable `a` is defined outside of `print_a`, so it cannot reference it.

Functions can also be called *recursively*. That is, a function can call (and reference) itself. Take a simple example of a factorial:

```la
fun factorial(n: int) -> int {
  if (n <= 1) {
    return 1;
  }
  return n * factorial(n - 1);
}
```

Then, we can compute factorials using this function:

```la
val five_factorial = factorial(5);
// five_factorial is 120
```

Keep in mind that if we get rid of the condition at the top of the function, the function will continuously call itself until our program runs out of memory and crashes.

```la
using std{};

fun factorial(n: int) -> int {
  return n * factorial(n - 1);
}

fun main() {
  factorial(5);
}
```

Running the above program gives us a stack overflow error:

```
Error: Stack overflow
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  at factorial (factorial:4)
  ...and 653 more
```

## Lambdas

Lambdas are a way to create anonymous (unnamed) functions. This reduces boilerplate in cases where a function does not need to be referenced more than once, allowing you to create a function concisely.

Lambdas in Lantern are defined as such: `|param: type, ...| -> return type { statements }`.
The `-> return type` can be omitted if the lambda returns nothing. Contrary to other languages, Lantern's type inference is quite weak.
This means that all type annotations in a lambda expression definition are *required*, including parameter types and return type (if any).

Take this (rather contrived) example:

```la
using std{};

fun map_int_to_str(int: int, mapper: fun(int) -> str) -> str {
  return mapper(int);
}

fun main() {
  val my_int = 10;

  fun int_to_str(int: int) -> str {
    return "integer: ".concat(int.to_str())
  }

  print(map_int_to_str(my_int, int_to_str));
}

// prints `integer: 10`
```

In the code above, we have to create a whole new function called `int_to_str`, even when we only reference it once and only call it once.
We can instead write this as a lambda:

```la
using std{};

fun map_int_to_str(int: int, mapper: fun(int) -> str) -> str {
  return mapper(int);
}

fun main() {
  val my_int = 10;

  print(map_int_to_str(my_int, |int: int| -> str {
    return "integer: ".concat(int.to_str());
  }));
}

// prints `integer: 10`
```

As of writing, lambdas in Lantern are currently *closed*. That is, they have no closure over their environment.
This means they act similar to functions: they cannot reference variables defined outside of the lambda body.
Don't worry, this is a planned feature.
