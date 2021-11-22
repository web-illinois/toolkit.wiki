# `<il-breadcrumbs>`

Provides a collection of breadcrumbs that show the current position in the site and let the visitor navigate up the page hierarchy.

Dev Codepen: https://codepen.io/il-toolkit/pen/BaRXRNM

Example image (ver. 2.3, Oct. 5, 2021):

![Four linked breadcrumbs separated by chevrons](https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-breadcrumbs.png)

## Slots

The breadcrumbs component contains only one content slot.

### Default slot

The default slot contains the list of page breadcrumbs, represented by [il-breadcrumbs-page](il-breadcrumbs-page) components. They are ordered from least specific to most specific. The first item should be the site home page. The last item should be the current page.

```html
<il-breadcrumbs>
  <il-breadcrumbs-page home href="/" />Home</il-breadcrumbs-page>
  <il-breadcrumbs-page href="/academics">Academics</il-breadcrumbs-page>
  <il-breadcrumbs-page href="/academics/graduate">Graduate programs</il-breadcrumbs-page>
  <il-breadcrumbs-page current>Degree programs</il-breadcrumbs-page>
</il-breadcrumbs>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
title | string | "You are here" | The heading for the breadcrumbs section, provided for accessibility purposes.

## Notes and Usage

This can be placed inside an .il-formatted tag but it does not have to. This creates a labelled `<nav>` tag so this is also not needed. 