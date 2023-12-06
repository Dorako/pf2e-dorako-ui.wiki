# Data-attributes

## `[data-theme]`

This data-attribute marks an application as being themed by Dorako UI. As such, almost all styling uses it as part of its selector.
It can be used to target specific themes, like `[data-theme=bg3]`, but should generally be used to match a prefix like `[data-theme^=bg3]` for two reasons:

1. It targets theme variations, like `bg3-brown` and `bg3-blue`
2. It has a higher specificity

## `[data-color-scheme]`

Only two values are valid for this attribute, either `light` or `dark`.
An application using `[data-color-scheme=dark]` will use adjusted versions of colors (damage colors, degree-of-success colros) to better suit a dark background.

## `[data-theme-color]`

This data-attribute is controlled by the "Theme color" setting, and is currently added to PC and Vehicle sheets.

## `[data-rarity]`

## `[data-has-footer]`

# Dorako UI CSS Variables

## Window app variables

These variables control the styling of `.window-app` style applications, also known as sheets.
### `--window-app-background`
### `--window-app-border-color`:
### `--window-app-border-style`: `1px`, `2px`, `none`
### `--window-app-box-shadow`: `0px 5px 10px black, 0px 5px 30px rgba(0,0,0,0.5)`

## App variables

### `--app-background`
### `--app-border-color`
### `--app-border-style`

## Inline variables

### `--inline-bg`:
### `--inline-border-color`:
### `--inline-text-color`:
### `--inline-icon-color`:
### `--inline-box-shadow`:
### `--inline-text-shadow`:

## Input variables

### `--input-border-color`:
### `--input-background`:
### `--input-disabled-background`:
### `--input-disabled-border-color`:
### `--input-focus-outline-color`:
### `--input-text-color`:

## Button variables

### `--button-background`:
### `--button-border-color`:
### `--button-text-color`:
### `--button-focus-outline-color`:
### `--button-hover-background`:
### `--button-hover-border-color`:
### `--button-hover-text-color`:

### `--button-disabled-background`:
### `--button-disabled-border-color`:

### `--button-toggle-border-color`:
### `--button-toggle-background`:
### `--button-toggle-hover-background`:
### `--button-toggle-hover-border-color`:

### `--button-bright-text-color`:

## Fieldset variables

### `--fieldset-border-color`:
### `--fieldset-background-color`:
### `--fieldset-legend-color`:

## Scrollbar variables

### `--color-scrollbar`:
### `--color-scrollbar-border`:
### `--color-scrollbar-hover`:

## Accent variables

### `--accent-text-color`:
### `--accent-color`:
### `--accent-color-dark`:

## Other variables

### `--ornamentation`:
### `--box-shadow`:
### `--icon-border-color`:
