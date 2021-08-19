# `<il-hero>`

The hero component is used at the top of major site pages.

Dev Codepen: https://codepen.io/il-toolkit/pen/NWjQpyO

## Slots

This component has one default content slot.

### Default slot

The default content slot contains a title and an optional list of links.

```html
<il-hero>
   <h1>Department of Chemistry</h1>
   <ul>
      <li><a href="apply">Apply</a></li>
      <li><a href="contact">Contact</a></li>
  </ul>
</il-hero>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
align | string | "center" | Specifies how the text should be aligned within the component. Can be any combination of "center", "left", "right", "top", and "bottom".
color | string | "blue" | The color scheme of the component. Can be either "blue" (blue background with orange buttons) or "orange" (orange background with blue buttons)
background | string | null | The URL of an image to be used as the background of the component.