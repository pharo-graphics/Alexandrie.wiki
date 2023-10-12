Using these bindings, a developer should be able to follow a C tutorial and easily translate the code to Pharo.

**Tip:** To find how a C API function is bound in Pharo, you can copy the function name in the official documentation or the tutorial, paste it on any Pharo text editor, right click and select "Method source with it" in the context menu.
- If there is a method with that name, then start browsing the class, senders, etc. to learn how to use it.
- If no method contains it, then you can add it by yourself "by example": find a similar binding to another FFI call. It is often simple.

**Tip:** Most FFI calls in this repo have a link in the method comment to read to original documentation. 

=> 

Cairo:
* This is a good start to understand how cairo works: https://cairographics.org/tutorial/
* Examples: https://cairographics.org/cookbook/
* The API reference: https://cairographics.org/manual/index.html

Harfbuzz and FreeType:
* Documentation: https://harfbuzz.github.io/
* Documentation: https://freetype.org/
* See usage in Pango and Harfbuzz utils
