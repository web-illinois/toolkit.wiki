# `<il-clickable-card>`

We're moving! Check out the new documentation at [Toolkit Help](https://help.toolkit.illinois.edu/component/clickable-card/).

## Overview

* **Description:** Groups an image, link, and text into a nice looking accessible card. The image will be on top, and the text underneath. The entire component will act as a link.
* **Type:** Custom Element
* **Introduced in:** v2.3.0; 9/29/2021
* **Deprecated?:** No
* **Component Builder** (to create a card using your own image and content): https://builder.toolkit.illinois.edu/prod/clickable-card/index.html
* **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/XWgBzzX
* **Examples of all variations:** TBD 


Example image (Dec. 8, 2021, v. 2.4, more styles are also available at [Clickable Card Details](https://cdn.toolkit.illinois.edu/2/examples/components/clickable-card/default/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-clickable-card.png" alt="Image followed by headline and text within a clickable card enclosure" width=400px>

## Instructions

### Content

| Type | Allowed | Notes |
| :--- | :--- | :--- |
| Custom elements | None | |
| HTML    | Any block-level HTML | See '[Recommended Patterns](il-clickable-card#recommended-patterns)' |
| Slotted content | `header`     | Placed on a single HTML heading element.<br>Example: `<h3 slot="header">text</h3>` |

### Attributes

Name | Value | Default | Required | Description
:---- | :----- | :------- | :-------- | :-----------
src | relative or absolute path | none | Yes | The image source. Can be a relative or absolute path. 
href | relative or absolute path | none | Yes | The link target URL. Can be a relative or absolute path. 
background | `white` <br> `blue`  | `white` | No | The background of the are where the text is. Blue is a blue background with white text, white is a white background with orange and near-black text. 
width | any (see description) | none | No | The width of the card. This is in standard CSS size notation (pixels, percentage, em, rem, vh, vw). If this is omitted, it will be the full width of the containing item.
alt | any | none | No | Alternate text for the image. Under most circumstances, this can be left blank. 

### Recommended Patterns
This HTML should start with a heading tag (h2, h3, h4, etc.) placed in the 'header' slot, and then add paragraph, links, etc. below this header. Replace the items in ((double parentheses)) with your own content.

```html
<il-clickable-card src="((path to your image here))" href="((click target URL here))">
   <h3 slot="header">((Title here))</h3>
   <p>((Card content here))</p>
</il-clickable-card>
```

### CSS Variables

--il-clickable-card-image-filter: This allows you to add a hover / focus filter on the image. See https://developer.mozilla.org/en-US/docs/Web/CSS/filter for possible filters. 

### Notes

* The `<il-clickable-card>` wraps the content inside it in an `<article>` tag. 
* If the `header` slot attribute is not used, there will be an invisible link added to add the clickable card to the tab order. The link text will be the alt text of the image if it is supplied, or 'Clickable Card' if it is not supplied. 



