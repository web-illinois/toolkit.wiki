We're moving! Visit the [[Toolkit Help's Call to Action page|https://help.toolkit.illinois.edu/call-to-action/]] for the latest.

# `<il-call-to-action>`

The Call To Action component adds a colored background with an icon and a text with possible links. 

Dev Codepen: https://codepen.io/il-toolkit/pen/rNGLWVa

Example image 

## Slots

### Default slot

The majority of the information in the call to action

### "icon"

If you have an icon that will show up in the left-hand side, you can put the icon in this slot. 

```html
<il-call-to-action>
<span slot="icon" class="il-icon-line">faq</span>
<h3>Get started today!</h3>
<p>Enroll in a class after you are admitted as a <a href="#">non-degree student</a>.</p>
<p><a href="#" class="il-button">Registration overview</a><a href="#" class="il-button">Accessing email/Compass</a></p>
</il-call-to-action>
```

## Attributes

N/A

## Classes

Alignment of the text (il-left, il-center)

Theme (il-blue-gradient, il-blue, il-white, il-gray)


## CSS Variables

--il-call-to-action-icon-size (defaults to 7rem)

## Notes and Usage

This can be used inside the il-formatted class to ensure the HTML inside the component is formatted correctly. 
