# Task 3: Positioning and Interactive States

## Why does the card need `position: relative` for the badge?

An absolutely positioned badge is placed relative to its nearest positioned ancestor, so `position: relative` on the card makes `top` and `right` measure from the card's corner instead of the whole page.

## Why is `required` still needed next to the `::after` asterisk?

The `::after` asterisk is only a visual hint, while the `required` attribute is what actually blocks empty submissions and tells assistive technology that the field is mandatory.