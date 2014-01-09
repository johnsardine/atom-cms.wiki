To use the lightbox, add the class `lightbox` to any link inside admin, the href resource will open in the window.

If href is a hash, it will open the content of the html element with that id.

Parameters (added as data-* to the link with the lightbox class)

- width - specify a maximum width for the lightbox
- on-close - specify what happens when closing the lightbox ("reload" makes the source page reload)

Sample

`<a href="http://localhost/mqs/cgbes/admin/dashboard/" data-width="600" class="lightbox">Lightbox</a>`