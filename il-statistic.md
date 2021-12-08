# `<il-statistic>`

The Statistic component adds a big number or text item, and surrounds it with smaller text and a source. 

Dev Codepen: https://codepen.io/il-toolkit/pen/GRMqNox

Example image 

## Slots

### Default slot

The text before and after the "big item"

### "stat"

The big item. This should be in an ``<em>`` tag to show emphasis. 

### "source"

A source, which will be set lower than the rest of the text. This should be in a ``<span>`` tag. 

```html
<div>
<il-statistic>
<em slot="stat">#6</em> Overall ranking among undergraduate programs in the U.S.
<span slot="source">U.S. News and World 2021</span>
</il-statistic>
</div>
```

## Attributes

N/A

## Classes

Size of the statistic (il-size-small, il-size-medium (default), il-size-large, il-size-xlarge)

Theme (il-blue-gradient, il-blue, il-white, il-gray)


## CSS Variables

--il-statistic-heading-color - Color of the emphasized text
--il-statistic-text-color - Color of the other text

Note that not all colors will work with all themes, and if you give an invalid combination, it will default to the theme colors. 

## Notes and Usage

This can be used inside the il-formatted class to ensure the HTML inside the component is formatted correctly. 
