'basic methods' work on both VLAs, _and_ lamarrays. But you must call them differently depending on whether it's a VLA or a lamarray. See the tutorial if you're not sure what this means.

Basic methods are split into three categories:
- transformers : these functions will take an existing array, and will then return a new version of the original.
	- they have 'underscored' versions (lamarrays only) which modifies (in place) the VLA inside the lamarray.
	- 'non-underscored' versions will never modify the original array.
- selectors : these functions will return single elements from an array
	- most work only on lamarrays
	- they have 'underscored' versions which only return unique elements.
- manipulators : these functions are kind of the 'miscellaneous' category
	- they mostly include functions that may either add or delete elements in an array
	- they may also return multiple arrays


## Transformers
- 