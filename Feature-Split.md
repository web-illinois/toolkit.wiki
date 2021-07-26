# `<il-feature-split>`

Feature Split widget adds a picture on one side and text with a content background on the other side. This should be used inside the il-formatted class to ensure the HTML inside the widget is formatted correctly. 

Dev Codepen: https://codepen.io/il-toolkit/pen/PomJdrE

## Slots

### Default slot

There is one default slot, which is where the content goes. 

```html
<il-feature-split background="/toolkit/2.0/examples/_assets/images/hero-bg.jpg" 
     picture="medium" contentbackground="gradient" align="left">
<h3>Career Possibilities</h3>
<p>Whether you see yourself working as a veterinarian or running the family farm, a degree from 
Animal Sciences will provide you with a hands-on education that will help you identify and solve 
the challenges of the future. </p>

<a href="#" class="il-button">Career Possibilities</a>
<a href="#" class="il-button">Internships</a>
 
</il-feature-split>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
picture | _portrait_ <br> _small_ <br> _medium_ <br> _large_ | medium | The size of the picture. Portrait is the smallest, then small, then medium, then large. 
background | string | none | This is the URL of the background image. This can be a relative path or an absolute path
contentbackground | "gradient" / "solid" / "blue" / "white" / "orange" | gradient | The background of the content. It will change the text of the color based on the background automatically. **Solid** and **blue** are solid blue, **orange** is solid orange, **white** is white, and gradient is a blue gradient. 
align | "left" / "right" | see description | Whether the picture is on the left or right. If you leave this blank, it will do an alternating pattern based on the element directly above it, starting with the picture on the left. 

## CSS Variables

N/A
