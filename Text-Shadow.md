# Text shadow

## Inspiration

This feature is inspired by [this VSCode theme](https://marketplace.visualstudio.com/items?itemName=webrender.synthwave-x-fluoromachine).

## Design

The shadow is determined by three factors:

* `blur`, a float.
* `color`, any value that can be interpreted as color. Default = foreground.
* `offset`, a pair `(x . y)`. Default = `(0 . 0)`.

A new face attribute `shadow`, which is interpreted as follows.

* `nil`: no shadow shall be displayed.
* a float value `blur`: taken for the blur, other parameters are the default values.
* a cons `(blur . color)`
* a list `(blur color)`
* a list `(blur color offset)`

This design implies that `blur` is required if the shadow is to be displayed.

## Unresolved

* How to customize the default values of color and offset?

## Implementation

### Generic

A new face attribute is introduced. Relevant files:

* `xfaces.c`, internal handling of face attributes
* `dispextern.h`, extended definition of data structures
* `faces.el`, the user-visible interface

### macOS

Core Graphics has a function `CGContextSetShadowWithColor`. That's it. Relevant files:

* `macfont.m`

### Linux

TBD. Currently, the GUI Emacs running on Linux X windows makes use of Cairo.