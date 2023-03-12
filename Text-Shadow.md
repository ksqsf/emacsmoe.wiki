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

**Finally Completed in 2023!** The following notes are only a historical record.

~~Currently, the GUI Emacs running on Linux X windows makes use of Cairo.~~ Not really so. Emacs has got quite a few different font drivers (`ftcrfont`, `ftcrhbfont`, `xftfont`, `xfthbfont`, `ftxfont`, `xfont`). See `x-create-frame` in `xfns.c`. Fortunately, the HarfBuzz variants don't seem to introduce a different drawing function... I intend to only implement this feature for the Cairo drivers. Relevant files:

* `ftcrfont.c`

Note to myself: Ridiculously, Cairo doesn't have a blur function, considering it supports hardware acceleration. I'll roll out my own ~~naive~~ version, ~~but that's going to be slow for not using GPU.~~ since most images are small, CPU blurring is fast enough (and probably the fastest way).

**Current Status:** It works well!

- (2023-03) Turns out my initial understanding of a certain data structure is wrong. It's super snappy after I removed the incorrect code.

- (2023-03) I added an optimized Gaussian blur implementation, which is still very slow even with AVX2 enabled, but acceptable for users with extraordinary patience.  That means it's almost usable.

- (2020-03) A PoC has landed in the feature branch. (See the PR.) Obviously, Gaussian blur on CPU is unacceptably slow.

#### Additional Notes

Cairo does not expose interfaces to XRender (`Picture`), Pixman, both of which have Gaussian blurring.