# `<il-section-nav>`

The section navigation component provides extended navigation links for a section of a website, organized in a tree-like stucture. Compared to the main navigation, it provides more levels of navigation and more items at a glance, making it easier to browse the contents of a section of a website.

The section navigation is meant to be placed in a sidebar next to the main page content. On smaller screens, it collapsed to a dropdown widget labeled "In This Section".

Dev Codepen: https://codepen.io/il-toolkit/pen/QWveprz

Example image (ver. 2.3, Oct. 5, 2021, [more styles are also available at Examples under Components:Section Navigation](https://cdn.brand.illinois.edu/toolkit/dev/examples/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-section-nav.png" alt="A left-side navigation menu with multiple nested links below it" width=400px>

## Usage

The section navigation contains one area for content. It should contain:
* *A heading* that describes the content of the section, likely the title of the home page of the section. The heading should have the appropriate outline level (H2, H3, etc.) and may contain a link to a page.
* *An unordered list of links* that represent the contents of the site section. There is no hard limit to the levels of nesting for this list, but display issues may occur when exceeding 4 or 5 levels.

### Example

```html
<il-section-nav>
  <h3>
    <a href="#">Programs of Study</a>
  </h3>
  <ul>
    <li>
      <a href="#">Undergraduate Degrees</a>
      <ul>
        <li>
          <a href="#">Animal Sciences Major</a>
          <ul>
            <li>
              <a href="#" id="link">Companion Animal Equine Science Active Page</a>
            </li>
            <li>
              <a href="#">Food Animal Production and Management</a>
            </li>
            <li>
              <a href="#">Science, Pre-Veterinary, and Medical</a>
            </li>
          </ul>
         </li>
         <li>
            <a href="#">Computer Science &amp; Animal Science</a>
         </li>
         <li>
            <a href="#">Some Third Thing</a>
         </li>
      </ul>
    </li>
  </ul>
</il-section-nav>
```

### Current page

Use the `aria-current` attribute to denote the current page.

```html
<a href="http://example.com/about" aria-current="page">About Us</a>
```

### Layout

Use the "section with sidebar" layout component to place a section navigation in a sidebar

```html
<il-section-with-sidebar>
  <il-section-nav slot="sidebar">
    <!-- Section navigation content would go here -->
  </il-section-nav>
  <!-- Main page content would go here -->
</il-section-with-sidebar>
```

```
