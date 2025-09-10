### Alert:
It is used to create browser pop-up with only OK button

`alert("Enter message");`

### Prompt:
It is similar to alert but it contains input box as well with OK and Cancel button

`var pmt = prompt("Type your tweet");`

`var count = pmt.length;`

`var leftCount = 280 - count;`

`alert("You have used written " + count + " characters, you have " + leftCount +  " charcters left!");`

### slicing function

`var slicedContent = pmt.slice(0,140);`

`alert(slicedContent);`

### Problem 1:
If user types name in any case e.g NAveeN the output should be Naveen

Solution: 
`var name = prompt("Enter Your Name");`

`var firstLetter = name.slice(0,1);`

`var name2 = name.slice(1,name.length);`

`alert(firstLetter.toUpperCase() + name2.toLowerCase())`;

### Math Methods:
It is used to round a decimal number

`Math.floor(3.5) = 3;`

`Math.pow(base,power);`

`Math.round(decimal);`

### Event Listeners for mouse click
An event listener is a way to tell the browser:

👉 “When something happens to this element (like a click, key press, mouse move, etc.), run this function.”

It’s how we make web pages interactive.

`<button id="btn">Click Me</button>`
`<script>`
  `document.getElementById("btn").addEventListener("click", function() {`
    `alert("Button was clicked!");`
  `});`
`</script>`


### Event Listener for Keyboard clicks

document.addEventListener("keydown",function(event){
    buttonCheck(event.key);
})