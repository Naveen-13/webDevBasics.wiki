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

### Changing the attribute

$("a").attr("href", "https://www.yahoo.com")

### Using addListener via jQuery

on click of h1 element changing the color

    $("h1").click(function(){
        $("h1").css("color", "yellow")
    });

on click of button changing the h1 color

    $("button").click(function(){
        $("h1").css("color", "purple")
    });

keypress addlistner
    $("input").keypress(function(event){
        console.log(event.key)
    })


    $(document).keypress(function(event){
        $("h1").text(event.key)
    })

on method isn like generic, first we have to mention the event name and then callback function

    $(document).on("mouseover", function(){
        $("h1").css("color", "black")
    })

### Adding and removing elements

$("h1").before("<button>New</button>");

$("h1").after("<button>New</button>");

$("h1").prepend("<button>New</button>");

$("h1").append("<button>New</button>");


before and after creates the element before and after the h1 tag in the html file
prepend and append creates the element on the same level/inside of h1 tag