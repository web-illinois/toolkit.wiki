# ``<a data-il="accessibility">``

If you add a data-il attribute to an anchor or button, our javascript will update the URL, name, class, and id with the proper information. Any existing URL or inner HTML will be overwritten with the campus information (you can add this if you are concerned that people not using JavaScript will not be able to access this). 

If you add a data-il attribute that does not exist, the anchor or button will be hidden. 

You can add additional classes to the anchor or button, and this javascript will keep this. 

Data-* is from https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/data-*. 

Dev Codepen: https://codepen.io/il-toolkit/pen/vYZYqyz

## Slots

Being a data attribute, there is only the single "slot"

```
<a class="il-button" data-il="accessibility"></a>
```

## Attributes

Name | Type | Default | Description
---- | ---- | ------- | -----------
data-il | _accessibility_ <br> _cookies_ <br> _copyright_ <br> _privacy_ | N/A | Link information. Note that "cookies" should be used with a button only.

### data-il and "cookies"

Note that the cookies _data-il_ sets an ID, so this can only be used once per page (because IDs need to be unique). This is traditionally on the footer. 

## CSS Variables

None