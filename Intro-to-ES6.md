### Alert:
It is used to create browser pop-up with only OK button
alert("Enter message");

### Prompt:
It is similar to alert but it contains input box as well with OK and Cancel button

var pmt = prompt("Type your tweet");

var count = pmt.length;
var leftCount = 280 - count;

alert("You have used written " + count + " characters, you have " + leftCount +  " charcters left!");

//slicing function
var slicedContent = pmt.slice(0,140);
alert(slicedContent);