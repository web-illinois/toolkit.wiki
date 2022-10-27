Welcome to the toolkit wiki!

The sidebar to the right has a list of components and how to use them. The sidebar also has common resources and a description of the CDN. 

## Helpful links

* [Examples](https://dev.toolkit.illinois.edu/latest/examples/index.html): This includes screenshots and real-life examples, pulling from the dev code.
* [Codepen](https://go.illinois.edu/webtoolkit-codepen): This allows you to add your own content and see how it works, also pulling from the dev code. You can also access [the entire il-toolkit codepen](https://codepen.io/il-toolkit), which also has the minor production versions.

## Latest release information

See [the Releases page](https://github.com/web-illinois/toolkit/releases) for the latest updates.

## Notes 
### 10/27/2022
We're now up to release 2.13. See [the Releases page](https://github.com/web-illinois/toolkit/releases) for the latest updates.

### 05/27/2022
Version 2.8.0 is released.  

This release contains:
* Adjust hero text shadow 
* Issue where page title is overlapping over menu navigation
* Button borders do not change over hover or focus (to prevent a "shrink" illusion when hovered over over white background)
* Added a "il-wp-block-editor-content" class that when combined with "il-formatted", it won't force the :first-child to be flush against the previous element. 

### 04/26/2022
Version 2.7.3 is released, and minor version 2.7 has been upgraded to 2.7.3

This release contains: 
* Fixed issue where il-section-nav does not collapse / expand when moving around inside il-section-with-sidebar
* Added right border on unstyled tables

### 04/14/2022
Version 2.7.2 is released, and minor version 2.7 has been upgraded to 2.7.2

This release contains: 
* Fixed a bug where tables would overflow the available space when placed inside accordions

### 03/31/2022
Version 2.7.1 is released, and minor version 2.7 has been upgraded to 2.7.1

This release contains: 
* A bug where hover/focus was not displayed on visited links
* Cleanup on the image and video feature

### 03/04/2022
Version 2.7.0 is released, and major version 2 has been upgraded to 2.7.0

This release contains: 
* Cleanup for components
* Fixes for clickable card margin
* Clean up how images are handled in clickable cards and image features

### 02/15/2022

Version 2.6 has been pushed to 2.6.1, and major version 2 has been upgraded to 2.6.1.

This release contains:
* Update copyright date
* Fix button colors if visited link and inside "il-formatted" class

Because this is just a patch upgrade, the codepen collection and toolkit builder has not changed. Codepen is available at https://codepen.io/collection/xKOVye and the toolkit builder is at https://builder.toolkit.illinois.edu/.

### 02/08/2022

Version 2.6 (2.6.0) is up and running, and major version 2 has been upgraded to 2.6.0. 

This release contains:
* il-page-title, a new component that has faded text over an image.
* an overlay feature to il-image-feature.
* formatting issue fixes
* minor bug fixes and API enhancements

Part of this update includes revising the codepen. We're not going to keep older version of the codepen out there -- instead, we're going to have one version that reflects the major version ("2"). The codepen collection is at https://codepen.io/collection/xKOVye. 

### 12/09/2021

Version 2.4 (2.4.1) is up and running, and major version 2 has been upgraded to 2.4.1. We do not speak of 2.4.0. Seriously, 2.4.0 died on arrival due to a faulty deploy script, so I did a hotfix and immediate upgrade to 2.4.1. Several new enhancements, which include: 
* Statistics widget
* Call to action widget
* Layout components and tweaking layout
* Color changes
* Adding toolkit styles, depreciating "color" and "align" with hero component
* Misc. bug fixes

Version 2.4 links: 
* Examples: https://cdn.brand.illinois.edu/toolkit/2.4/examples/index.html or https://cdn.toolkit.illinois.edu/2.4/examples/index.html
* Codepen: https://codepen.io/collection/xKOVye

### 10/25/2021

Version 2.3 (2.3.1) is up and running, and major version 2 has been upgraded to 2.3.1. No new enhancements. Fixes:
* Clickable cards, image feature, video feature -- has a default to ensure that all cards/features in a flex or grid will fill to the bottom and not be ragged, There is a CSS variable if it needs to change. 
* Accordion -- If there are <detail> tags that aren't direct siblings of each other, it will still respect the ".il-accordion" class and will collapse correctly (example: `<div class="il-accordion"><div><details>...</details></div><div><details>...</details></div></div>`)
* Accordion -- if there are nested accordions, the chevron indicator will display correctly. 
* Accordion -- if printed, it will expand all <detail> tags.
* Clickable cards -- does not fire an onclick event if the href is not filled in (to help with back-end editing screens).

### 9/29/2021

Version 2.3 (2.3.0) is up and running, and major version 2 has been upgraded to version 2.3. 
* Examples: https://cdn.brand.illinois.edu/toolkit/2.3/examples/index.html
* Codepen Collection: https://codepen.io/collection/pgooVV

### 9/1/2021

Version 2.2 is up and running, and major version 2 has been upgraded to version 2.2.
* Examples: https://cdn.brand.illinois.edu/toolkit/2.2/examples/index.html
* Codepen: https://codepen.io/collection/jbWVkJ

### 8/9/2021

Version 2.1 (2.1) is up and running, and major version 2 has been upgraded to version 2.1.
* Examples: https://cdn.brand.illinois.edu/toolkit/2.1/examples/index.html
* Codepen: https://codepen.io/collection/kNYJOK

### 7/23/2021

Version 2 (2.0.0) is up and running. You can see examples of them at https://cdn.brand.illinois.edu/toolkit/2.0/examples/index.html