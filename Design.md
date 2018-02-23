# Fundamentals

The entire point of Bear is to join imperative and functional programming under a single toolchain, utilizing the strengths of both.

### Problem
It's no secret that pure functional languages like Haskell have significant advantages over languages like C in their ability to be correct, easily tested, easily refactored, and flexible. However the pain begins when things start involving IO and more complicated error handling. In Haskell we introduce the Monad, and it becomes the ruler of all things. While the Monad is a nice abstraction, it seems insufficiently able to tackle the problems at hand. An as example, when things get tougher, we end up using composition of Monads called Monad Transformers to enable the mixing of Monadic abstractions, but this is painful. It seems that the pure functional side of Haskell (including the monad, for some subset of problems) is a great solution to general programming but starts to fall apart when we get to a certain part of programming, namely IO.

### Solution Proposal
The solution then may be that we use the best tool for the best job. Imperative programming will form the shell of a Bear program. This imperative shell (henceforth referred to as: the shell) is used to invoke functions and other unknown code that has side-effects or cause otherwise unquantifiable errors. The imperative shell begins the program, and uses the functionally pure core (henceforth referred to as: the core) as a library. There are ways to message pass easily across this boundary to allow the functional piece to request data from the shell, or for the shell to invoke pieces of the core. For the most part they will share types, a standard library, but each file will be shell or core, but never both.

Using examples from languages that exist as an odd pseudocode, it may look like this:

```go
// Shell code: main.shell.bear
// Deals with IO, error handling, wrapping the much more easily tested
// and expressed reverse function.
func main() {
  var lines []string
  scanner := bufio.NewScanner(os.Stdin)
  for scanner.Scan() {
    lines = append(lines, scanner.Text())
  }

  if err := scanner.Err(); err != nil {
    fmt.Println("error occured while reading:", err)
  }
	
  core.reverse(lines) // implicitly referenceable, refers to the core files of the current package/module

  fmt.Println(lines)
}
```

```haskell
-- The core of the program: main.core.bear
-- Note that this could be implemented as: foldl (flip (:)) [], but I wanted to keep it simpler for readers
reverse : [a] -> [a]
reverse [] = []
reverse xs =
  reverse' [] xs
  where reverse' app []     = app
        reverse' app (x:xs) = x:app
```

# Design Principles

* Bear must be type safe.
* Bear must not have the concept of null.
* Bear must not be able to have data races.
* Bear must not be able to deadlock.
* Bear must emit native code.
* Bear must be able to interface easily with C.
* Bear must not have runtime exceptions.

# Philosophy

This is a direct copy of: [Pony's Philosophy](https://www.ponylang.org/discover/#what-is-pony), it also notes that it is neither “the-right-thing” nor “worse-is-better” but that it is “get-stuff-done”.

### Correctness
Incorrectness is simply not allowed. It’s pointless to try to get stuff done if you can’t guarantee the result is correct.

### Performance
Runtime speed is more important than everything except correctness. If performance must be sacrificed for correctness, try to come up with a new way to do things. The faster the program can get stuff done, the better. This is more important than anything except a correct result.

### Simplicity
Simplicity can be sacrificed for performance. It is more important for the interface to be simple than the implementation. The faster the programmer can get stuff done, the better. It’s ok to make things a bit harder on the programmer to improve performance, but it’s more important to make things easier on the programmer than it is to make things easier on the language/runtime.

### Consistency
Consistency can be sacrificed for simplicity or performance. Don’t let excessive consistency get in the way of getting stuff done.

### Completeness
It’s nice to cover as many things as possible, but completeness can be sacrificed for anything else. It’s better to get some stuff done now than wait until everything can get done later.

The “get-stuff-done” approach has the same attitude towards correctness and simplicity as “the-right-thing”, but the same attitude towards consistency and completeness as “worse-is-better”. It also adds performance as a new principle, treating it as the second most important thing (after correctness).