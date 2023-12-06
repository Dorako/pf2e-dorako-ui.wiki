# Window-app box shadow
### Normal dark shadow
```css
[data-theme^="custom"] {
  --window-app-box-shadow: 0px 5px 30px rgba(0,0,0,0.5), 0px 5px 10px black;
}
```
### A glowey primary-tone colored shadow
```css
[data-theme^="custom"] {
  --window-app-box-shadow: 0px 5px 20px 3px black, 0px 0px 50px 30px var(--color-primary-3-10),
    0px 0px 30px 20px var(--color-primary-2-20), 0px 0px 10px 05px var(--color-primary-1-40);
}
```

# Chat messages
### Player-colored gradient background
```css
[data-theme^="custom"].message.chat-message {
  --window-app-background: linear-gradient(to bottom, color-mix(in srgb, var(--player-color) 40%, transparent) 0, transparent 40%),var(--window-app-background);
}
```

# Using color scheme
```css
[data-theme^="custom"][data-color-scheme="dark"] {
  --window-app-background: black;
}

[data-theme^="custom"][data-color-scheme="light"] {
  --window-app-background: white;
}
```

# Hiding stuff
### Sidebar tabs for cards and tables
```css
#sidebar-tabs > .item[data-tab=cards],
#sidebar-tabs > .item[data-tab=tables] {
  display: none;
}
```
