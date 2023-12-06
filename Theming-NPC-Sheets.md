# Dorako UX
Dorako UX provides a restructuring of NPC sheets, and changes its styling to be controlled by several CSS variables.
These variables can be set by a theme to create a suitable NPC sheet. Some manual theming might be required for edge cases.

The following code is an example using mostly css keyword colors. The CSS is scoped such that changes affect only NPC sheets.
```css
[data-theme^="custom"][data-dorako-ui-scope="limited"].dorako-ux.sheet.pf2e.actor.npc {
    --section-background: floralwhite;
    --section-header: red;
    --section-border-color: wheat;
    --section-outline-color: brown;
    --section-header-text-color: white;
    --tag-border-color: black;
    --tag-background-color: transparent;
    --tag-text-color: black;
    --color-text-dark-input: black;
    --input-border-color: transparent;
    --input-background: rgba(0, 0, 0, 0.1);
    --input-focus-outline-color: red;
    --input-placeholder-color: rgba(40, 40, 40, 1);
}
```