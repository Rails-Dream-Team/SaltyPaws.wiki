### Fri Aug 28
_Just some Roberto knowledge being dropped_

**Nav**
 - looks awesome - very unobtrusive, which is great

**Login**
 - background of login form should be white
 - play around with making the button full width
 - improve vertical spacing between elements
 - change the placeholder text for the password (placehold <> label, ideally)

**User Profile**
 - remove border from `user__infoHeader` class and only use left, right, bottom border for `user__infoContent` (no top border)
 - repeat ^ for other boxes on the page
 - remove colons from header bars (currently blue-background-items)
 - since the image/name appear centered, probably should center 'member since' as well.
 - add some more spacing between the content of the boxes and their borders.

**Msg Boards**
 - wrap each tile in a div, set width to 33.3333%
 - adjust margins & padding for index and board header to maintain left-edge alignment (some offset of index will be required)
 - more space needed between the tiles, for sure
 - remove the hr and add some margin on the bottom of the header (~40px at large widths)
 - topic title (on board show):
    - the ellipsis weren't appearing, because they don't work on multi-line with overflow. limit title to single line using `whitespace: nowrap`, add the ellipsis back, and add a line-height (which will center the text within the div)

**Index**
 - add space between paragraphs and the buttons (bottom margin on content?)

**Admin**
 - mentioned we were using activeadmin in passing, and RoRo suggested we work on that and possible feature it in the demo

---

### Wed Aug 26
_First Faux-Demo_

**Global**
 - everything left align
 - lighten all backgrounds, as the green is too dark
   - can use it as a trim/accent color
 - buttons are too subdued, need to be "big and shiny"

**Login Page**
 - experiment with `display:  table cell` to get the alignment right
 - again, left align all the things (and add padding)
 - button (make it "big and shiny")

**Index**
 - again, text needs to be left aligned
 - for links on a dark background (ie: nav) change the hover color to white
   - or just don't have them on a dark background
 - change the text color to not be 000
 - make use of significant whitespace

**Board**
 - again, lighten the background to be white (or nearly-so)
 - keep the tiles light, and add `box-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);`
 - use a small border radius (ie 2px)

**Footer**
 - with the dark grey, it's detracting from the content of the page
   - want it to just fade into the background
 - change to white background
 - change text color to a lighter grey
