# `<il-search>`

We're moving! Check out the newest documentation at the [help.toolkit site](https://help.toolkit.illinois.edu/search/).

This is a component within the header section

Example image (ver. 2.4, Dec. 8, 2021, more styles are available at [Examples under Components:Search](https://cdn.brand.illinois.edu/toolkit/2/examples/index.html))

![The search box and magnifying glass.](https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-search.png)


Example: 

```html
<il-search slot="search" action="/search/node" method="get" searchname="query"></il-search>
```

## Slots

None. 

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
action | string | '' | The "action" for the form (where the form information is sent to)
label | string | 'Search' | The label for the search
method | string | 'GET' | The method (GET/POST) for the form
placeholder | string | 'Search this site' | The placeholder information in the textbox. 
searchname | string | 's' | What the variable for the search information added will be (?s=xxxxxxxx)