# New bindings: why?

This project includes FFI bindings to Cairo and FreeType that do not depend on the bindings that exist in Pharo. 

Why rewriting the bindings? What's different?

- Document Pharo code to ease a developer to link with the C API counterpart. 
- Offer direct access to the raw C API of the bound libraries. (See note below)
- [Cairo](https://gitlab.freedesktop.org/cairo/cairo): 
  - Focus on using the Cairo API smartly, avoiding redundant calls and early OO abstractions.
  - It doesn't rely on the "Surface Plugin", like Sparta-Cairo, unlike Athens-Cairo.
- [FreeType](https://freetype.org/):
  - Only cover a small subset of the FreeType API that Cairo needs to draw text.
  - Support color bitmap fonts (emoji)

Additionally, we provide FFI bindings to a library that didn't had any support on Pharo yet: [Harfbuzz](https://harfbuzz.github.io/).
This library "converts a sequence of Unicode input into properly formatted and positioned glyph output—for any writing system and language."
With Harfbuzz, we get access to advanced information stored in font files, such as ligatures, that Cairo and FreeType don't get.


# Notes for users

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
