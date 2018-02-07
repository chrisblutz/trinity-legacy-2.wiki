Natively-implemented classes, such as `Int`, `Long`, `Float`, `String`, etc. are Trinity classes that exist as wrapped Java objects.  As such, there are certain limitations to them that must be followed:

**All natively-implemented classes must:**
- **Be `final`**<br>
Extending a natively-implemented class could be problematic, as the interpreter currently checks a flag in the API to see if a class is "natively constructed."  Subclasses of natively-implemented classes will not have this flag set, and therefore no underlying value will be available in Java, which will cause errors.