### GADTs

### Applicative

### Monadic

### Failure

Here, we consider basic failure/abort for our primitives. Observations:

```.haskell
C :: R (() + F)
P :: R (A + F)
send :: R (a + F) -> R (A + F)
```

 * If a procedure fails, it can not return its result.
 * In classical remote monads, commands *can* be sent async.

Does observing failure assume sync? Yes.


### Alt

```.haskell
<|> :: R a -> R a -> R a
```

Here, we consider the ability to try something else.

### Ignore

```.haskell
ignore :: R () -> R ()
```
Here, we consider the ability to *ignore* failures. We use `()` because if there was a value, this value might only be generated if there is no exception, hence no need to ignore!

### Throw

```.haskell
throw :: E -> R (a + E)
```

### Catch

```.haskell
catch :: R a -> (E -> R a) -> R a
```

### Loop

```.haskell
many :: R a -> R [a]
````

```.haskell
loop :: R () -> R ()
````

### Choice

```.haskell
ife :: R (E Bool) -> R a -> R a -> R a
````












