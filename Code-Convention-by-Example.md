We will show code convention about FFI calls with some examples.

A function call binding can be as simple as:
```smalltalk
AeCairoContext >>
closePath
	"Adds a line segment to the path from the current point to the beginning of the current sub-path, (the most recent point passed to `cairo_move_to()`), and closes this sub-path. After this call the current point will be at the joined endpoint of the sub-path.
	
	See: https://www.cairographics.org/manual/cairo-Paths.html#cairo-close-path"

	self ffiCall: #( void cairo_close_path ( self ) )
```
Notes:
- The answer is just self (in the absence of `^`) as the function returns void.
- The `See:` links to the official documentation for this function.
- The comment is an adaptation and often a simplification of official documentation.

```smalltalk
AeCairoContext >>
getMatrixInto: aCairoMatrix
	"Fetches the current transformation matrix.
	
	See: https://www.cairographics.org/manual/cairo-Transformations.html#cairo-get-matrix"

	self ffiCall: #(
		void
		cairo_get_matrix (
			self,
			AeCairoMatrix *aCairoMatrix ) )
```

Note:
- The argument is a `AeCairoMatrix` (subclass of `FFIExternalStructure`), and the function will receive its address to use at output. The selector includes "Into" word in these cases.
- The indentation in `ffiCall:`'s argument is used when several arguments are passed.

