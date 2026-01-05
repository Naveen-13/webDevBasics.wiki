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

