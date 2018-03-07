The iconic "Hello, World!" program can be written very easily in Trinity.  Since Trinity does not have a `main` method or other specified entry point, you only need one line of code and one method call:
```
println('Hello, world!')
```

This `println` method call is a shortcut for `Kernel.println()`, so writing out all shortcuts, the program would look like this:
```
Kernel.println('Hello, World!')
```

**Try for yourself!**  Run `trinity -ish` in the terminal to access the interactive shell.