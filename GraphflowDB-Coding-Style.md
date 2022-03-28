This is a document for our cpp coding style. 
The goal of this document is to make sure that our styles inside the codebase are consistent, and these style rules exist to keep the codebase manageable as time goes by and the team grows.
This document should be used as a reference whenever someone in the team is not sure about a piece of code satisfying the style or not, and we also use this document to solve conflicts between different styles in our existing codebase.
This document references [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)

## Header files
In general, every .cpp file should have an associated .h file, and we use .h instead of .hpp in our codebase. There are some common exceptions that no .h files are associated, such as unit tests and small .cc files containing just a main() function.

### File template
A header file should follow the following template:
```
#pragma once

#include <xxx>

#include “yyy”

Using namespace xxx;

Namespace nnn {

Class ccc {}

} // namespace nnn
```

The header file starts with `#pragma once` as the first line with an empty line afterwards. Then the header file goes with `#include` statements and `using namespace` statements.
Finally, main content is wrapped inside `namespace {}`, and notice that we always keep an empty line after the inner most `namespace {`.

###Function Declarations in header files
Functions in header files should only contain declarations without implementations, except for following cases:
	- The function is inlined.
	- The function is a template function.
	- The function is an empty constructor with only initializer list and possibly assert statements.

### In-line Functions
Define functions inline only when they are very small, usually 1 or 2 lines, and shouldn’t be larger than 5 lines.