## Contents
- [Monkey-Patching](#monkey-patching)
  - [Possible Uses of Monkey-Patching](#possible-uses-of-monkey-patching)
  - [Monkey-Patching in the Standard Library](#monkey-patching-in-the-standard-library)

## Monkey-Patching
Monkey-patching is the ability to modify software on a local system.  Trinity supports monkey-patching on methods and fields.  To monkey-patch either, re-declare the container class (and all of its parent modules/classes), and declare the method.  Monkey-patching can be used to either add an entirely new field or method to a class or to edit/change an existing field or method.

For instance, the following code will both add a new `toCamelCase()` method to `String` and edit the existing `toUpperCase()` method.
```
module Trinity
    class String
        def toCamelCase
            # This is an entirely new method
            # ...
        end
        
        def toUpperCase
            # This is an override of an existing method
            # ...
        end
    end
end
```

### Possible Uses of Monkey-Patching
Monkey-patching is useful in several scenarios.

Let's say you want to access a method from any point in your library without `using` a module or calling a class name.  Monkey-patching `Kernel` will give your program this functionality:
```
class SomeClass
    def static someMethod
        # ...
    end
end

module Trinity
    class Kernel
        def static someMethod
            SomeClass.someMethod()
        end
    end
end

# Then, from anywhere in your code, you can call
someMethod()
```

### Monkey-Patching in the Standard Library
Monkey-patching also allows for ease-of-use features in Trinity's standard library.  For instance, if you `require 'Math'`, you gain access to `Math`'s `abs(x)` method.  However, `Math` also monkey-patches `Numeric`, which is extended by all numeric types, to have an `abs()` method as well.

For instance,
```
-10.abs()
```
performs the same action as (and is arguably more legible than)
```
Math.abs(-10)
```