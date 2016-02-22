# Documentation for the **hisKit** Library

## template

`function signature`

This is a template for the content to include when documenting functions.

### Examples

Always include examples of a function's use.

### See also

* Link directly to SkySpark's documentation.

---


## hisPeriodIntersection

`hisPeriodIntersection(grids)`

Takes a list of grids containing windows---(timestamp, duration) pairs---and returns a single grid giving the intersections of the windows.

The input grids must have two columns:
  * `ts`, giving the timestamp, and
  * a second column, named anything, that gives the duration of the window.

Two grid-level meta-data tags are required, `hisStart` and `hisEnd`.  Failing to include these tags will result in a null-pointer exception (2.1.12).

Bug warning 2.1.12: The resulting grid has meta-data taken from the original grids.  The hisStart and hisEnd values of the resulting grid are not always correctly calculated.

### Example
    // Form two grids; these would normally be obtained using hisRead().
    a: {ts:dateTime(2016-01-01, 12:00), v0:3h}
       .toGrid
       .addMeta({hisStart:dateTime(2016-01-01, 00:00), 
                 hisEnd:dateTime(2016-01-02, 00:00)})
    b: {ts:dateTime(2016-01-01, 13:00), v0:4h}
       .toGrid
       .addMeta({hisStart:dateTime(2016-01-01, 00:00), 
                 hisEnd:dateTime(2016-01-02, 00:00)})
  
    // Calculate the intersections of the two grids
    hisPeriodIntersection([a,b]) // returns (13:00, 2hr)

### See also

* The SkySpark documentation for [hisPeriodIntersection](http://skyfoundry.com/doc/ext-hisKit/funcs#hisPeriodIntersection).

---