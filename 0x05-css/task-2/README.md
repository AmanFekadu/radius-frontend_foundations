# Task 2: Colors, Typography and Styling Architecture

## em vs rem

`em` is relative to the font size of the element itself (or its parent), while `rem` is relative to the root `html` font size, so `rem` stays consistent across the page.

## Why name tokens by role?

Naming by role (`--color-primary`) means I can change the color's value in one place without the name becoming wrong, whereas a name like `--color-indigo` would be misleading after the color changes.