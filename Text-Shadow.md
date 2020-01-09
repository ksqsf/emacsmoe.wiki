# Text shadow

## Inspiration

This feature is inspired by [this VSCode theme](https://marketplace.visualstudio.com/items?itemName=webrender.synthwave-x-fluoromachine).

## Design

The shadow is determined by three factors:

* `blur`, a float
* `color`, 
* `offset`, 

A new text property `shadow`, which is interpreted as follows.

* `nil`: no shadow shall be displayed.
* a float value `blur`: taken for the blur, other parameters are the default values.
* a cons `(blur . color)`
* a list `(blur color)`
* a list `(blur color offset)`

## Implementation

TBD.