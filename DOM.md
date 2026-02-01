### Using Javascript in website

1. Inline
2. Internal
3. External

### DOM Manupulation

document.interHTML = "hello"
document.firstElementChild.lastElementChild
document.style.clor ="red";
document.querySelector("input").click(); //this will return on the first one
document.querySelectorAll(".list") //this will return array
ocument.querySelectorAll(".list")[0] // to get the first element

document.getElementsByTagName("li") // this will also return array

document.getElementsByClassName("btn")

document.getElementByID("item") // will give single item

Above all mostly we use queryselector as we can combine and get more specific result

document.querySelector("#id")
document.querySelector(".class")

document.querySelector("li a") // select li tag and then a

document.querySelector("li.item") //these should be at same level i.e li tag should have a class item

### Text Manipulation

    .textContent: Sees everything as plain text. If you include HTML tags like <b>, it will literally print the letters "<b>" on the screen.

    .innerHTML: Sees the string as HTML. It tells the browser, "Take these tags and turn them into real elements (bolding, links, etc.)."

### Manipulating the attributes

    document.querySelector("a").setAttribute("href","www.bing.com");

### Changing class
We can add/remove/toggle the class to any element

    document.querySelector("").classList.add("className");
    document.querySelector("").classList.remove("className");
    document.querySelector("").classList.toggle("className");

    function playAnimation(key){
        var activeButton = document.querySelector("." + key);
        activeButton.classList.add("pressed");
        setTimeout(function(){
            activeButton.classList.remove("pressed")
        }, 100);
    };

### Read about .innerHTML and .textContent

### Changing the attribute

document.querySelector("a").setAttribute("href", "https://www.bing.com")













