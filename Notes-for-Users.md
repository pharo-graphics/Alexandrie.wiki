One of the guiding ideas of Alexandrie is that, for a developer, it should straightforward to translate a C tutorial to Pharo.
A good example at this respect is `AeCairoMigratedRenderTest`, which contains original cairo tests translated to our bindings.

To find how a C API function is bound in Pharo, you can do these simple steps: 
1. copy the C function name 
2. paste it on any Pharo text editor
3. right click and select "Method source with it" in the context menu.
If there is a method with that name, then start browsing the class, senders, etc. to learn how to use it.
If no method contains it, then you can add it by yourself "by example": find a similar binding to another FFI call. It is often simple.

Most FFI calls in this repo have a link in the method comment to read to original documentation. Check our code convention for more information.

Additionally, we created usage examples. Some of them can be found in `AeCairoExamplesRenderTest`, where each method creates a surface and a context to draw.

However, it is hard to understand our examples in Pharo without grasping how the underlaying C library really works. The following are some recommended lectures at this respect:

Cairo:
* This is a good start to understand how cairo works: https://cairographics.org/tutorial/
* Examples: https://cairographics.org/cookbook/
* The API reference: https://cairographics.org/manual/index.html

Harfbuzz and FreeType:
* Documentation: https://harfbuzz.github.io/
* Documentation: https://freetype.org/
* See usage in Pango and Harfbuzz utils
