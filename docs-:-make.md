"make functions" return a VLA.
They are accessed from `lam.make`.

Example use:
`new_range = lam.make.range(-1,3,1)` -- returns a VLA with elements {-1, 0, 1, 2, 3}

***

# Functions

- `booleans([length], [prob])` -- if `length` is `nil`, then return a boolean with `prob` (`0`-`1`) chance of being true. Specifying `length` returns an array of `length` booleans according to the above.
- `idx(stop)` -- returns `{1, 2, ... stop}`
- `idx_reverse(stop)` -- returns `{stop, stop-1, ... 2, 1}`
- `idx_shuffled(stop)` -- returns the above, but a shuffled version
- `linspace(start, stop, size)` -- returns an array of `size` elements with evenly spaced intervals
- `range(start, [stop], [step], [center])` -- returns a range
- `repeat(size, obj)` -- returns an array with `size` elements that are all `obj`