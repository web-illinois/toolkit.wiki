# `<il-header>`

(We're moving! Check out the new documentation at [Help.toolkit Header](https://help.toolkit.illinois.edu/component/header/).)

The header component should be included at the top of every page on your website. It identifies the site, and can contain your site navigation, search form, and other important links.

* **Component Builder** (to create a header using your content): https://builder.toolkit.illinois.edu/prod/header/index.html
* **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/yLbzWJd

Example image (ver. 2.4, Dec. 8, 2021, more styles are also available at [Examples under Components:Header](https://cdn.brand.illinois.edu/toolkit/2/examples/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-header.png" alt="Header part of website with unit title, menu, and search box" width=400px>

## Slots

### Default slot

The default slot is used for site identification, such as a logo or unit wordmark.

```html
<il-header>
  <il-unit-wordmark>
    <h1>College of Education</h1>
  </il-unit-wordmark>
</il-header>
```

### Navigation

The navigation slot should contain the main site navigation.

```html
<il-header>
  <il-nav slot="navigation">
    <il-nav-link href="/about">About Us</il-nav-link>
  </il-nav>
</il-header>
```

### Search

The search slot should contain the site search form.

### Links

The links slot can contain additional important links.

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
view | string | full | The view mode of the header, either "full" or "compact"
compact | string | null | A media query for the compact header view. When this query is true, the header is shown in compact mode. Otherwise it is shown in full mode.
full | string | null | A media query for the full header view. When this query is true, the header is shown in full mode. Otherwise it is shown in compact mode. This attribute is ignored when the compact attribute is present 

## CSS Variables
