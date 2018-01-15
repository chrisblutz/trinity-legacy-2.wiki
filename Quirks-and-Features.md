## Contents
- [Embedded Expressions](#embedded-expressions)
- [Monkey-Patching](#monkey-patching)
  - [Possible Uses of Monkey-Patching](#possible-uses-of-monkey-patching)
  - [Monkey-Patching in the Standard Library](#monkey-patching-in-the-standard-library)
- [Numeric Automation](#numeric-automation)

## Embedded Expressions
One of the features that Trinity borrows from Ruby is the ability to embed expressions within `String` literals.  These expressions contain snippets of Trinity code surrounded by `#{ ... }` markers, and they can only be placed in unescaped (`"`) strings (placing them in escaped strings will have no effect).

```
'#{ 10 + 10 }' # => '#{ 10 + 10}' (Escaped)
"#{ 10 + 10 }" # => '20' (Unescaped)
```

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

## Numeric Automation
Numeric types in Trinity automatically convert between each other.  If an `Int` overflows, it automatically becomes a `Long`.  If a `Long` underflows, it automatically becomes an `Int`.  If either an `Int` or a `Long` undergoes computation and becomes a floating-point value, it automatically becomes a `Float`.  If a `Float` loses its fractional component, it automatically becomes an `Int` or a `Long`.  This conversion feature allows Trinity to perform mathematical operations seamlessly, without manual conversions between types that might be found in statically-typed languages such as Java.

For example, this Java code:
```java
int a = 10;
double x = (double) a / 4; // => 2.5
```
looks like this in Trinity:
```
a = 10
x = a / 4                   # => 2.5
```

Trinity's automatic conversion also reduces confusion that might be found in the manual conversions.  For example, this Java code *does not* give the same output as this Trinity code:
```java
double x = 10 / 4; // => 2
```
```
x = 10 / 4          # => 2.5
```