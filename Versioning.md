Trinity's version numbers follow the principles of [semantic versioning](https://semver.org/).
This means that its `X.Y.Z` (or `X.Y.Z-a`) version numbers are formatted as follows:

#### `X`: The Major Version

This is the major version number of the language.  It will change when functionality is introduced that breaks backwards-compatibility.<br>
*Currently, Trinity is at major version `0`.  This means that anything can change at any time, and that no part of the library or the language should be considered stable.*

#### `Y`: The Minor Version

This is the minor version number of the language.  It will change when functionality is added but *does not* break backwards-compatibility.

#### `Z`: The Patch Version

This is the patch version number of the language.  It will change when bug fixes or other patches are made that do not add or remove functionality.

#### `a`: Pre-Release Identifier *(optional)*

This is the pre-release identifier for the language, and may or may not be present.  It indicates that the software is not yet production-ready and is still in the development or testing phase.  Common pre-release identifiers include `alpha`, `beta`, and `rc` (release candidate).  Identifiers may be followed by a number to indicate a specific pre-release (i.e. `rc2` follows `rc1`).