We're moving! Check out the [[Help.Toolkit Breadcrummbs page|https://help.toolkit.illinois.edu/breadcrumbs/]] for the latest.

# `<il-breadcrumbs-page>`

## Overview
- **Description:** An individual breadcrumb (among a collection of them) which shows the current position in the site and lets the visitor navigate up the page hierarchy. il-breadcrumbs is the containing unit, and individual pages are listed with il-breadcrumbs-page items.
- **Type:** Custom Element
- **Introduced in:** v2.3.0; 9/29/2021
- **Depreciated:** No
- **Component Builder** (to see how it works with your own content and images): https://builder.toolkit.illinois.edu/prod/breadcrumbs-page/index.html
- **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/BaRXRNM 


### Image
Example image (ver. 2.4, Dec. 8, 2021), more examples are available at [Breadcrumbs](https://cdn.toolkit.illinois.edu/2/examples/components/breadcrumbs/index.html):

![Four linked breadcrumbs separated by chevrons](https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-breadcrumbs.png)

## Instructions
### Content
Type | Allowed | Notes
---- | ------- | -----
Custom Elements | None | il-breadcrumbs-page items should only be used within an il-breadcrumbs container
HTML | None | See Recommended Patterns
Slotted Content | None | Nothing needs to be placed inside a ‘slot’ element 

### Attributes
Name | Value | Default | Required | Description
---- | ----- | ------- | -------- | -----------
href | Relative or Absolute Path | No Default | Yes | The location this particular breadcrumb is linked to
title | Test string | No default | Yes | The text displayed to people viewing the breadcrumb (ideally, the page title) 
current page | 'current' | No default | On one page | Use the word ‘current’ to indicate which page you are on (which should be the last of the string of breadcrumbs) 

### Recommended Patterns
Items within the list are ordered from least specific (the site home page) to most specific (the particular page you are on right now).  

```html
<il-breadcrumbs> 

  <il-breadcrumbs-page home href="/" /> 

  <il-breadcrumbs-page href="/academics">Academics</il-breadcrumb> 

  <il-breadcrumbs-page href="/academics/graduate">Graduate programs</il-breadcrumbs> 

  <il-breadcrumbs-page current>Degree programs</il-breadcrumbs> 

</il-breadcrumbs> 
```

## Notes
- This can be placed inside an .il-formatted tag but it does not have to. il-breadcrumbs creates a labelled nav tag so this is also not needed. 
