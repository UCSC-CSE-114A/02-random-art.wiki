# Assignment 2: Random Art (160 points)

The objective of this assignment is for you to improve your understanding of recursion and recursive datatypes, which are key for understanding how programming languages are implemented.  In the first part of the assignment, you'll get practice with tail recursion.  In the second part of the assignment, you'll define a (recursive, of course!) type for **expressions** in a small, special-purpose programming language, and you'll implement an **interpreter** for those expressions, which will ultimately produce a random psychedelic image!

If you wish, this assignment may be completed by groups of two.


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

We say that a function is *tail recursive* if every recursive call is a [tail call](https://wiki.haskell.org/Tail_recursion) whose value is immediately returned by the procedure.


### Problem 1(a) 15 points

Without using any built-in functions, write a
*tail-recursive* function

```haskell
assoc :: Int -> String -> [(String, Int)] -> Int
```

such that

```haskell
assoc def key [(k1,v1), (k2,v2), (k3,v3);...])
```

searches the list for the first `i` such that `ki` = `key`.
If such a `ki` is found, then `vi` is returned.
Otherwise, if no such `ki` exists in the list,
the default value `def` is returned.

Once you have implemented the function, you
should get the following behavior:

```haskell
ghci> assoc 0 "william" [("ranjit", 85), ("william",23), ("moose",44)])
23

ghci> assoc 0 "bob" [("ranjit",85), ("william",23), ("moose",44)]
0
```


### Problem 1(b) 15 points

Use the library function `elem` to **modify the skeleton** for `removeDuplicates` to obtain a function of type

```haskell
removeDuplicates :: [Int] -> [Int]
```

such that `removeDuplicates ls` returns the list of elements of `ls` with all duplicates removed. The elements remaining in the list should have the same order as in `ls`. A duplicate would be any occurance of an element in `ls` beyond the first.

Once you have implemented the function, you
should get the following behavior:

```haskell
ghci> removeDuplicates [1,6,2,4,12,2,13,12,6,9,13]
[1,6,2,4,12,13,9]
```


### Problem 1(c) 20 points

Without using any built-in functions, write a tail-recursive function:

```haskell
wwhile :: (a -> (Bool, a)) -> a -> a
```

such that `wwhile f x` returns a value `x'` obtained from the repeated application of the input function `f`.

`f` will always take in an input and return a tuple of a boolean and a result. `wwhile` takes in such a function `f` and applies it to the given `x` returning a boolean and a result. `wwhile` then keeps applying `f` to this new result and each result after that until the boolean returned is false. In which case, the result of the last call of `f` is returned.

For example:
Given a function `f x = (x < 10, x + 2)`, `wwhile f 8` will call `f 8` which will return `(True,10)`. Since the boolean of `f 8` is true, `f 10` will be called and will return `(False,12)`. Because the boolean from `f 10` is false, `wwhile f 8` will return `12`.

Once you have implemented the function,
you should get the following behavior:

```haskell
ghci> let f x = (x < 10, x+2) in wwhile f 3
13
ghci> let f x = let xx = x * x * x in (xx < 100, xx) in wwhile f 2
512
```

You can think of this function as repeatedly performing a given operation `f` on a given value `x`
until the conditional statement in `f`, whose value is the first item in the returned tuple, is `false`.
The second item in the returned tuple is the input for the next recursive call.
Thus, the final value will be `(false, <first value for which condition is no longer true>)`.


### Problem 1(d) 20 points

Fill in the implementation of the function

```haskell
fixpointL :: (Int -> Int) -> Int -> [Int]
```
The fixpoint of a function `f` is a point at which `f(x) = x`.
The expression  `fixpointL f x` should return the list  
`[x_0, x_1, x_2, x_3, ... , x_n]` where

* `x = x_0`
* `f x_0 = x_1, f x_1 = x_2, f x_2 = x_3, ... f x_n = x_{n+1}`
* `x_n = x_{n+1}`

When you are done, you should see the following behavior:

```haskell
>>> fixpointL collatz 1
[1]
>>> fixpointL collatz 2
[2,1]
>>> fixpointL collatz 3
[3,10,5,16,8,4,2,1]
>>> fixpointL collatz 4
[4,2,1]
>>> fixpointL collatz 5
[5,16,8,4,2,1]

>>> fixpointL g 0
[0, 1000000, 540302, 857553, 654289,
793480,701369,763959,722102,750418,
731403,744238,735604,741425,737506,
740147,738369,739567,738760,739304,
738937,739184,739018,739130,739054,
739106,739071,739094,739079,739089,
739082,739087,739083,739086,739084,
739085]
```

The last one is because `cos 0.739085` is approximately `0.739085`.

It is possible for a function to have multiple fixpoints.
This function should stop at the first one encountered.


### Problem 1(e) 20 points

Without using any built-in functions,
**modify the skeleton** for `fixpointW`
to obtain a function

```haskell
fixpointW :: (Int -> Int) -> Int -> Int
```

such that `fixpointW f x` returns
**the last element** of the list
returned by `fixpointL f x`.

Once you have implemented the
function, you should get the
following behavior:

```haskell
ghci> fixpointW collatz 1
1

ghci> fixpointW collatz 2
1

ghci> fixpointW collatz 3
1

ghci> fixpointW collatz 4
1

ghci> fixpointW collatz 5
1

ghci> fixpointW g 0
739085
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