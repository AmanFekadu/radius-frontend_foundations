# Debugging  broken.html  ->  fixed.html 

1.  Two  <h1>  tags  — Confuses document outline; changed second  <h1>  to  <h2> .
2.  Skipped heading ( <h1>  to  <h4> )  — Breaks outline flow; changed  <h4>  to  <h3> .
3.  Missing  alt  on  <img>   — Fails accessibility and validation; added a valid image path and  alt  text.
4.  Clickable  <div>  instead of  <button>   — Not keyboard-focusable or semantic; replaced with  <button type="submit">Send</button> .

# Keyboard Test
- Tested  Tab ,  Shift+Tab ,  Enter ,  Space , and arrow keys across all four pages.
- Skip link ( #main-content ) focuses first, and all interactive elements work with the keyboard.

# Tool vs. Human Judgment
-  Tool found:  missing tage, a space in src link, an externtion error for audio
-  Human judgment needed:  Automated tools cannot judge if  alt  text accurately matches the actual image.

# ARIA Rules
-  "No ARIA is better than Bad ARIA":  Incorrect ARIA roles or states mislead assistive technology instead of helping.
-  No  aria-expanded  on non-expandable buttons:  Claiming open/closed state when nothing opens confuses users.