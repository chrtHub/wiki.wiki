
### [CSS Positions](https://www.youtube.com/watch?v=jx5jmI0UlXU)
* `static` - default, follows document flow
* `relative` - renders element "relative" to `static` position using `top`/`right`/`bottom`/`left` offsets
  * element retains its position in the document flow
  * commonly used to render a `child` as `absolute` by rendering the `parent` as `relative` with no offsets (unless desired)
* `absolute` - renders element relative to the first non-`static` (a.k.a. "positioned") parent using `top`/`right`/`bottom`/`left` offsets
  * element is removed from the document flow
* `fixed` - renders element relative to the window or viewport using `top`/`right`/`bottom`/`left` offsets
  * element is removed from the document flow
* `sticky` - renders element as `relative` until it reaches a specific boundary, then rendering as `fixed` using `top`/`right`/`bottom`/`left` offsets
  * element is in the document flow until it is rendered as `fixed`

### [CSS Displays](https://www.youtube.com/watch?v=Qf-wVa9y9V4)
* `block` - start on a new line and take up full width of parent container
  * can have specific width, height, padding, and margins
* `inline` - do not start on new line, take up only as much width as necessary
  * cannot have specific width, height, padding, and margins
* `inline-block` - do no start on a new line, but can have specific width, height, padding, and margins
* `grid` - generates a "grid" container in which "grid items" (children) are laid out in a 2D grid with rows and columns
* `flex` - generates a "flex" container in which "flex items" (children) are laid out along a main axis
* `contents` - pass styles from element's parent to element's children
* `table` - used to create table-like layouts, mimicking the behavior of `<table>`, `<tr>`, `<td>`, etc. 
* `none` - not shown in document, doesn't take up any space

## Topics
* Flexbox
* CSS Grid
* Fixed
* Relative
* inset
* Overflow
* Overscroll