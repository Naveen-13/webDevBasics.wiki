### Linking jquery to the html page

<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>

add above line before attaching the index.js files

### jquery syntax

$("h1").css("color", "red");   // here h1 tag element color is getting changed to red

$("h1").css("color");         // this will give the current color property value of h1 tag

Note : if we are using single property in css we are getting the property and if we use 2 then we are setting the property

### Changing the behaviour using jquery

$("h1").addClass("class1");

$("h1").removeClass("class1");

$("h1").hasClass("class1");

$("h1").addClass("class1 margin-50");

### changing text

$("h1").text("Bye World");

$("button").html("<em>Don't Click Me</em>");  //.html method is used to manupluate the html

