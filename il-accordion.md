# ``<div class="il-accordion">``

(We're moving! Check out the new documentation over at [[https://help.toolkit.illinois.edu/accordion/]].)

## Overview

* **Description:** <il-accordion> is a class surrounding the details/summary tag that makes the grouped details / summary work like an accordion. 
* **Type:** CSS class
* **Introduced in:** v2.3.0; 9/29/2021
* **Deprecated?:** No
* **Component Builder**(to see how it works with your own content and images): https://builder.toolkit.illinois.edu/prod/accordion/index.html 
* **Dev Codepen** (to experiment with the code) https://codepen.io/il-toolkit/pen/MWmxJOg
* **Examples of all variations:** TBD 

Example image (Dec. 8, 2021, ver. 2.4, [more styles are also available at Accordion Details](https://cdn.brand.illinois.edu/toolkit/2/examples/stylesheets/accordion/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-accordion.png" alt="Solid accordion, all segments closed, top segment selected" width=400px>

## Instructions

### Content

| Type | Allowed | Notes |
| :--- | :--- | :--- |
| Custom elements |  | See '[CSS Variables](#css-variables)'|
| HTML    | `details` | See '[Recommended Patterns](#recommended-patterns)' |
| Slotted content | NA     | No content needs to be placed in a tag marked 'slot' |

### Attributes

Name | Value | Default | Required | Description
:--- | :--- | :------ | :-------- | :----------
class | _il&#8209;accordion_multiple_ <br> _il&#8209;accordion_ | il&#8209;accordion_multiple | ??? | Whether only one can be open at one time, or if multiple accordion items can be opened at once. 
class | _il&#8209;details-solid_ <br> _il&#8209;details-bordered_ | il&#8209;details-solid | ??? | Whether the summary is a solid gray and the details are white, or everything is white with a blue border


### Recommended Patterns

This is an example of a single accordion item with a solid bar for display, like the first item in the screen shot above. ((Double parentheses)) are used to indicate areas you should edit.
```
<div class="il-accordion il-details-solid">
    <details open="">
        <summary> (( Item title -- this item starts open )) </summary>
        <p> (( Accordion contents here)) </p>
    </details>
</div>
```

This is an example of a multiple item accordion with a solid bar for display, like the entirety of the screen shot above.
```
<div class="il-accordion il-details-solid">
    <details open>
        <summary>
            (( First item title -- this individual item starts open ))
        </summary>
        <p> (( First item information )) </p>
    </details>
    <details>
        <summary>
            (( Second item title -- this item and other items will start closed unless you add 'open' to the details tag ))
        </summary>
        <p> (( Second item information )) </p>
    </details>
</div>

```



## CSS Variables

* --il-details-content: content of the caret when the details is closed
* --il-details-contentopen: content of the caret when the details is opened
* --il-details-image: SVG image of the caret
* --il-details-transform: image transform of the caret
* --il-details-transformopen: image transform of the caret when it is open
* --il-details-marginleft: margin of the items within the details
* --il-details-background: For the solid background, the color of the background
* --il-details-background-hover: For the solid background, the color of the background when the item is focused or hovered over
* --il-details-color: The color of the summary text
 