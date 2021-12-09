# `<il-breadcrumbs>`
## Overview
- **Description:** Provides a collection of breadcrumbs that show the current position in the site and let the visitor navigate up the page hierarchy. il-breadcrumbs is the containing unit, and individual pages are listed with il-breadcrumbs-page items.
- **Type:** Custom Element
- **Introduced in:** v2.3.0; 9/29/2021
- **Depreciated:** No
- **Component Builder** (to see how it works with your own page links): https://builder.toolkit.illinois.edu/prod/breadcrumbs/index.html
- **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/BaRXRNM


### Image
Example image (ver. 2.4, Dec. 8, 2021), more examples are available at [Breadcrumbs](https://cdn.toolkit.illinois.edu/2/examples/components/breadcrumbs/index.html):

![Four linked breadcrumbs separated by chevrons](https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-breadcrumbs.png)

## Slots

The breadcrumbs component contains only one content slot.

### Default slot

The default slot contains the list of page breadcrumbs, represented by [il-breadcrumbs-page](il-breadcrumbs-page) components. They are ordered from least specific to most specific. The first item should be the site home page. The last item should be the current page.


## Instructions
### Content
Type | Allowed | Notes
---- | ------- | -----
Custom elements | il-breadcrumbs-page | See Recommended Patterns
HTML | None | The only items within il-breadcrumbs should be il-breadcrumbs-page items. il-breadcrumbs-page syntax is discussed on its own page. 
Slotted Content | None | Nothing needs to be placed inside a ‘slot’ element 

### Attributes

Name | Type | Default | Required | Description
---- | ---- | ------- | --------- | ------------ 
title | string | "You are here" | Yes | The heading for the breadcrumbs section, provided for accessibility purposes.
### Recommended Patterns
Items within the list are ordered from least specific (the site home page) to most specific (the particular page you are on right now). 
```html
<il-breadcrumbs>
  <il-breadcrumbs-page home href="/" />Home</il-breadcrumbs-page>
  <il-breadcrumbs-page href="/academics">Academics</il-breadcrumbs-page>
  <il-breadcrumbs-page href="/academics/graduate">Graduate programs</il-breadcrumbs-page>
  <il-breadcrumbs-page current>Degree programs</il-breadcrumbs-page>
</il-breadcrumbs>
```
## Notes and Usage

This can be placed inside an .il-formatted tag but it does not have to. This creates a labelled `<nav>` tag so this is also not needed. 