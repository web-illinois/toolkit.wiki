# `<il-page-title>`

## Overview

* **Description:** Groups a Link
* **Type:** Custom Element
* **Introduced in:** v2.6.0; 02/08/2022
* **Deprecated?:** No
* **Component Builder** (to create a card using your own image and content): https://builder.toolkit.illinois.edu/prod/il-page-title/index.html
* **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/WNXpogq
* **Examples of all variations:** TBD 

## Instructions

### Content

| Type | Allowed | Notes |
| :--- | :--- | :--- |
| Custom elements | None | |
| HTML    | Any block-level HTML | See '[Recommended Patterns](il-clickable-card#recommended-patterns)' |
| Slotted content | `background`     | Placed on a single HTML image element.<br>Example: ` <img slot="background" src="https://cdn.toolkit.illinois.edu/2/examples/_assets/images/hero-bg.jpg" alt="">` |

### Attributes
N/A

### Recommended Patterns
This HTML was designed to be an`<h1>` tag, which means there should only be one of these on a page signifying the title of the page. However, you can use other tags in the component as well. 
