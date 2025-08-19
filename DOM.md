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

### Read about .innerHTML and .textContent

### Changing the attribute

document.querySelector("a").setAttribute("href", "https://www.bing.com")













