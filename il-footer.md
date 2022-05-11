 # `<il-footer>`

(We're moving! Check out the latest at https://help.toolkit.illinois.edu.)

## Overview
- **Description:** The footer component should be included at the bottom of every page of your website. It identifies the unit that administers the site, and can contain multiple sets of links and additional information.
- **Type:** Custom Element
- **Introduced in:** v2.3.0; 9/29/2021
- **Depreciated:** No
- **Component Builder** (to assemble a footer using your own site content): https://builder.toolkit.illinois.edu/prod/footer/index.html
- **Dev Codepen** (to experiment with all the code): https://codepen.io/il-toolkit/pen/XWgBzzX


### Image
Example image (ver. 2.4, Dec. 8, 2021, more styles are also available at [Examples under Components:Footer](https://cdn.brand.illinois.edu/toolkit/2/examples/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-footer.png" alt="Footer region of website with address on left and customizable columns on right" width=400px>

## Instructions
### Content
Type | Allowed | Required | Notes
---- | ------- | -------- | -----
Custom Elements | None | | 
HTML | Any block-level HTML | | See Recommended Patterns
Slotted Content | contact | Required | Contains address, phone, and email information.   slot=”contact” is placed on a div with the CSS style il-footer-contact uofi_address. 
Slotted Content | social | Optional | Contains social media links that will be parsed to show the appropriate site icons. slot=”social” is placed on a div  following the contact slot, with the CSS style il-footer-social 
Slotted content | parent | Optional | Contains links to additional parent sites not covered in the header, if any. slot=”parent” is placed on a <div>  following the contact and/or social slots, with the CSS style il-footer-parent 
Slotted Content | links | Required | Standard footer links including copyright, privacy policy, accessibility, and others. College bylaws and site logins may also be found here. slot=”links” is placed on the last <div>  on the page, with the CSS style il-footer-links 
### Attributes
The il-footer tag has no attributes
### Recommended Patterns
Replace the items in ((double parentheses)) with your own content. 
```html
<il-footer> 

  <div slot="contact" class="il-footer-contact uofi_address"> 

    <p><a href="((your link))" id="link-1">((Your site name))</a></p> 

    <p>((Your building name))</p> 

    <p>((Your building street address))</p> 

    <p>((Your city, state, zip))</p> 

    <p>((Your phone))</p> 

    <p>Email: <a href="mailto:((your contact email))">((your contact email))</a></p> 

  </div>  <div slot="social" class="il-footer-social"> 

    <ul> 

      <li><a href="((your Instagram URL))"></a></li> 

      <li><a href="((your Facebook URL))"></a></li> 

      <li><a href="((your Twitter URL))"></a></li> 

      <li><a href="((your YouTube URL))"></a></li> 

      <li><a href="((your LinkedIn URL))"></a></li> 

    </ul> 

  </div> 

  <div slot="parent" class="il-footer-parent"> 

    <p><a href="((some parent site URL))">((the parent site name))</a></p> 

    <p><a href="((another parent site if you have one))">((another parent site URL, repeat if you need more))</a></p> 

  </div> 

  <div class="il-footer-navigation"> 

    <div class="il-footer-navigation-column"> 

      <nav aria-label="Campus Footer Links"> 

        <h2>((Name your category, for example Departmental Resources))</h2> 

        <ul> 

          <li><a href="((page link))">((First resource))</a></li> 

          <li><a href="((page link))">((Second resource – repeat as needed))</a></li> 

        </ul> 

      </nav> 

      <nav aria-label="Campus Footer Links 2"> 

        <h2>((Name your next category, for example College Resources))</h2> 

        <ul> 

          <li><a href="((page link))">((First resource))</a></li> 

          <li><a href="((page link))">((Second resource – repeat as needed))</a></li> 

        </ul> 

      </nav> 

    </div> 

    <div class="il-footer-navigation-column"> 

      <nav aria-label="Campus Footer Links 3"> 

        <h2>((Another resource category if you need it))</h2> 

        <ul> 

          <li><a href="((page link))">((First resource))</a></li> 

          <li><a href="((page link))">((Second resource – repeat as needed))</a></li> 

        </ul> 

      </nav> 

      <nav aria-label="Campus Footer Links 4"> 

        <h2>((Another resource category if you need it))</h2> 

        <ul> 

          <li><a href="((page link))">((First resource))</a></li> 

          <li><a href="((page link))">((Second resource – repeat as needed))</a></li> 

        </ul> 

      </nav> 

    </div> 

  </div> 

 

  <nav slot="links" class="il-footer-links"> 

    <h2 class="il-invisible">Additional links</h2> 

    <ul> 

      <li><button id="ot-sdk-btn" class="ot-sdk-show-settings">About Cookies</button></li> 

      <li><a href="https://www.vpaa.uillinois.edu/resources/web_privacy">Privacy Policy</a></li> 

      <li><a href=”https://illinois.edu/resources/website/copyright.html”>&#169; 2022 University of Illinois Board of Trustees</a></li> 

      <li><a href=”https://illinois.edu/resources/website/accessibility.html”>Accessibility</a></li> 

      <li><a href=”((Your privacy statement, if you have one))”>Privacy Statement</a></li> 

 

      <li><a href="((Your college bylaws link, if you have them))">College Bylaws</a></li> 

      <li><a href="((Your site’s login link))">Login</a></li> 

    </ul> 

  </nav> 

 

</il-footer> 
```
## CSS Variables
- il-footer-contact uofi_address: Formats the address block, including street location, phone, and email. 

- il-footer-social: Formats the social media links, if any 

- il-footer-parent: Formats the parent site links, if any 

- il-footer-navigation: Defines the remaining space in the footer as dedicated to navigation. Encloses the il-footer-navigation-column and nav tag areas. 

- il-footer-navigation-column: Defines a column group within the footer navigation area. We recommend no more than three columns in the footer area. 

## Notes
- Additional less structured content can be placed in <div> tags before the links slot but after the address, social, and/or parent slots. The code example above includes four pods of such additional content; you can use all or none of those. 
