"make functions" return a VLA.
They are accessed from `lam.make`.

Example use:
`new_range = lam.make.range(-1,3,1)` -- returns a VLA with elements {-1, 0, 1, 2, 3}

***

# Functions

- `idx(stop)` -- returns `{1, 2, ... stop}`
- `idx_reverse(stop)` -- returns `{stop, stop-1, ... 2, 1}`
- `idx_shuffled(stop)` -- returns the above, but a shuffled version.
- `range(start, [stop], [step], [center])` -- returns a range