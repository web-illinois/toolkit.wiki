# `<il-featuresplit>`

Feature Split widget adds a picture on one side and text with a content background on the other side. This should be used inside the il-formatted class to ensure the HTML inside the widget is formatted correctly. 

Dev Codepen: https://codepen.io/il-toolkit/pen/PomJdrE

## Slots

### Default slot

There is one default slot, which is where the content goes. 

```html
<il-featuresplit background="/toolkit/2.0/examples/_assets/images/hero-bg.jpg" picture="medium" contentbackground="gradient" align="left">
<h3>Student Life</h3>
<p>Animal sciences students extend their learning and career networks beyond
the classroom through internships, judging teams, student organizations, undergraduate research
projects with our faculty, as well as short- and long-term study abroad opportunities all over the world. </p>

<a href="#" class="il-button">Subscribe</a>
<a href="#" class="il-button">Find a departmental advisor</a>
 
</il-featuresplit>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
picture | "portrait" / "small" / "medium" / "large" | medium | The size of the picture. Portrait is the smallest, then small, then medium, then large. 
background | string | none | This is the URL of the background image. This can be a relative path or an absolute path
contentbackground | "gradient" / "solid" / "blue" / "white" / "orange" | gradient | The background of the content. It will change the text of the color based on the background automatically. **Solid** and **blue** are solid blue, **orange** is solid orange, **white** is white, and gradient is a blue gradient. 
align | "left" / "right" | see description | Whether the picture is on the left or right. If you leave this blank, it will do an alternating pattern based on the element directly above it, starting with the picture on the left. 

## CSS Variables

N/A
