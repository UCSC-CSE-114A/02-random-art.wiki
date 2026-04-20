# Assignment 2: Tail Recursion and Random Art (105 points)

The objective of this assignment is for you to improve your understanding of recursion and recursive datatypes, which are key for understanding how programming languages are implemented.

In the first part of the assignment, you'll get practice with tail recursion.

In the second part of the assignment, you'll define a (recursive, of course!) type for **expressions** in a small, special-purpose programming language. Then you'll implement an **interpreter** for those expressions, and ultimately produce random psychedelic images using them!

## Submission Instructions

**This assignment may be done either individually, or as a team of two.**

If you choose to work as a team of two, **both teammates will be expected to be able to understand and explain all of the submitted code**.  You need to work on all the problems collaboratively -- pair programming on all problems -- rather than splitting up the problems and working independently. As a result, working as a team may actually be harder than working alone, since it depends on both of your communication and collaboration skills.

We recommend working alone unless you have already identified a teammate who you know well and are confident that you can communicate and collaborate with well.

When you accept the assignment on GitHub Classroom, you'll be asked to create a team or join an existing team.
* If you want to work individually, just create a new team for yourself (and name your team however you like). We recommend working alone unless you have already identified a teammate who you know well and are confident that you can communicate and collaborate with well.
* If you want to work together with another student, then decide which person will create the team, and then have the other person join the newly created team. Both of you will need to accept the assignment on GitHub Classroom, but the first person will create the team and the second person will join the team.  The team will then work together in a single repository.  **Do not join someone's team without getting their permission first!**

Even if you work on a team, **each teammate still needs to individually submit the assignment to the autograder**. You will each individually receive a grade this way.

To submit your code, first commit and push your repository to GitHub.  Then, submit to the autograder using the instructions below.  **It's not enough to push to GitHub -- you need to actually submit to the autograder to receive credit!**

When you are ready to submit your assignment to the autograder, follow these instructions step-by-step:

1. You **must** create a file `INTEGRITY.md` at the top level of your assignment repository in which you give credit to all sources you used while working on the assignment. Thorough citation is the way to avoid running afoul of accusations of misconduct.
    - **If you work as a team, then your team's `INTEGRITY.md` file should include the names of both teammates, and should explain how you collaborated on all the assignment problems.**
    - See [Assignment 0](https://github.com/UCSC-CSE-114A/00-lambda/wiki/README) for an example of the  level of detail that is expected.
    - If you didn't reference any external sources, just say so in `INTEGRITY.md`.
2. Commit and push your changes to your private repository on the CSE114A GitHub organization. (You should be doing this incrementally as you work on the assignment anyway.)
3. Submit your solutions using the autograder client:
    ```shell
    python3 -m autograder.run.submit INTEGRITY.md src/TailRecursion.hs src/RandomArt.hs --user <email> --pass <password> --course <course>
    ```
    where `<email>` is your UCSC email address, `<password>` is your autograder password, and `<course>` is an identifier specific to this course and section, which you can find on the Canvas assignment description for this assignment.

Running the `autograder.run.submit` command will submit your code to the autograder for evaluation and print out the results. Have patience -- it might take a minute or two to see output from the autograder. You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has other commands that you can use to interact with the autograder. In particular, you can run `python3 -m autograder.run.peek` to see the results of your last submission, and `python3 -m autograder.run.history` to see the results of all your submissions. Refer to the [autograder client documentation](https://github.com/edulinq/autograder-py/blob/main/README.md#commands-for-students) for more information.

If you cannot get your implementation of a function to compile by the time you submit your solutions, leave the broken function defined as `error ...`, with your partial solution enclosed below as a comment. Since all of your solutions are compiled together, a compile-time error with one solution would prevent **all** of them from being graded!

## Solving the Problems

In this assignment, you will edit the [src/TailRecursion.hs](../blob/main/src/TailRecursion.hs) and [src/RandomArt.hs](../blob/main/src/RandomArt.hs) files. These files contain a set of functions with bodies that simply throw an error (`error "TBD: "`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

```haskell
f xs = error "TBD: ..."
```

you are also allowed to split this definition into multiple equations, like so:

```haskell
f []     = ...
f (x:xs) = ...
```

All the problems require relatively little code ranging from 2 to 10 lines. If any function requires more than that, you can be sure that you need to rethink your solution.


## Checking your Solutions

As you complete each problem, you should run `stack test` to check for various possible issues with your solution. If any tests fail, you will not get full credit. Conversely, you should assume that the autograder may run some additional tests that are not included with the assignment; so having a clean `stack test` does not necessarily mean that your assignment will get full points. You should only trust the numbers reported by the autograder when you [submit your assignment](#submission-instructions).

When you run `stack test`, the end of the output should include the lines

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above, your code will receive a zero.**

The other lines will give you a readout for each test. You are encouraged to try to understand the testing code, but you will not be graded on this.

You may also find it useful to use the Haskell interpreter, GHCi, to test your code by hand. To do this, run the `stack ghci` command, which should wait for further input on a `ghci> ` prompt. You can enter Haskell expressions at this prompt to evaluate them, including expressions that use functions defined in the assignment. The [`ghci` documentation](https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html) has a fuller introduction to GHCi.

# Problem Descriptions

## Part 1: Tail Recursion

We say that a recursive function is *tail-recursive* if every recursive call the function makes is in [*tail position*](https://en.wikipedia.org/wiki/Tail_call). A call is in tail position if it is the last thing the function does before returning.

Consider the following implementation of the `listLength` function, which takes a list and returns its length:

```haskell
listLength :: [a] -> Int
listLength []     = 0
listLength (_:xs) = 1 + listLength xs
```

Unless it's called on an empty list, the last thing that `listLength` does before returning is a `+` operation -- it adds `1` together with the result of calling `listLength`.  Therefore, `listLength` is *not* tail-recursive, because the last thing it does before returning is call `+`, rather than making a recursive call to itself.

When executed, non-tail-recursive functions can quickly run out of stack space, because they use space proportional to the size of their input.

Under the hood, tail-recursive functions can be efficiently implemented in such a way that each recursive call to a function can reuse the same *stack frame* as the previous call.  Unlike non-tail-recursive functions, which can quickly run out of stack space, tail-recursive functions only require a small constant amount of stack space to run.

The following alternate implementation of `listLength`, `listLengthAcc`, is tail-recursive.  It uses an extra *accumulator* argument to accumulate the running total, so that there's no need to do addition outside of the recursive call.

```haskell
listLengthAcc :: [a] -> Int -> Int
listLengthAcc []     n = n
listLengthAcc (_:xs) n = listLengthAcc xs (n+1)
```

`listLengthAcc` takes an extra accumulator argument, so it has a different type than `listLength`.  We'd rather it have exactly the same type as `listLength`, so that it can be a drop-in replacement for `listLength`.  We can accomplish this in various ways.  For instance, we could call a separate helper function:


```haskell
listLengthAcc' :: [a] -> Int
listLengthAcc' x = listLengthAccHelper x 0

listLengthAccHelper :: [a] -> Int -> Int
listLengthAccHelper []     n = n
listLengthAccHelper (_:xs) n = listLengthAccHelper xs (n+1)
```

We could also define the helper function within a `where` clause attached to the function definition:

```haskell
listLengthAcc'' :: [a] -> Int
listLengthAcc'' xs = helper xs 0
  where helper :: [a] -> Int -> Int
        helper []     n = n
        helper (_:xs) n = helper xs (n+1)
```

For this assignment, you are welcome to define top-level helper functions or use `where` clauses, whichever you prefer.

### Problem 1(a): Tail-recursively looking up a value in a list (15 points)

For this problem, you will implement a tail-recursive `assoc` function with the following signature:

```haskell
assoc :: Int -> String -> [(String, Int)] -> Int
```

`assoc` takes a default value `def` of type `Int`, a string `key` of type `String`, and a list `kvs` of *key-value pairs* of type `(String, Int)`.  It searches the list for the first key-value pair whose key matches the provided `key`, and returns the value associated with that key, which is of type `Int`.  If there is no match in the list for `key`, then `assoc` returns the default value, `def`.

Here are two example calls to `assoc`:

```haskell
ghci> assoc 0 "owen" [("cormac",85), ("owen",23), ("lindsey",44)]
23

ghci> assoc 0 "pikachu" [("cormac",85), ("owen",23), ("lindsey",44)] -- "pikachu" doesn't match any entry in the list
0
```

Without using any built-in functions, write a *tail-recursive* implementation of `assoc`.

<details>
  <summary>Hint</summary>

  What are the two things that `kvs` might be?  Write one equation to handle each case.
</details>

<details>
  <summary>Hint</summary>

  You shouldn't need a helper function or a `where` clause to write `assoc` tail-recursively.
</details>

### Problem 1(b): Tail-recursively reversing a list (15 points)

For assignment 1, you implemented a function `listReverse :: [a] -> [a]` that reverses a list.  However, your implementation was not necessarily tail-recursive.  For this problem, you will implement a function `listReverseTR :: [a] -> [a]` that has the same type as `listReverse`, but is tail-recursive.  Feel free to define helper functions or use a `where` clause in your definition of `listReverseTR`.

This function should have the following example behavior:

```haskell
ghci> listReverseTR [1, 2, 3, 4]
[4, 3, 2, 1]

ghci> listReverseTR ["i", "want", "to", "ride", "my", "bicycle"]
["bicycle", "my", "ride", "to", "want", "i"]

ghci> listReverseTR []
[]
```

<details>
  <summary>Hint</summary>

  You don't need to use `(++)` (the list append function) to implement `listReverseTR`.
</details>

### Problem 1(c): Tail-recursively doubling with skips (15 points)

For assignment 1, you implemented a function `doubleEveryOther :: [Integer] -> [Integer]` that takes a list of integers and returns the same list of integers, but with every second element doubled.  However, your implementation was not necessarily tail-recursive.  For this problem, you will implement a function `doubleEveryOtherTR :: [Integer] -> [Integer]` that has the same type as `doubleEveryOther`, but is tail-recursive.  Feel free to define helper functions or use a `where` clause in your definition of `doubleEveryOtherTR`.

This function should have the following example behavior:

```haskell
ghci> doubleEveryOtherTR [8,7,6,5]
[8,14,6,10]

ghci> doubleEveryOtherTR [1,2,3]
[1,4,3]
```

### Problem 1(d): Tail-recursively summing over a list (10 points)

For assignment 1, you implemented a function `sumList :: [Integer] -> Integer` that takes a list of integers and adds them up to produce a single sum.  However, your implementation was not necessarily tail-recursive.  For this problem, you will implement a function `sumListTR :: [Integer] -> [Integer]` that has the same type as `sumList`, but is tail-recursive.  Feel free to define helper functions or use a `where` clause in your definition of `sumListTR`.

This function should have the following example behavior:

```haskell
ghci> sumListTR [1, 2, 3, 4]
10

ghci> sumListTR [1, -2, 3, 5]
7

ghci> sumListTR [1, 3, 5, 7, 9, 11]
36
```

## Part 2: Random Art

By the end of this assignment, you'll be able to produce randomly generated algorithmic art, like this:

**Color Images**

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/color1.jpg)

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/color2.jpg)

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/color3.jpg)

**Grayscale Images**

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/art_g_sample.jpg)

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/gray2.jpg)

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/gray3.jpg)

To do so, we will:

* Define a *syntax* for arithmetic expressions.
* Design a Haskell datatype whose values correspond to those expressions.
* Write a small *interpreter* to evaluate the expressions, thereby giving a *semantics* to our syntax.  At this point, we will have implemented a tiny, special-purpose programming language.
* Write a small *program synthesizer* that randomly generates programs in our tiny programming language and plots them, thus
producing random psychedelic art.

Our first step in generating random art will be to define a *syntax* of expressions for our tiny language.

An expression will be used to determine what color should appear in the final image at a given (`x`, `y`)-coordinate.  An expression can therefore be thought of as a function over the arguments `x` and `y`.

Here is the complete grammar of expressions:

```
e ::= x
    | y
    | sin(pi*e)      -- the "sinpi" function
    | cos(pi*e)      -- the "cospi" function
    | ((e+e)/2)      -- average the value of two expressions
    | e*e            -- multiply two expressions
    | (e<e?e:e)      -- conditional: compare the values of two expressions and take one of two branches
```

For instance, here is an example expression:

```
sin(pi*((x+y)/2))
```

This expression represents a function that takes `x` and `y`, averages them together, then returns the ["sinpi"](https://en.wikipedia.org/wiki/Sine_and_cosine#Turns_based_implementations) of the resulting value. (For this assignment, you'll use Haskell's built-in `pi` constant.)

Here's a slightly more complicated expression that contains a conditional:

```
(x<y?sin(pi*x):cos(pi*y))
```
This expression represents a function that takes `x` and `y` and compares them.  If the value of `x` is less than the value of `y`, the function returns the "sinpi" of `x`, that is, `sin(pi*x)`; otherwise, it returns the "cospi" of `y`, that is, `cos(pi*y)`.

If the arguments `x` and `y` are in the range [-1.0,1.0], all expressions written using the above grammar are guaranteed to evaluate to a value in the range [-1.0,1.0].

However, the above arithmetic expressions are just *strings*, which are very hard to compute with!  Instead of working with strings, we'll define the following *recursive Haskell datatype*, named `Expr`, for representing our arithmetic expressions.  Each of the *constructors* of `Expr` represents one of the alternatives allowed by our syntax above.

```haskell
data Expr
  = VarX
  | VarY
  | Sine    Expr
  | Cosine  Expr
  | Average Expr Expr
  | Times   Expr Expr
  | Thresh  Expr Expr Expr Expr
```

Expressions of type `Expr` are *abstract syntax trees* of expressions in our grammar.  For example, the abstract syntax tree of our first example expression above, `sin(pi*((x+y)/2))`, is:

```haskell
Sine (Average VarX VarY)
```

And the abstract syntax tree of our second example expression, `(x<y?sin(pi*x):cos(pi*y))`, is:

```haskell
Thresh VarX VarY (Sine VarX) (Cosine VarY)
```

These abstract syntax trees, or *ASTs* for short, will enable us to write an interpreter for arithmetic expressions.  However, ASTs can be rather verbose and ugly.  (Most people would rather read `x*y` than `Times VarX VarY`!)  Therefore, your first task for this assignment will be to write a *pretty-printer* for `Expr` values that will turn them back into strings.  (A pretty-printer is the opposite of a *parser*: a parser turns strings into ASTs, while a pretty-printer turns ASTs into strings. Thankfully, pretty-printing is usually easier than parsing.)

### Problem 2(a): Pretty-printing arithmetic expressions (15 points)

For this problem you will write a function

```haskell
exprToString :: Expr -> String
```

that takes an argument of type `Expr` and pretty-prints it, turning it into a `String`. Once you have implemented
the function, you should get the following behavior:

```haskell
ghci> exprToString sampleExpr0
"sin(pi*((x+y)/2))"

ghci> exprToString sampleExpr1
"(x<y?x:sin(pi*x)*cos(pi*((x+y)/2)))"

ghci> exprToString sampleExpr2
"(x<y?sin(pi*x):cos(pi*y))"
```

where `sampleExpr0`, `sampleExpr1`, and `sampleExpr2` are defined as follows:

```haskell
sampleExpr0 :: Expr
sampleExpr0 = Sine (Average VarX VarY)

sampleExpr1 :: Expr
sampleExpr1 = Thresh VarX VarY
                VarX
                (Times (Sine VarX) (Cosine (Average VarX VarY)))

sampleExpr2 :: Expr
sampleExpr2 = Thresh VarX VarY (Sine VarX) (Cosine VarY)
```

In the strings you print, take care that the parentheses match what's shown in the grammar of expressions above.

<details>
  <summary>Hint</summary>

  A sensible way to implement `exprToString` is by writing one equation to handle each of the seven `Expr` constructors.
</details>

<details>
  <summary>Hint</summary>

  Because `Expr` is a recursive data type, `exprToString` will be a recursive function.  (But it doesn't have to be tail-recursive!)
</details>

### Problem 2(b): Evaluating arithmetic expressions (15 points)

Our next step will be to write an *interpreter* for `Expr`s.  We already have a syntax for our little language, and by writing an interpreter we will give a *semantics* to our syntax.  That means that, after doing this problem, you will have implemented a (tiny, special-purpose) programming language!

For this problem, you will implement a function

```haskell
eval :: Double -> Double -> Expr -> Double
```

such that `eval x y e` returns the result of evaluating
the expression `e` at the point `(x, y)`, where `e` is represented as an `Expr`.
In other words, `eval x y e` returns the value of `e` when `VarX` has the value `x` and `VarY` has the value `y`.
`eval` should always return a value within the range [-1.0,1.0].

* You should use library functions like `sin` and `cos` to implement `eval`, as well as arithmetic operations like `+`, `*`, and `/`.

* Recall that `Sine VarX` corresponds to the expression `sin(pi*x)` and `Cos VarX` corresponds to the expression `cos(pi*x)`.

Once you have implemented `eval`, you should get the following behavior (recall that you can run `stack ghci` to get to a GHCi prompt):

```haskell
ghci> eval  0.5 (-0.5) sampleExpr0
0.0

ghci> eval  0.3 0.3    sampleExpr0
0.8090169943749475

ghci> eval  0.5 0.2    sampleExpr2
0.8090169943749475
```

where `sampleExpr0` and `sampleExpr2` are defined as above.  (You might get a number that's a *tiny* bit (say, 0.0000000000002) off from these; if so, don't worry about it.)

Once `eval` is implemented, if you run `stack ghci` and then run

```haskell
ghci> emitGray "sample.png" 150 sampleExpr3
```

at the GHCi prompt,
you should get a file `img/sample.png` in
your working directory. If your implementation of `eval` is correct, your image will look like this:

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/art_g_sample.jpg)

A message `Assert failure...` is an
indication that your `eval` is returning a value
outside the valid range of [-1.0,1.0].

<details>
  <summary>Hint</summary>

  One sensible way to implement `eval` is by writing one equation to handle each of the seven `Expr` constructors.
</details>

<details>
  <summary>Hint</summary>

  Because `Expr` is a recursive data type, `eval` will be a recursive function.  (But, like `exprToString`, it doesn't have to be tail-recursive!)
</details>

### Problem 2(c): Synthesizing random arithmetic expressions (20 points)

Now that we know how to evaluate `Expr`s, we will move on to *synthesizing* them.  Our goal will be to generate interesting random expressions that can be used to generate cool-looking images.

We have provided the following skeleton function:

```haskell
build :: Int -> Expr
build 0
  | r < 5     = VarX
  | otherwise = VarY
  where
    r         = rand 10
build d       = error "TBD:build"
```

The `build` function takes an argument `d` of type `Int`, which represents the *nesting depth* of the expression we wish to generate.  If the maximum depth is `0`, then `build` will randomly return either `VarX` or `VarY`, depending on the result of a coin flip, implemented using a call to the `rand` function in the provided skeleton code.

An expression of depth `d` is any expression for which all subexpressions have depth of at most `d-1`:

* The expressions `VarX` and `VarY` both have depth 0.
* The depth of the expression `Sine e` is 1 + the depth of `e`.
* The depth of the expression `Cosine e` is 1 + the depth of `e`.
* The depth of the expression `Average e1 e2` is 1 + the maximum of the depths of `e1` and `e2`.
* The depth of the expression `Times e1 e2` is 1 + the maximum of the depths of `e1` and `e2`.
* The depth of the expression `Thresh e1 e2 e3 e4` is 1 + the maximum of the depths of `e1`, `e2`, `e3`, and `e4`.

For example:

* the expression `Sine VarX` has depth 1.
* the expression `Sine (Average VarX VarY)` has depth 2.
* the expression `Average (Sine VarX) VarY` has depth 2.
* the expression `Thresh VarX VarY (Average VarX VarY) (Times VarX (Sine VarY))` has depth 3.

A random expression of depth `d` can be built by randomly choosing an `Expr` constructor and calling it with sub-expressions of depth `d-1`.

Your job will be to implement the rest of the `build` function, for cases where the provided depth argument is greater than 0.  Use the seven `Expr` constructors to create interesting results, and make recursive calls to `build` with a smaller depth argument.


- A call to `rand n` will return a random number between 0 and `n-1`.
  You can use this function to randomly select operators when
  composing subexpressions to build up larger expressions.
  For example, in the above, at depth `0` we generate the expressions  
  `VarX` and `VarY` with equal probability.

- `depth` is the maximum nesting depth; a random expression of depth `d` is
  built by randomly composing  sub-expressions of depth `d-1` and the
  only expressions of depth `0` are `VarX` and `VarY`.

Once `build` is implemented, you can generate random art using the provided functions `emitRandomGray` and `emitRandomColor`, which have the following signatures:

```haskell
emitRandomGray  :: Int -> (Int, Int) -> IO ()
emitRandomColor :: Int -> (Int, Int) -> IO ()
```

(The `IO ()` return type means that `emitRandomGray` and `emitRandomColor` are functions that perform an `IO` side effect: in particular, they generate a file containing your random art image!)

For example, running

```haskell
ghci> emitRandomGray 150 (3, 12)
```

will generate a gray image `img/gray_150_3_12.png` by:
randomly generating an `Expr` with maximum nesting depth of `3`, using the **seed** value of `12`.

Re-running the code with the same parameters will yield
the same image. (But different `seed` values will yield
different images!)

A grayscale image (generated by `emitRandomGray`) is built by mapping out a single
randomly generated expression over the plane.
The color image (generated by `emitRandomColor`) is built
by generating three `Expr`s, one for each of the red, blue, and green values of each pixel.

Play around with how you generate the expressions, using the
tips below.

- Depths of 8-12 produce interesting pictures, but play around!
- In your implementation of `build`, make sure your expressions don't get "cut off" early with `VarX`, `VarY` as small expressions give simple pictures.
- In your implementation of `build`, you can bias the generation towards more interesting operators.

Save the parameters (the depth and the seeds)
for your favorite three color images in the bodies of
`c1`, `c2`, and `c3` respectively, and for your favorite three gray
images in `g1`, `g2`, and `g3` respectively.

### Problem 2(d): Designing an extended language of arithmetic expressions (just for fun and practice; no points)

For the final part of this assignment, you'll go from being a language implementer to being a language *designer*.  In particular, you'll extend our language of arithmetic expressions by adding new operators to the language.

To do this, you'll need to add new constructors to the `Expr` datatype.  You'll also need to modify all of the functions you've implemented that operate on `Expr`s: `exprToString`, `eval`, and `build`.

Your new operators must return
values in the range [-1.0,1.0] if their arguments (i.e., `VarX` and `VarY`)
are in that range.

Make sure that the operators you add can accept all inputs in the range [-1.0,1.0].
This includes negative numbers and zero. Remember, operations like square root
and division will fail for certain inputs.

You can include images generated with your new operators
when choosing your favorite images for part (c) of the assignment.