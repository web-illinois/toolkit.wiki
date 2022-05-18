# `<il-hero>`

We're moving - check the latest documentation at [https://help.toolkit.illinois.edu/component/hero-image/](https://help.toolkit.illinois.edu/component/hero-image/).

The hero component is used at the top of major site pages.
* **Component Builder** (to create a hero block with your own image and text): https://builder.toolkit.illinois.edu/prod/hero-image/index.html
* **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/NWjQpyO

Example image (ver. 2.3, Oct. 5, 2021, [more styles are also available at Examples under Components:Hero](https://cdn.brand.illinois.edu/toolkit/dev/examples/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-hero.png" alt="Large image with white headline text and three buttons" width=400px>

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
alt | string | "" | Optional alt text for the hero image (see note).
color | string | "blue" | The color scheme of the component. Can be either "blue" (blue background with orange buttons) or "orange" (orange background with blue buttons)
background | string | null | The URL of an image to be used as the background of the component.

## Alt text

For the most part information in the hero component is provided by the text, with the background image being decorative in nature. In these cases, it is not necessary to provide alt text for the image, as it would be additional noise that would interfere in orienting visitors to the page that just loaded.

In cases where the image provides additional information that is important to users, the alt text attribute should be used to provide this information to blind visitors.