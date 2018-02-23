# Imports

Imported code is always qualified, there is no way to reference an unqualified symbol unless it is defined in the current package. Imports can be renamed.

```
import "github.com/test/check"
import "some-other-library" // automatically discards the unusable tokens
import what "is/this/test"

check.function()
library.function()
what.function()
```