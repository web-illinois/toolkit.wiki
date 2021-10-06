# `<il-pagination>`

The pagination component creates a set of links for navigating paged content.

Dev CodePen: https://codepen.io/il-toolkit/pen/LYLqrgQ

Example image (ver. 2.3, Oct. 5, 2021, [more styles are also available at Examples under Components:Pagination](https://cdn.brand.illinois.edu/toolkit/dev/examples/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-pagination.png" alt="Two variations on pagers with numbers, first, and last buttons" width=400px>


## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
page | number | 1 | The current page number
pages | number | 1 | The total number of pages
param | string | "page" | The URL paramater that represents the current page
url | string | _current URL_ | The base URL to be used for creating page links