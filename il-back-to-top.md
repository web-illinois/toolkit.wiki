We're moving! Check out the [[Help.Toolkit Back to Top page|https://help.toolkit.illinois.edu/back-to-top/]] for the latest.

# `<il-back-to-top>`

## Overview

* **Description:** The back-to-top component provides a button which takes the visitor to the top of the page.
* **Type:** Custom Element
* **Introduced in:** v2.3.0; 9/29/2021
* **Deprecated?:** No
* **Component Builder** (to see how it works with your own content and images): https://builder.toolkit.illinois.edu/prod/back-to-top/index.html
* **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/KKXpqrY
* **Examples of all variations:** TBD 


Example image (version 2.4, Dec. 8, 2021)

![The Back to Top arrow appears when you have scrolled down a page.](https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-back-to-top.png)

## Instructions

### Content

| Type | Allowed | Notes |
| :--- | :--- | :--- |
| Custom elements | None | |
| HTML    | Within tag | See '[Recommended Patterns](#recommended-patterns)' |
| Slotted content | None  | Nothing needs to be placed inside a 'slot' item |

## Attributes

Name | Value | Default | Required | Description
:---- | :----- | :------- | :-------- | :-----------
target | string | null | No | The ID of the element which represents the top of the page. If provided, the page will scroll to this element.
alt | string | "Back to top" | No | The accessible text label of the button


### Recommended Patterns

The standard use case:
```html
<il-back-to-top />
```

Alternatives if you need to specify a particular location to jump to and/or need to explain the activity of an image
```html
<il-back-to-top target="top" />

<il-back-to-top alt="Return to the top of the page" />
```

## CSS properties

Name | Default | Description
---- | ------- | -----------
--il-back-to-top-background-color | --il-blue | The background color of the button
--il-back-to-top-position-x | 2em | The position of the button from the right side of the screen
--il-back-to-top-position-y | 2em | The position of the button from the bottom of the screen