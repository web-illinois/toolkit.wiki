# `<il-section-nav>`

The section navigation component is a sidebar that can be added for additional navigation (either sibling pages, or child pages). In a mobile view, it collapses to a dropdown. 

Dev Codepen: https://codepen.io/il-toolkit/pen/QWveprz

Example image (ver. 2.3, Oct. 5, 2021, [more styles are also available at Examples under Components:Section Navigation](https://cdn.brand.illinois.edu/toolkit/dev/examples/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-section-nav.png" alt="A left-side navigation menu with multiple nested links below it" width=400px>

## Slots

### Default slot

The default slot is used for site navigation. It should contain a properly nested heading (most likely h3 -- h2 is reserved for "In This Section") and a list of links. 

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

## Attributes

None

## CSS Variables

None

## Notes and Usage

This can be placed inside or outside the il-formatted class. 

This is automatically placed in a `<nav>` element to inform assistive technology that this is a navigation structure. 

There are several helper classes that can be placed around this to ensure that information is padded correctly. 

```html
<div class="il-main il-content-with-section-nav section-nav-example">
  <div class="il-section-nav">
    <il-section-nav>
...
    </il-section-nav>
  </div>
  <main class="il-content il-formatted">
...
  </main>
</div>
```

See https://cdn.brand.illinois.edu/toolkit/dev/examples/pages/aces-research-safety/index.html for more information. 