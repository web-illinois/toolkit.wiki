# `<il-breadcrumbs>`

Provides a collection of breadcrumbs that show the current position in the site and let the visitor navigate up the page hierarchy.

## Slots

The breadcrumbs component contains only one content slot.

### Default slot

The default slot contains the list of page breadcrumbs, represented by [il-breadcrumb](Breadcrumb) components. They are ordered from least specific to most specific. The first item should be the site home page. The last item should be the current page.

```html
<il-breadcrumbs>
  <il-breadcrumb home href="/" />
  <il-breadcrumb href="/academics">Academics</il-breadcrumb>
  <il-breadcrumb href="/academics/graduate">Graduate programs</il-breadcrumbs>
  <il-breadcrumb current>Degree programs</il-breadcrumbs>
</il-breadcrumbs>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
title | string | "You are here" | The heading for the breadcrumbs section, provided for accessibility purposes.