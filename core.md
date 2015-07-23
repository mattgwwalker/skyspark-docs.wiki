# Documentation for the **core** Library

## template

`function signature`

This is a template for the content to include when documenting functions.

### Examples

Always include examples of a function's use.

### See also

* Link directly to SkySpark's documentation.

---


## add

`add(list, item)`

Returns a duplicate of `list` with `item` appended.

Version 2.1.10 has a bug that means null may not be appended to the list.  This is due to be fixed in the next release.

The time complexity is O(n) where n is the length of the list (due to the fact that a duplicate list is returned).

### Examples

    [1,2,3].add(4)    // returns [1,2,3,4]
    [1,2,3].add(null) // throws exception (Coerce to non-null) in version 2.1.10

    // Returns an array of size n, with each element initialised to the value v.
    // This is the recommended approach for creation of such lists, but the
    // function takes quadratic time: O(n^2).
    initialise: (n, v) => do
      arr: []
      n.times x => arr = arr.add(v)
      arr
    end

    initialise(3, 42) // returns [42, 42, 42]

### See also

* For strings, see the `concat` function.
* The SkySpark documentation for [core:add](http://skyfoundry.com/doc/ext-core/funcs#add).


---

## col

`col(grid, name, checked:true)`

Used to detect if a column (named `name`) exists in `grid`.  If the grid contains the column, then the column is returned (type `Col`).  The returned value has no known use inside Axon.


### Examples

    grid: [{a:1,b:1}, {a:2}, {a:3}].toGrid
    grid.col("a") // returns a result of type Col
    grid.col("x") // throws an exception

    // test to check that if column does not exist
    if (grid.col("x", false)==null) do
      logMessage("col", "Column 'x' does not exist")
    end

### See also

* to convert a column-in-a-grid into a list, consider `toRecList`.  For example, `grid.toRecList.map( r => r["a"] )`
* to obtain a new grid with a subset of a grid's columns, consider `keepCols`.
* [SkySpark's documentation of the function 'col'](http://skyfoundry.com/doc/ext-core/funcs#col)
* [SkySpark's documentation of the type 'Col'](http://www.skyfoundry.com/doc/haystack/Col)


---


## fold

### SkySpark documentation:

* [core:fold](http://skyfoundry.com/doc/ext-core/funcs#fold)


---

## keepCols

### SkySpark documentation:

* [core:keepCols](http://skyfoundry.com/doc/ext-core/funcs#keepCols)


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

