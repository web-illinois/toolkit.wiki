# `<il-search>`

This is a component within the header section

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