# Assignment 2: Tail Recursion and Random Art (160 points)

The objective of this assignment is for you to improve your understanding of recursion and recursive datatypes, which are key for understanding how programming languages are implemented.

In the first part of the assignment, you'll get practice with tail recursion.

In the second part of the assignment, you'll define a (recursive, of course!) type for **expressions** in a small, special-purpose programming language. Then you'll implement an **interpreter** for those expressions, which will ultimately produce a random psychedelic image!

## Environment and Setup

To complete this assignment, you will need the following tools installed. You can either install these on your own system, or use the [CSE 114A Dev Container](https://github.com/UCSC-CSE-114A/cs114a-devcontainer), which has everything you need preinstalled.

* Haskell's [Stack](https://docs.haskellstack.org/en/stable/) toolchain
    - The Stack website has specific instructions for each operating system (e.g. Windows, MacOS).
* The UCSC [autograder](https://github.com/edulinq/autograder-py) command-line interface
    - This can be installed using `python3 -m pip install autograder-py`.
    - You will need to have Python installed on your system to use the autograder client.

Next, you need to configure the autograder client (so that it knows who you are!). This config file contains your credentials, so `config.json` should **not** be committed to your Git repository. (This is especially important for group assignments!)

1. Copy the provided `config.example.json` file into a new `config.json` file.
    - **WARNING:** Do not use a config file from any other source! If you use a different assignment's config, you may inadvertently submit to the wrong assignment, potentially losing points across *both* assignments.
2. Replace the "user" field in `config.json` with your UCSC student emial.
3. Replace the "pass" field in `config.json` with the special autograder password you should have received at the start of the course.
    - **WARNING:** This is *not* the same as your UCSC Blue or Gold password -- that's the wrong password!
    - If you haven't received an email with an autograder password, contact course staff.

You can use the command `python3 -m autograder.cli.submission.peek` to check whether your configuration is correct. If you haven't submitted to this assignment yet, you should see the following output:

```
No past submission found for this assignment.
```

If you see something else, you may be submitting to the wrong assignment -- double-check the steps above to make sure you haven't copied a configuration from the wrong location!


## Submission Instructions

When you are ready to submit your solutions to the autograder, follow these instructions step-by-step:

1. You **must** create a file `INTEGRITY.md` at the top level of your assignment repository in which you give credit to all sources you used while working on the assignment. Thorough citation is the way to avoid running afoul of accusations of misconduct.
    - So that you have an idea of the level of detail that is expected, there is an [example `INTEGRITY.md` file](https://ucsc-cse-114a.github.io/spring24/static_files/INTEGRITY.example.md) that you can reference.
    - If you didn't reference any external sources, just say so in `INTEGRITY.md`.
2. Commit your changes and push your Git repository. (You should be doing this regularly anyway!)
3. Submit your solutions using the autograder client:
    ```shell
    python3 -m autograder.cli.submission.submit INTEGRITY.md src/TailRecursion.hs src/RandomArt.hs
    ```
    This command will submit your code for evaluation and print out the autograding results.

You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has several other commands that you might find useful.
* To see the results of your last submission, use `python3 -m autograder.cli.submission.peek`.
* To see the results of all of your previous submissions, use `python3 -m autograder.cli.submission.history`.

The [autograder client documentation](https://github.com/edulinq/autograder-py/blob/main/README.md#commands-for-students) has a fuller list of commands and their uses.

If you cannot get your implementation of a function to compile by the time you submit your solutions, leave the broken function defined as `error ...`, with your partial solution enclosed below as a comment. Since all of your solutions are are compiled together, a compile-time error with one solution would prevent **all** of them from being graded!


## Solving the Problems

In this assignment, you will edit the [src/TailRecursion.hs](../blob/main/src/TailRecursion.hs) and
   [src/RandomArt.hs](../blob/main/src/RandomArt.hs) files. These files contain a set of functions with bodies that simply throw an error (`error "TBD: "`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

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

As you complete each problem, you should run `stack test` to check for various possible issues with your solution. If any tests fail, you will not get full credit. Conversely, you should assume that the autograder may run some additional tests that are not included with the assignment; so having a clean `stack test` does not necessarily mean that your assignment will get full points. You should only trust the numbers reported by the autograder when you [submit your assignment](https://github.com/UCSC-CSE-114A/01-haskell/wiki/README/_edit#submission-instructions).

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

When executed, non-tail-recursive functions can quickly run out of stack space.  If we call `listLength` on a particularly long list, it will quickly run out of space.  For instance, if we use Haskell's `replicate` function to create a list of 100 million `5`s and then call `listLength` on it, we may overflow the stack.

Under the hood, tail-recursive functions can be efficiently implemented in such a way that each recursive call to a function can reuse the same *stack frame* as the previous call.  Unlike non-tail-recursive functions, which can quickly run out of stack space, tail-recursive functions only require a small constant amount of stack space to run.

The following alternate implementation of `listLength`, `listLengthAcc`, is tail-recursive.  It uses an extra *accumulator* argument to accumulate the running total, so that there's no need to do addition outside of the recursive call.

```haskell
listLengthAcc :: [a] -> Int -> Int
listLengthAcc []     n = n
listLengthAcc (_:xs) n = listLengthAcc xs (n+1)
```

`listLengthAcc` takes an extra accumulator argument, so it has a different type than `listLength`.  We'd rather it have exactly the same type as `listLength`, so that it can be a drop-in replacement for `listLength`.  We can accomplish this in various ways.  For instance, we could have `listLengthAcc` call a helper function:


```haskell
listLengthAcc :: [a] -> Int
listLengthAcc x = listLengthAccHelper x 0

listLengthAccHelper :: [a] -> Int -> Int
listLengthAccHelper []     n = n
listLengthAccHelper (_:xs) n = listLengthAccHelper xs (n+1)
```

We could also define the helper function within a `where` clause attached to the `listLengthAcc` function:

```haskell
listLengthAcc' :: [a] -> Int
listLengthAcc' xs = helper xs 0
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
ghci> assoc 0 "william" [("ranjit", 85), ("william",23), ("moose",44)])
23

ghci> assoc 0 "bob" [("ranjit",85), ("william",23), ("moose",44)] -- "bob" doesn't match any entry in the list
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

By the end of this assignment, you should be able to produce
pictures of the kind shown below. To do so, we shall devise a
grammar for a certain class of expressions, design a Haskell
datatype whose values correspond to such expressions, write
code to evaluate the expressions, and then write a function
that randomly generates such expressions and plots them, thus
producing random psychedelic art.

**Color Images**

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/color1.jpg) ![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/color2.jpg) ![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/color3.jpg)

**Gray Scale Images**

![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/art_g_sample.jpg) ![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/gray2.jpg) ![](https://github.com/UCSC-CSE-114A/02-random-art/raw/main/img/gray3.jpg)


### Problem 2(a) 15 points

The expressions described by the grammar:

```
e ::= x
    | y
    | sin (pi*e)
    | cos (pi*e)
    | ((e + e)/2)
    | e * e
    | (e<e ? e : e)
```

where pi stands for the constant 3.142, all functions over the variables
x,y, which are guaranteed to produce a value in the range [-1,1] when x and
y are in that range. We can represent expressions of this grammar
using values of the following datatype:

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

First, write a function

```haskell
exprToString :: Expr -> String
```

to enable the printing of expressions. Once you have implemented
the function, you should get the following behavior:

```haskell
ghci> exprToString sampleExpr0
"sin(pi*((x+y)/2))"

ghci> exprToString sampleExpr1
"(x<y?x:sin(pi*x)*cos(pi*((x+y)/2)))"

ghci> exprToString sampleExpr2
"(x<y?sin(pi*x):cos(pi*y))"
```


### Problem 2(b) 15 points

Next, write a function

```haskell
eval :: Double -> Double -> Expr -> Double
```

such that `eval x y e` returns the result of evaluating
the expression `e` at the point `(x, y)` that is, evaluating
the result of `e` when `VarX` has the value `x` and `VarY` has
the value `y`.

* You should use library functions like,
 `sin`, and `cos` to build your evaluator.

* Recall that `Sine VarX` corresponds to
  the expression `sin(pi*x)`

Once you have implemented the function,
you should get the following behavior:

```haskell
ghci> eval  0.5 (-0.5) sampleExpr0
0.0

ghci> eval  0.3 0.3    sampleExpr0
0.8090169943749475

ghci> eval  0.5 0.2    sampleExpr2
0.8090169943749475
```

If you execute

```haskell
ghci> emitGray "sample.png" 150 sampleExpr3
```
(or just run `make` if your `ghci` is not working)
you should get a file `img/sample.png` in
your working directory. To receive full
credit, this image must look like the
leftmost grayscale image displayed above.
Note that this requires your `eval` to
work correctly. A message `Assert failure...` is an
indication that your `eval` is returning a value
outside the valid range `[-1.0,1.0]`.


### Problem 2(c) 20 points

Next, consider the skeleton function:

```haskell
build :: Int -> Expr
build 0
  | r < 5     = VarX
  | otherwise = VarY
  where
    r         = rand 10
build d       = error "TBD:build"
```

Change and extend the function to generate interesting expressions `Expr`.

- A call to `rand n` will return a random number between (0..n-1)
  Use this function to randomly select operators when
  composing subexpressions to build up larger expressions.
  For example, in the above, at depth `0` we generate the expressions  
  `VarX` and `VarY` with equal probability.

- `depth` is the maximum nesting depth; a random expression of depth `d` is
  built by randomly composing  sub-expressions of depth `d-1` and the
  only expressions of depth `0` are `VarX` and `VarY`.

With this in place you can generate random art using the functions

```haskell
emitRandomGray  :: Int -> (Int, Int) -> IO ()
emitRandomColor :: Int -> (Int, Int) -> IO ()
```

For example, running

```haskell
ghci> emitRandomGray 150 (3, 12)
```

will generate a gray image `img/grag_150_3_12.png` by:
randomly generating an `Expr`  

1. Whose  `depth` is equal to `3`,
2. Using the **seed** value of `12`.

Re-running the code with the same parameters will yield
the same image. (But different `seed` values will yield
different images).

The gray scale image, is built by mapping out a single
randomly generated expression over the plane.
The color image (generated by `emitRandomColor`) is built
by generating three `Expr` for the Red, Green and Blue
intensities of each pixel.

Play around with how you generate the expressions, using the
tips below.

- Depths of 8-12 produce interesting pictures, but play around!
- Make sure your expressions don't get *cut-off* early with
  `VarX`, `VarY` as small expressions give simple pictures.
- Play around to bias the generation towards more interesting operators.

Save the parameters (i.e. the depth and the seeds)
for your favorite three color images in the bodies of
`c1`, `c2`, `c3` respectively, and favorite three gray
images in `g1`, `g2` , `g3`.


### Problem 2(d) 20 points

Finally, add **two** new operators to the grammar, i.e. to the
datatype, by introducing two new datatype constructors, and adding the
corresponding cases to `exprToString`, `eval`, and `build`.
The only requirements are that the operators must return
values in the range `[-1.0,1.0]` if their arguments (i.e. `VarX` and `VarY`)
are in that range, and that one of the operators take **three**
arguments, i.e. one of the datatype constructors is of the form:
`Ctor Expr Expr Expr`

Make sure that the operators you add can accept all inputs in `[-1.0,1.0]`.
This includes negative numbers and zero. Remember, operations like square root
and division will fail for certain inputs.

You can include images generated with these new operators
when choosing your favorite images for part (c).