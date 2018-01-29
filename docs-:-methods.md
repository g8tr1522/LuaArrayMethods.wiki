This is a page linking to all the array methods that LAM has to offer.

Most methods work on both VLAs _and_ lamarrays. These are the "Basic Methods". Some methods are exclusive to lamarrays and are called "lamarray object methods".

You must call these methods differently depending on whether it's a VLA or a lamarray. See the tutorial if you're not sure what this means.

Methods are split into four categories:
- transformers : these functions will take an existing array, and will then return a new version of the original.
	- they have 'underscored' versions (lamarrays only) which modifies (in place) the VLA inside the lamarray.
	- 'non-underscored' versions will never modify the original array.
- selectors : these functions will return a single value from an array
	- they have 'underscored' versions which only return unique elements.
- manipulators : these functions are kind of the 'miscellaneous' category
	- they mostly include functions that may either add or delete elements in an array
	- they may also return multiple arrays
- lamarray object methods : functions which work only on lamarrays

# **Reference**

### Transformers
- `add(t, val)` -- adds `val` to every element in array
- `bools2vals(t)` -- converts `true` and `false` to `1` and `0`
- `compact(t)` -- removes elements with `nil`
- `div(t, val)` -- divides every elements by `val`
- `dofunction(t, func)` -- perform `func(v)` on every element in array
- `mult(t, val)` -- multiplies elements by `val`
- `notes2midi(t, notes, [transpose])` -- converts note strings to midi notes and adds `transpose` to each one
- `reverse(t)` -- reverses elements in place
- `round(t)` -- rounds elements to the nearest integer
- `shuffle(t)` -- shuffles elements (may return an identical array)
- `sort(t, [order_function])` -- works just like the vanilla `table.sort` function, but works on a copy of `t`
- `vals2bools(t)` -- converts `1` and `0` to `true` and `false` respectively

### Selectors
- `compare(a,b)` -- returns `true` if `a` and `b` have identical elements at every index
- `mean(t)` -- returns the mean (of all numerical elements in `t`) and the amount of all numerical elements
- `sample(t, [amount])` -- returns a random element (or a table of `amount` random elements) from `t`
- `sample_(t, [amount])` -- like `sample`, but will always return a table of unique values
- `sum(t)` -- returns the sum (of all numerical elements in `t`) and the amount of all numerical elements
- `weighted(t, weights)` -- returns a random single element with larger weights corresponding to higher likelihoods

### Manipulators
- `concat(a,b)` -- returns a new array that has all elements in a, followed by all elements in b
- `copy(t)` -- returns a copy of (and not a reference to) `t`
- `insert(t, element, [index])` -- works like the vanilla `table.insert`
- [`remove(t, [arg], [arg2])`](https://github.com/g8tr1522/LuaArrayMethods/wiki/docs-:-methods-:-remove) -- does **not** work like the vanilla `table.insert` (See the comments from the file [remove.lua](https://github.com/g8tr1522/LuaArrayMethods/blob/master/src/basic_methods/manipulators/remove.lua))
- `split(t, index)` -- returns two tables : {`t[1]`...`t[index-1]`} and {`t[index]`...`t[#t]`}

### lamarray object methods
- `..` (__concat) -- concatenates two lamarrays (coming soon: concatenate other types and return a new lamarray)
- `#` (__len) -- returns the length of the sequence in the lamarray
- `__ipairs` -- lamarrays can be passed to `ipairs` just like VLAs
- `__index` -- allows method calls as well as indexing beyond normal bounds
- `copy()` -- returns a new lamarray which is a copy of the original
- `gettable()` -- returns a copy of the VLA 'inside' the lamarray
- `settable()` -- sets the VLA 'inside' of the lamarray
- `unpack()` -- use this to unpack the values of a lamarray
