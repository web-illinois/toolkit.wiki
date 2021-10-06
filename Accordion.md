# ``<div class="il-accordion">``

This is a class surrounding the details/summary tag that makes the grouped details / summary work like an accordion. 

Dev Codepen: https://codepen.io/il-toolkit/pen/MWmxJOg

Example image (Oct. 5, 2021, ver. 2.3, [more styles are also available at Accordion Details](https://cdn.brand.illinois.edu/toolkit/dev/examples/stylesheets/accordion/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-accordion.png" alt="Solid accordion, all segments closed, top segment selected" width=400px>

## Slots

Being a class, there is only the single "slot"

```
<div class="il-accordion il-details-solid">
    <details open="">
        <summary> Choose a Program and Specialization (this starts open) </summary>
        <p>While an applicant may apply to several programs, applying to several specializations within the same program is not recommended.</p>
    </details>
</div>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
class | _il&#8209;accordion_multiple_ <br> _il&#8209;accordion_ | il&#8209;accordion_multiple | Whether only one can be open at one time, or if multiple accordion items can be opened at once. 
class | _il&#8209;details-solid_ <br> _il&#8209;details-bordered_ | il&#8209;details-solid | Whether the summary is a solid gray and the details are white, or everything is white with a blue border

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
 