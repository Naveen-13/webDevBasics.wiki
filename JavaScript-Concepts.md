### Switch statement
var buttonInnerHtml = this.innerHTML;

        switch (buttonInnerHtml) {
            case "w":
                var tom1 = new Audio("/sounds/tom-1.mp3");
                tom1.play();
                break;

            case "a":
                var tom2 = new Audio("/sounds/tom-2.mp3")
                tom2.play();
                break;
            
            case "s":
                var tom2 = new Audio("/sounds/tom-3.mp3")
                tom2.play();
                break;

            case "d":
                var tom2 = new Audio("/sounds/tom-4.mp3")
                tom2.play();
                break;

            case "j":
                var tom2 = new Audio("/sounds/kick-bass.mp3")
                tom2.play();
                break;
            
            case "k":
                var tom2 = new Audio("/sounds/snare.mp3")
                tom2.play();
                break;

            case "l":
                var tom2 = new Audio("/sounds/crash.mp3")
                tom2.play();
                break;
            
            default:
                console.log(this.innerHTML)
                break;
        }

### High Order Functions
A function that takes another function as an argument or returns a function as a result

    function add(a, b) {
        return a + b;
    }
    function subtract(a, b) {
        return a - b;
    }
    function multiply(a, b) {
        return a * b;
    }
    function divide(a, b) {
        return a / b;
    }

    function calculator(a, b, operation) {
        return operation(a, b);
    }

    console.log(calculator(10, 5, divide));

### How to play Audio

    var audio = new Audio('audio_file.mp3');
    audio.play();

### Event Listeners
Meaning for any button click run the anonymous function an play a sound

    for (var i = 0; i < document.querySelectorAll(".drum").length; i++) {
    document.querySelectorAll("button")[i].addEventListener("click", function () {
     var audio = new Audio('audio_file.mp3');
     audio.play();
     })
    }

Listning to the any keyboard press on the website
    document.addEventListener("keydown", function(event){
        drumPressed(event.key)
    });

### JavaScript Objects

    var object1 = {};  //plain syntax
    var object1 = {
        name : "Naveen",
        height: 6,
        Phone: 9922313131
        this.clean = function (){
            alert("Cleaning in progress....")
        }
    }

To access the oject use

    object1.name;
    object1.clean();

### Constuction Function 

    function BellBoy(name, age, hasWorkPermit, languages){    //Remember constuctor function starts with capital letter
        this.name = name;
        this.age = age;
        this.hasWorkPermit = hasWorkPermit;
        this.languages = languages;
        this.clean = function (){
            alert("Cleaning in progress....")
        }
    }

Iniliatize Object 

    var bellBoy1 = new BellBoy("jhon", 19, true, ["English", "spanish"]);

### TimeOut Function

It is function with takes anyonoms fuction and time as input 

    setTimeout(function(){  //meaning change the class after 150 millinsecond
        activeButton.classList.remove("pressed");
    }, 150);



