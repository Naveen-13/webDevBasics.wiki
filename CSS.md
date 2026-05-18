## 1. CSS Cascading
<img width="1919" height="1076" alt="image" src="https://github.com/user-attachments/assets/e057b74d-0b1a-4f52-836d-1834a72c0a5d" />

## 2. Combining CSS Selectors:
### a) Groups (Applies to both selectors)
selector, selector{
}

    h1, h2{
      color: black;
    }

### b) child (The next selector will be child. This is more specific than the descendant selector. It only selects elements that are immediate children of a parent.)
 selector > selector {}

### C) Descendant (descendant it works like ancestor descendant. It selects all elements that are inside a specified element, no matter how deeply nested they are.)
selector selector {}

### d) Chaining 
selectorselector{}

    h1#id.class1{
      color: black;
    }

## 3. CSS Postioning

a) static : this is the default postion

b) Relative : element is positioned relative to its original normal position. we can apply properties like top, left, right, bottom

c) Absolute: The element is removed from the normal flow and positioned relative to its nearest "positioned" ancestor (any parent with a position other than static).

d) Fixed: The element is removed from the flow and positioned relative to the viewport (the browser window).

Behavior: It stays in the exact same spot even when you scroll the page.

Common Use: Navigation bars or "Back to Top" buttons.

## 4. CSS Display Properties

### a). display: block
Block elements start on a new line and take up the full width available, stretching to the left and right as far as they can.

### b). display: inline
Inline elements do not start on a new line. They only take up as much width as necessary for their content.

### c). display: inline-block
This is a hybrid of the two. It stays "in-line" (doesn't start a new line), but it behaves like a "block" in terms of styling.

### d). display: none
This completely removes the element from the page.

### e). float: left
While it was once the primary way to build entire layouts, it is now mostly used for wrapping text around images. other values are right

### f). clear: both 
Ensures the element sits below all floated elements. other values are right, left

    <div>	Block	Takes up the full width; starts on a new line.
    <p>	Block	Takes up the full width; starts on a new line; has default margins.
    <span>	Inline	Only takes up as much width as its content; stays on the same line.
    <img>	Inline-Block*	Sits on the same line (inline) but allows you to set width/height (block).

## 5. Media Queries
It will target 680px and below it 

        @media (max-width: 680px) {
          h1 {
            font-size: 3.5rem;
            text-align: center;
          }
        }

and min-width targets given value and its above size 

        @media (min-width: 1200px) {
          h1 {
            font-size: 3.5rem;
            text-align: center;
          }
        }

min and max combined

        @media (min-width: 660px) and (max-width: 1200px) {
          h1 {
            font-size: 3.5rem;
            text-align: center;
          }
        }


## 6. Flexbox
Flexbox (Flexible Box Layout) is a 1D (one-dimensional) layout model. Think of it as a "smart container" that knows how to distribute space among its children.

Flexbox works on a parent-child relationship.
Flex Container: The parent element where you apply display: flex;
Flex Items: All direct children of that container.

    Property	        Applies to	Controls
    display: flex	Parent	       Activates Flexbox other are inline-flex, inline, block etc
    flex-direction	Parent	       Row or Column layout
    flex-basis	        Child	       How much an item expands 100px
    order
    flex-wrap
    justify-content
    align-items       parent
    align-self        child
    align-content     parent          this will only work if flex-wrap : wrap property is ON
    flex-grow         child
    flex-shrink       child
    text-align

## 7. Flex Sizing(Grow & Shrink)
How flex sizing works is based on priority list (Content width > width > flex-basis > min-width/max-width)

by default flex-grow is OFF and by default the flex-shrink is ON and the item will grow till the content width and shrink till max word size
 
    width: 100px //it will set the flex items to 100px when there is enough space and will shrink to longest word in case of less space
    flex-basis: 200px //it will set the flex items to 200px when there is enough space and will shrink to longest word in case of less space, grow will 
    be disabled
    flex-basis: auto  //means it will give the width as per the content and if we want to set each same size then set it to zero
    max-width: 100px // item is only allowed to grow till 100px and in less space it will take longest word
    min-width: 200px // the item cannot go below the 200px 
    flex: 1 1 0; // this is shortcut first is flex-grow, flex-shrink, flex-basis
 

## 8. Grid Layout 
It is a two-dimensional layout system, meaning it can handle both rows and columns
Like Flexbox, Grid relies on a relationship between a container and its items.

### 1. Parent Properties (The Container)
These properties define the "skeleton" of your layout.

display: grid;: Turns an element into a grid container.

grid-template-columns: Defines the width of each column (e.g., 200px 1fr auto).

grid-template-rows: Defines the height of each row.

gap: Sets the spacing between all rows and columns (shorthand for row-gap and column-gap).

justify-items: Aligns items horizontally inside their cells (e.g., start, center, stretch).

align-items: Aligns items vertically inside their cells.

grid-template-areas

### 2. Child Properties (The Items)
These properties tell specific children exactly where they should live on the grid map.

grid-column-start / grid-column-end: Tells an item which vertical lines to start and end on.

grid-column: A shorthand for the start and end (e.g., 1 / 3 or 1 / span 2).

grid-row: A shorthand for row placement (e.g., 2 / 4).

grid-area: grid-area accepts four values separated by slashes: grid-row-start, grid-column-start, grid-row-end, followed by grid-column-end.

justify-self: Overrides the parent's justify-items for one specific item.

grid-area : 1 / 2 / 3 / 4; /* Starts at row 1, col 2 | Ends at row 3, col 4 */

grid-column: span 3; //extends the box to 3 column

grid-row: span 2; //extends the box to 3 rows

### Grid Sizing
Fixed size:
It will keep the size fixed in all size of the windows

    .grid-container {
      display: grid;
      grid-template-columns: 200px 500px;
      grid-template-rows: 200px 200px; 
    } 

Auto size:
Auto will take the all the space in case column if there is and in case of row it will take space according to the content

    .grid-container{
      display: grid;
      grid-template-columns: 100px auto;
      grid-template-rows: 200px auto;
      gap:10px
    }

Fractional size:
Distributes the remaining space into flexible "fractions."

    .grid-container{
      display: grid;
      grid-template-columns: 1fr 2fr;
      grid-template-rows: 2fr 2fr;
      gap:10px;
      width : 800px;
    }

Min Max size:
Sets a floor and a ceiling for the size.
In below example the first column will be 400px at start if space available and 100px min if shrunk.

    .grid-container{
      display: grid;
      grid-template-columns: minmax(100px, 400px) 200px;
      grid-template-rows: 200px 200px;
      gap:10px
    }

Repeat:
A shorthand to write multiple identical columns or rows quickly.

    .container{
      display: grid;
      grid-template-columns: repeat(8, 1fr); /* Creates 8 identical columns, each 1fr wide */
      grid-template-rows: repeat(8, 1fr);
      gap: 0px;
      width: 800px;
    }

NOTE: grid-auto-rows: 300px; this property will set any newly added div to 300px row size similarly we set auto-column size as well