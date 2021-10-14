# `<il-back-to-top>`

The back-to-top component provides a button which takes the visitor to the top of the page.

Example image (version 2.3, Oct. 5, 2021)

![The Back to Top arrow appears when you have scrolled down a page.](https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-back-to-top.png)

```html
<il-back-to-top />

<il-back-to-top target="top" />

<il-back-to-top alt="Return to the top of the page" />
```

## Slots

This component has no content slots.

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
target | string | null | The ID of the element which represents the top of the page. If provided, the page will scroll to this element.
alt | string | "Back to top" | The accessible text label of the button

## CSS properties

Name | Default | Description
---- | ------- | -----------
--il-back-to-top-background-color | --il-blue | The background color of the button
--il-back-to-top-position-x | 2em | The position of the button from the right side of the screen
--il-back-to-top-position-y | 2em | The position of the button from the bottom of the screen