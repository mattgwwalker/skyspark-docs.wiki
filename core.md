# Documentation for the **core** Library

## template

`function signature`

This is a template for the content to include when documenting functions.

### Examples

Always include examples of a function's use.

### See also

* Link directly to SkySpark's documentation.

---



## fold

### SkySpark documentation:

* [core:fold](http://skyfoundry.com/doc/ext-core/funcs#fold)


---



## max

`max(val, acc)`

Max returns the larger of two numbers. This function is intended to be used with the [fold function](core#fold).

`val` must be a number or null. `acc` must be a number. `val` and `acc` are compared and max returns the larger of the two numbers, or it returns `acc` if `val` is null.

Special cases exist if the first argument is either `foldStart()` or `foldEnd()`. For `foldStart()`, negative infinity is returned irrespective of the value passed as `acc`. For `foldEnd()`, the value of `acc` is returned.

### Examples:

    [1,2,3,9,8,7].fold(max) // returns 9
    [1,null,3,2].fold(max)  // returns 3
    max(3,4)                // returns 4
    max(foldStart(), null)  // returns -∞

### SkySpark documentation:

* [core:min](http://skyfoundry.com/doc/ext-core/funcs#max)