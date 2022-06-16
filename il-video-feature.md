# `<il-video-feature>`

We're moving - check out the new docs at https://help.toolkit.illinois.edu/component/video-feature/ .

The Video Feature component adds an externally-hosted video on one side and text with a background on the other side. 

Dev Codepen: https://codepen.io/il-toolkit/pen/qBjgYGa

Example image (ver. 2.4, Dec. 8, 2021, more styles are also available at [Components:Video feature](https://cdn.brand.illinois.edu/toolkit/2/examples/components/video-feature/default/index.html))
<br>
<img src="https://raw.githubusercontent.com/web-illinois/toolkit/main/documentation-images/components-reference/il-video-feature.png" alt="A video of President Obama next to a blue field with text and buttons" width=400px>


## Slots

### Default slot

There is one default slot, which is where the content goes. 

```html
<il-video-feature src="https://mediaspace.illinois.edu/media/t/1_0o2ypqvp">
<h3>Career Possibilities</h3>
<p>Whether you see yourself working as a veterinarian or running the family farm, a degree from 
Animal Sciences will provide you with a hands-on education that will help you identify and solve 
the challenges of the future. </p>

<a href="#" class="il-button">Career Possibilities</a>
<a href="#" class="il-button">Internships</a>
 
</il-video-feature>
```

```html
<il-video-feature src="https://youtu.be/dQw4w9WgXcQ" size="large" align="left" background="solid">
<h3>Career Possibilities</h3>
<p>Whether you see yourself working as a veterinarian or running the family farm, a degree from 
Animal Sciences will provide you with a hands-on education that will help you identify and solve 
the challenges of the future. </p>

<a href="#" class="il-button">Career Possibilities</a>
<a href="#" class="il-button">Internships</a>
 
</il-video-feature>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
size | _small_ <br> _medium_ <br> _large_ | medium | The size of the video. Small is the smallest, then medium, then large. 
src | URL | none | This is the URL of the video. This needs to be a link or an embed link to youtube, mediaspace, or vimeo. 
background | _gradient_ <br> _solid_ <br> _blue_ <br> _white_ <br> _orange_ | gradient | The background of the content. It will change the text of the color based on the background automatically. **Solid** and **blue** are solid blue, **orange** is solid orange, **white** is white, and gradient is a blue gradient. 
align | _left_ <br> _right_ | see description | Whether the video is on the left or right. If you leave this blank, it will do an alternating pattern based on the element directly above it, starting with the video on the left. 

## CSS Variables

N/A

## Notes and Usage

This should be used inside the il-formatted class to ensure the HTML inside the component is formatted correctly. This code is based off the image-feature component. 

The video will scale to a 16:9 ratio if used in a mobile format or in an ultra-wide monitor. 
