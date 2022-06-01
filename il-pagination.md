# `<il-pagination>`

(We're moving - check out the new page at https://help.toolkit.illinois.edu/component/pagination/ for the latest.)

## Overview
- **Description:** The pagination component creates a set of links for navigating paged content.
- **Type:** Custom Element
- **Introduced in:** v2.3.0; 9/29/2021
- **Depreciated:** No
- **Dev Codepen:** https://codepen.io/il-toolkit/pen/LYLqrgQ 

### Image
Example image (ver. 2.4, Dec. 8, 2021, more styles are also available at [Examples under Components:Pagination](https://cdn.brand.illinois.edu/toolkit/2/examples/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-pagination.png" alt="Two variations on pagers with numbers, first, and last buttons" width=400px>

## Instructions
### Content
Type | Allowed | Notes
---- | ------- | -----
Custom Elements | None | 
HTML | None | See Recommended Patterns
Slotted Content | None |

### Attributes

Name | Type | Default | Required | Description
---- | ---- | ------- | ---------- | --------------
page | number | 1 | Yes | The current page number
pages | number | 1 | Yes | The total number of pages
param | string | "page" | ??? | The URL paramater that represents the current page
url | string | _current URL_ | ??? | The base URL to be used for creating page links

### Recommended Patterns
This tag should contain: 

- An ID name 
- Which page number you are currently on (in the example below, 3) 
- How many pages in total are in this collection (in the example below, 5) 
```html
<il-pagination id="example" page="3" pages="5"></il-pagination> 
```
