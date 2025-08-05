var pmt = prompt("Type your tweet");

var count = pmt.length;
var leftCount = 280 - count;

alert("You have used written " + count + " characters, you have " + leftCount +  " charcters left!");

//slicing function
var slicedContent = pmt.slice(0,140);
alert(slicedContent);