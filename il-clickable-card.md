# `<il-clickable-card>`

Groups an image, link, and text into a nice looking accessible card. The image will be on top, and the text underneath. The entire component will act as a link.  

Dev Codepen: https://codepen.io/il-toolkit/pen/XWgBzzX

Example image (Oct. 5, 2021, v. 2.3, [more styles are also available at Clickable Card Details](https://cdn.brand.illinois.edu/toolkit/dev/examples/components/clickable-card/default/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-clickable-card.png" alt="Image followed by headline and text within a clickable card enclosure" width=400px>


## Slots

### Header

The header slot contains the text that would be spoken as part of the link. It should be the heading area and should be a heading tag. 

### Default slot

The default slot contains HTML that will be displayed under the heading. You can add HTML of your choice here. Do not include additional anchor tags, as that is confusing. 

```html
<il-clickable-card src="/toolkit/dev/examples/_assets/images/hero-bg.jpg" href="https://www.example.com">
   <h3 slot="header">Student Life</h3>
   <p>Animal sciences students extend their learning and career networks beyond the classroom through internships, judging teams, student organizations, undergraduate research projects with our faculty, as well as short- and long-term study abroad opportunities <strong>all over the world</strong>. </p>
</il-clickable-card>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
src | string | none (required) | The image src. Can be a relative or absolute path. 
href | string | none (required) | The link href. Can be a relative or absolute path. 
background | _white_ <br> _blue_  | _white_ | The background of the are where the text is. Blue is a blue background with white text, white is a white background with orange and near-black text. 
width | string | none | The width of the card. This is in standard CSS size notation (pixels, percentage, em, rem, vh, vw). If this is omitted, it will be the full width of the containing item.
alt | string | none | Alternate text for the image. Under most circumstances, this can be left blank. 

## CSS Variables

--il-clickable-card-image-filter: This allows you to add a hover / focus filter on the image. See https://developer.mozilla.org/en-US/docs/Web/CSS/filter for possible filters. 

## Notes and Usage

This should be placed inside an .il-formatted tag. This wraps the card in an `<article>` tag. 

If the "header" slot is not filled out, there will be an invisible link added to allow screen readers to access this and to give it a tab stop. The link will be the alt text of the component. 