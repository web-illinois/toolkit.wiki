The toolkit layout system makes it easy to create pages and arrange components into custom layouts. 

## Creating pages

The outermost part of a layout is the page object. You can create a new page simply by wrapping content in an `<il-page>` element:

````html
<il-page>

  <h1>My new page</h1>

  <p>A very simple page using the toolkit layout system</p>

</il-page>
````

The page component has content slots for the page header and footer:

````html
<il-page>

  <il-header slot="header">
    <!-- Place your header content here -->
  </il-header>

  <!-- Place the content of your page here -->

  <il-footer slot="footer">
    <!-- Place your footer content here -->
  </il-footer>

</il-page>
````
