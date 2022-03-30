# `<il-image-feature>`

(We're moving, and this wiki page is out of date! Check out our new content over at [[https://help.toolkit.illinois.edu/image-feature/]].)

The Image Feature component adds a picture on one side and text with a background on the other side. 

Dev Codepen: https://codepen.io/il-toolkit/pen/PomJdrE

Example image (ver. 2.4, Dec. 8, 2021, more styles are also available at [Examples under Components:Image Feature](https://cdn.brand.illinois.edu/toolkit/2/examples/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-image-feature.png" alt="Large image beside a color block with text and buttons" width=400px>

## Slots

### Default slot

There is one default slot, which is where the content goes. 

```html
<il-image-feature src="/_assets/images/hero-bg.jpg">
<h3>Career Possibilities</h3>
<p>Whether you see yourself working as a veterinarian or running the family farm, a degree from 
Animal Sciences will provide you with a hands-on education that will help you identify and solve 
the challenges of the future. </p>

<a href="#" class="il-button">Career Possibilities</a>
<a href="#" class="il-button">Internships</a>
 
</il-image-feature>
```

```html
<il-image-feature src="/_assets/images/hero-bg.jpg" size="large" align="left" background="solid">
<h3>Career Possibilities</h3>
<p>Whether you see yourself working as a veterinarian or running the family farm, a degree from 
Animal Sciences will provide you with a hands-on education that will help you identify and solve 
the challenges of the future. </p>

<a href="#" class="il-button">Career Possibilities</a>
<a href="#" class="il-button">Internships</a>
 
</il-image-feature>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
size | _portrait_ <br> _small_ <br> _medium_ <br> _large_ | medium | The size of the image. Portrait is the smallest, then small, then medium, then large. 
src | URL | none | This is the URL of the background image. This can be a relative path or an absolute path. If left blank, a white image will appear. 
alt | text | none | This is alternative text for the background image. If this is a decorative image, it can be left blank. 
background | _gradient_ <br> _solid_ <br> _blue_ <br> _white_ <br> _orange_ | gradient | The background of the content. It will change the text of the color based on the background automatically. **Solid** and **blue** are solid blue, **orange** is solid orange, **white** is white, and gradient is a blue gradient. 
align | _left_ <br> _right_ | see description | Whether the picture is on the left or right. If you leave this blank, it will do an alternating pattern based on the element directly above it, starting with the picture on the left. 

## CSS Variables

N/A

## Notes and Usage

This should be used inside the il-formatted class to ensure the HTML inside the component is formatted correctly. 
