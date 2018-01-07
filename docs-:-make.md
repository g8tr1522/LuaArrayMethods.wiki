"make functions" return a VLA.
They are accessed from `lam.make`.

Example use:
`new_range = lam.make.range(-1,3,1)` -- returns a VLA with elements {-1, 0, 1, 2, 3}

***

# Functions

	- `idx()`
	- `idx_reverse()`
	- `idx_shuffled()`
	- `range(start, stop, step)`