# Palettes
Colors are arranged from highest contrast being 1 to lowest contrast being 5. A "2" is used to indicate that something is active, and "1" is only used as a trim or detail.
#### `--color-primary-1`
#### `--color-primary-2`
#### `--color-primary-3`
#### `--color-primary-4`
#### `--color-primary-5`
Any color can be used, but for many themes this is a red or warm tone.

#### `--color-secondary-1`
#### `--color-secondary-2`
#### `--color-secondary-3`
#### `--color-secondary-4`
#### `--color-secondary-5`
Any color can be used, but for many themes this is a blue or cool tone.

#### `--text-color-1`
#### `--text-color-2`
#### `--text-color-3`
#### `--text-color-4`
#### `--text-color-5`
#### `--text-color-disabled`
The text color should be legible against the chosen background color.

# Window app variables
These variables control the styling of `.window-app` style applications, also known as sheets.
#### `--window-app-background`
Defines the background for sheets.

#### `--window-app-border-color`
Defines the border color for sheets.

#### `--window-app-border-width`
Defines the border width for sheets.
Example values
 `0px`, `1px`, `2px`, `thick`.

#### `--window-app-box-shadow`
Defines the drop-shadow cast by sheets and tooltips.
Example value for a simple dark shadow: `0px 5px 10px black, 0px 5px 30px rgba(0,0,0,0.5)`.

## App variables
These variables control the styling of interface elements. These include buttons like the Controls or Navigation, or modules that provide "floating-app" style interfaces like TAH, ITT, or Monk's Tokenbar. Button background and border is usually overwritten by button variables, which I'll introduce later.
This styling also applies to certain UI groupings.

#### `--app-background`
The background used for apps.

#### `--app-border-color`
The border color, if applicable.

#### `--app-border-width`
The border width.

## Inline variables
Inlines in the system are the grey boxes you can click to perform certain actions, like rolling a save or posting a check to chat.

#### `--inline-background`
The background of inlines.
#### `--inline-border-color`
The border color of inlines. Can be set to `transparent`.
#### `--inline-text-color`
The text color of inlines.
#### `--inline-icon-color`
The color used for icons associated with an inline, like the condition icon or the post-to-chat icon.
#### `--inline-box-shadow`
The drop shadow cast by an inline. Can be set to `none`.
#### `--inline-text-shadow`
The shadow cast by text and icons in an inline. Can be set to `none`.

## Input variables
The input variables govern text input fields, number input fields, and selects (dropdowns).

#### `--input-background`
The background of an input.
#### `--input-border-color`
The border color of an input. Can be set to `transparent`.
#### `--input-disabled-background`
The background used for disabled inputs.
#### `--input-disabled-border-color`
The border color used for disabled inputs. Can be set to `transparent`.
#### `--input-focus-outline-color`
The focus outline color of an input. Is shown when an input is focused by hovering, or being active.
#### `--input-text-color`
The text color for inputs.
#### `--input-box-shadow`
The box-shadow of an input. Can be set to `none`.

## Button variables
These variables control the styling for clickable elements.

### Regular buttons
A regular button might be clicked to cause something to happen, or might be clicked to become the actively selected element in a list of elements. Once active, it cannot be clicked to become inactive again (See toggle button).
#### `--button-background`
The background for an inactive button.
#### `--button-border-color`
The border color of an inactive button.
#### `--button-text-color`
The text color for an inactive button.
#### `--button-focus-outline-color`
The focus outline color for a button. Is shown when a button is hovered, or is active.
#### `--button-hover-background`
The background for an inactive button that is hovered, or an active button.
#### `--button-hover-border-color`
The border color for an inactive button that is hovered, or an active button.
#### `--button-hover-text-color`
The text color for an inactive button that is hovered, or an active button.

### Disabled buttons
#### `--button-disabled-background`
The background for a disabled button, regardless of whether it is hovered.
#### `--button-disabled-border-color`
The border color for a disabled button, regardless of whether it is hovered.

### Toggle buttons
Toggle buttons once active can be clicked again to become inactive. They should look visually distinct from regular buttons.

#### `--button-toggle-border-color`
The border color of an inactive toggle button.
#### `--button-toggle-background`
The background color of an inactive toggle button.
#### `--button-toggle-hover-background`
The background color of an inactive button when hovered, or an active toggle button.
#### `--button-toggle-hover-border-color`
The border color of an inactive button when hovered, or an active toggle button.

### Bright buttons
Bright buttons are functionally the same as regular buttons, but convey that something special happens when clicked.
This might mark a destructive action like delete, or the default action in a dialog. It can also just be used to visually distinguish a button.
Bright buttons use the `--accent-color` variables.

## Fieldset variables
A fieldset is a form element that looks like a box with a title, labels on the left, and inputs on the right.

#### `--fieldset-border-color`
The border color for fieldsets. Can be set to `transparent`.
#### `--fieldset-background-color`
The background color for fieldsets. Can be set to `transparent`.
#### `--fieldset-legend-color`
The text color for the title of the fieldset.

## Scrollbar variables
These variables control the styling of the scrollbar. Browsers differ in their implementation of scrollbars, so YMMW.
#### `--scrollbar-thumb-background`
The background for the thumb that slides around the track.
#### `--scrollbar-thumb-border-color`
The border color for the thumb that slides around the track.

## Accent variables
This is a contrastive color that is used occasionally, but not frequently in the theme.
#### `--accent-color`
The base accent color. Should be suitable as the background in a button.
#### `--accent-color-light`
A light variation of the accent color. Should be suitable as the active/hover state of a button, or as a border.
#### `--accent-color-dark`
A dark variation of the accent color. Should be suitable as a border.
#### `--accent-text-color`
A text color that is readable on top of the accent colors.

## Chat Message variables
These variables are only available in chat messages.
#### `--player-color`
This color is the per-player color configured in the lower left corner of Foundry.

## Other variables

#### `--sheet-light`
#### `--sheet-dark`
These background variables correspond to the CRB light and dark theme backdrops.
#### `--ornamentation`
TBD
#### `--box-shadow`
TBD
#### `--icon-border-color`
This color is used for outlining icons of various kinds. Icons are also frequently apps, and thus have a box-shadow.