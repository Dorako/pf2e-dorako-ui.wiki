## Before you get started
### Colors
When I refer to a color, it can be any valid CSS color, like:
* a support plain text color like `red`.
* a hexcode like `#0E1116`, including shorthand like `#ddd` or 8-digit variants including alpha `#0E111610`.
* an rgb value `rgb(14,17,22)`, or variant including alpha `rgb(14,17,22,0.5)`.

### Backgrounds
Backgrounds can be any color, but also other more advanced values including `linear-gradient(...)`, `radial-gradient(...)`, or an image.

### CSS Specificity
CSS can only add styling on top. The styling you add on top can be a reset to defaults like with `unset`, or a value like `none` or `transparent`, but you cannot "unpaint" a layer, merely paint another layer on top.

Only the top-most layer (highest specificity) is used, for any given property.

If you are trying to change a css variables, but nothing is happening, it is likely that a selector with a higher specificity than yours is "painting on top" of your styling.
You can fix this by adding `!important`, but this should be used with great caution, as 
