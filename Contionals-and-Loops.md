Lantern, like many other languages, has a way to write branching/conditional code. For example, doing a calculation only if some flag is set.
Before we jump into that, we should first familiarize ourselves with booleans.

Booleans, or `bool`s, in Lantern are `true`/`false` values.

```la
using std{};

fun main() {
  val yes = true;
  val no: bool = false;
}
```

Lantern also provides the `&&` and `||` (*and* and *or*, respectively) operators that act on these booleans.
Note that these operations are *short-circuiting*, meaning they may skip evaluating the 2nd expression depending on the value of the first expression.

```la
using std{};

fun print_hi() -> bool {
  println("hi");
  return true;
}

fun main() {
  false && print_hi();
  true || print_hi();
  // `hi` is not printed in either case
}
```

Booleans can also be inverted using the not `!` operator: `!boolean`.

## If Statements

Lantern can execute code conditionally through an if statement. Take the following example:

```la
using std{};

fun main() {
  val flag = true;

  if (flag) {
    println("true!");
  }
}
```

Running the code, it prints `true!`. However, if we set `flag` equal to `false` instead, nothing will print. That is because we only print if `flag` is true.
We can also add an `else` branch that will execute if the initial condition is false:

```la
if (flag) {
  println("true!");
} else {
  println("false!");
}
```

Along with an `else` branch, we can also add `else if` branches that check an additional condition if the first is false:

```la
using std{};

fun main() {
  val flag = false;
  val flag2 = true;

  if (flag) {
    println("flag is true");
  } else if (flag2) {
    println("flag is false but flag2 is true");
  } else {
    println("both flags are false");
  }
}
```

Lantern also allows us to do comparisons between numbers, which produce booleans.

```la
using std{};

fun main() {
  val my_num = 12;

  if (my_num > 10) {
    println("number is larger than 10");
  } else {
    println("number is not larger than 10");
  }
}
```

## Loops

Lantern also allows us to loop code using while statements. Consider the following example:

```la
using std{};

fun main() {
  val i = 0;

  while (i < 5) {
    println("hello");
    i += 1; // this syntax is equivalent to i = i + 1
  }
}
```

This program prints `hello` 5 times. A while statement continuously executes the code in its body until the condition is `false`.
In the example above, i = 0 at first, so the while statement executes its body. Then, it checks the condition again. 1 < 5, so it executes its body again.
This continues until i = 5, in which case the condition is no longer true and the while statement terminates.

Be careful of infinite loops: removing `i += 1` causes the condition to always be true, resulting in an infinite loop that will never terminate.

Although this syntax is quite verbose, `for`-style loops (and, by extension, iterators) are a planned feature.

Special keywords can also be used to skip an iteration and stop iteration completely. For example, we could rewrite the example above using a break statement:

```la
using std{};

fun main() {
  val i = 0;

  while (true) {
    if (i >= 5) {
      break;
    }
    println("hello");
    i += 1;
  }
}
```

An iteration can also be skipped using a continue statement. For example, this is a program that adds all even numbers from 0-10:

```la
using std{};

fun main() {
  val sum = 0;

  val i = 0;
  while (i <= 10) {
    // the % operator computes the modulus of two numbers, or the remainder of the two numbers
    // this condition tests if the modulus of if and 2 is 1, meaning it's an odd number
    if (i % 2 == 1) {
      // we still have to have this addition here since the other one is skipped
      i += 1;
      continue;
    }
    sum += i;

    i += 1;
  }

  println(sum.to_str());
}
```

Notice how even after Lantern encounters a continue, iteration still continues (or tries to). If the code was changed to use a break statement instead,
the loop would stop after the first odd number it encounters.

Also keep in mind that `break` and `continue` only apply to the inner-most loop.

```la
using std{};

fun main() {
  val i = 0;
  while (i < 5) {
    val j = 0;
    while (j < i) {
      // this break statement breaks out of the while loop defined right above this comment
      break;
    }
    // this continue statement continues the `while (i < 5)` loop
    continue;
  }
}
```
