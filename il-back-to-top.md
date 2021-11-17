# `<il-back-to-top>`

## Overview

* **Description:** The back-to-top component provides a button which takes the visitor to the top of the page.
* **Type:** Custom Element
* **Introduced in:** v2.3.0; 9/29/2021
* **Deprecated?:** No
* **Dev Codepen:** NA ((is there one? I couldn't find one))
* **Examples of all variations:** TBD 


Example image (version 2.3, Oct. 5, 2021)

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

target | string | null | ??? | The ID of the element which represents the top of the page. If provided, the page will scroll to this element.
alt | string | "Back to top" | ??? | The accessible text label of the button


### Recommended Patterns

((Are these three different variations, or do you need to use all three, or is one of these particularly recommended? Would you ever NOT use the alt text and target=top?))

```html
<il-back-to-top />

<il-back-to-top target="top" />

<il-back-to-top alt="Return to the top of the page" />
```

## CSS properties

Name | Default | Description
---- | ------- | -----------
--il-back-to-top-background-color | --il-blue | The background color of the button
--il-back-to-top-position-x | 2em | The position of the button from the right side of the screen
--il-back-to-top-position-y | 2em | The position of the button from the bottom of the screen