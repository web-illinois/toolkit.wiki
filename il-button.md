# ``<a class="il-button">``

We're moving! Check out the new documentation at the [help.toolkit site](https://help.toolkit.illinois.edu/button/).

## Overview

- **Description:** il-button is a class that provides standardized styles for button elements. It is applied to the a tag or the button tag.
- **Type:** CSS class
- **Introduced in:** v2.3.0; 9/29/2021
- **Depreciated:** No
* **Component Builder** (to see how it works with your own content and images):
    * **Button** for same page action: https://builder.toolkit.illinois.edu/prod/button/index.html
    * **Anchor button** to link to another page: https://builder.toolkit.illinois.edu/prod/button-anchor/index.html
- **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/poPMeGM 


## Image
Example image (ver. 2.4, Dec. 8, 2021) - more examples are available at [Buttons](https://cdn.toolkit.illinois.edu/2/examples/stylesheets/buttons/index.html):
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-button.png" alt="Four buttons - blue, orange, blue outline, and orange outline" width=400px>

Dev Codepen: https://codepen.io/il-toolkit/pen/poPMeGM

## Slots

Being a class, there is only the single "slot"

```html
<a class="il-button" href="https://illinois.edu">View Our College</a>
<button class="il-button" onclick="alert('form sent');>Send the Things</button>
```
## Instructions
### Content
Type | Allowed | Notes
---- | ------- | -----
Custom Elements | None |
HTML | a or button | See Recommended Patterns
Slotted Content | none | Noting requires a "slot" tag
### Attributes

Name | Type | Default | Required | Description
---- | ---- | ------- | -------- | -----------
class | _il&#8209;white&#8209;blue_ <br> _il&#8209;white&#8209;orange_ <br> _il&#8209;blue_ <br> _il&#8209;orange_ | _il&#8209;white&#8209;blue_ | No | The color of the button (white background with color text, or color background with white text)
### Recommended Patterns
Update the content in ((double parentheses)) for your particular links and text. 

For transforming a link into a button: 
```html
<a class="il-button" href="https://((your URL here))">((Your button text here))</a> 
```
For styling a button with an onClick event: 
```html
<button class="il-button" onclick="alert('form sent');>((Your button text here))</button> 
```

## Notes and usage

This can be used inside the .il-formatted class or outside the class. 
 