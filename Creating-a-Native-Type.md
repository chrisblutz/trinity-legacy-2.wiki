Native types are useful if a type cannot be accurately represented in Trinity or if the type exists in Java and implementing it in Trinity would cost too much performance and memory (Trinity's default `Int`, `Long`, `Float`, and `String` classes are all native).

Creating one is fairly simple.  To start, declare the type class and make it `final`.  For the purposes of this tutorial, we'll call our class `NewType`.

```
class final NewType
end
```

Next, create your constructor and mark it `native`.  This will be used to actually instantiate the object.

```
class final NewType
    def native initialize(args)
end
```

*Coming soon...*