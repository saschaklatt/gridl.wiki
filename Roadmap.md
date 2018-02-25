## Pre-release

* Plugin API
* additional area iterators
    * `areaMap()`
    * `areaForEach()`
    * rename `reduceArea()` to `areaReduce()`
* setting up a website or improve existing site on GitHub Pages
* JSDoc
    * evaluate tutorial functionality of jsdoc
    * evaluate [jsdoc-webpack-plugin](https://www.npmjs.com/package/jsdoc-webpack-plugin)
    * integrate code coverage
    * remove docs from version control -> host it on website instead
* eternal mode
    * positions outside the grid will be mapped to position within the grid
    * e.g. position `[5,0]` will be mapped to `[0,0]` on a grid with 4 columns (starts from the left)

## Considering features

* areas: swapping, moving
* path finding
* sorting
* toString()
* get random cells: from the entire grid or a specific area
* valueAt(index): support accessing values at an index in addition to a position
* shifting
    * shift rows, columns and areas 
    * shift left, right, up, down
* optimizations
    * evaluate if it would make more sense to store the data as a two-dimensional array internally (less conversion necessary)
    * look for better algorithms
* concatenation
    * `concat.horizontal(otherGrid)`: concatenate grids (e.g. two 3x3 grids become one 6x3 grid)
    * `concat.vertical(otherGrid)`: concatenate grids (e.g. two 3x3 grids become one 3x6 grid)