The only recognized types in TurboLisp are atoms and lists, but the runtime will classify some atoms based on their content for builtin functions.

The only number types are floats and ints. A float is defined as one or more decimal digits (0-9), a dot (.), and then one or more decimal digits. An integer is one or more decimal digits.

Numbers may be promoted by all arithmetic builtins. The promotion rules are simple: If any argument is a float, all args are treated as floats. Otherwise, all args are treated as integers. All arithmetic builtins yield an atom which is the same number type as its arguments after promotion (ie, `(+ 0.0 0)` will yield `0.0`, not `0`).

The following functions are builtins to the TurboLisp runtime:

## Definitions:

All definition functions will overwrite existing definitions of the name (and arity if applicable).

### `'def'/2`
Defines a global value with the first argument as the name and the second arg as the value. Requires an atom as the first arg.

Examples:
```
; Define a variable named 'foo' to equal the atom 3
(def foo 3)

; Define a variable named 'baz' to equal the atom 7 (as foo + 4)
(def baz (+ 4 foo))
```

### `'let'/2`
Defines a local value with the first argument as the name and the second arg as the value. Requires an atom as the first arg. If this is used as in a top level expression, it operates identically to 'def'/2.

### `'fn'/3`
Defines a function. The first arg must be an atom giving the function name. The second arg must be ... indicating a variadic function, or a list of atoms giving the argument names and indicating the arity. The third argument must be a list, which is used as the function body.

Examples:
```
; Define a function which doubles any number input
(fn double (x) (* x 2))

(double 5.1) ; Yields "10.2"
(double 16) ; Yields "32"

; Define a function which yields a list of its arguments (... is present as a list in the body of variadic functions)
(fn args (...) (...))

(args 1 2 3 a b c) ; Yields "(1 2 3 a b c)"
(args (+ 1 2) 3 a b c) ; Yields "(3 3 a b c)"
```

## Arithmetic:

All arithmetic operators require two atoms as arguments.

### `'+'/2`
Adds two args, yielding an atom of the result.

### `'-'/2`
Subtracts the second arg from the first, yielding an atom of the result.

### `'*'/2`
Multiplies two args, yielding an atom of the result.

### `'/'/2`
Divides the first arg from the first, yielding an atom of the result.

## Control:

All control functions except '='/4 and '!'/4 require two atoms as args. '='/4 and '!'/4 allow any values as args.

### `'='/4`
If the first two args are equal, yields the third arg. Otherwise, yields the fourth arg.

### `'!'/4`
If the first two args are not equal, yields the third arg. Otherwise, yields the fourth arg.

### `'<'/4`
If the first arg is less than the second arg, yields the third arg. Otherwise, yields the fourth arg.

### `'>'/4`
If the first arg is greater than the second arg, yields the third arg. Otherwise, yields the fourth arg.

### `'<='/4`
If the first arg is less than or equal to the second arg, yields the third arg. Otherwise, yields the fourth arg.

### `'>='/4`
If the first arg is greater than or equal to the second arg, yields the third arg. Otherwise, yields the fourth arg.

## Escaping:

Escaping functions allow any values as args.

### `'.'*`
Escapes all args, yielding exactly the remaining list as written. This prevents any reduction in the args.

Usage:
```
; A list not using the . escape
(1 (+ 1 1) 3) ; Yields "(1 2 3)"

; Using the . escape
(. 1 (+ 1 1) 3) ; Yields "(1 (+ 1 1) 3)"
```
