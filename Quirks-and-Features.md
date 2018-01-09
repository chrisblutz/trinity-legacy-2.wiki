## Contents
- [Monkey-Patching](#monkey-patching)
  - [Monkey-Patching in the Standard Library](#monkey-patching-in-the-standard-library)

## Monkey-Patching
...

### Monkey-Patching in the Standard Library
Monkey-patching also allows for ease-of-use features in Trinity's standard library.  For instance, if you `require 'Math'`, you gain access to `Math`'s `abs(x)` method.  However, `Math` also monkey-patches `Numeric`, which is extended by all numeric types, to have certain methods as well, including an `abs()` method.

For instance,
```
-10.abs()
```
performs the same action as (and is arguably more legible than)
```
Math.abs(-10)
```