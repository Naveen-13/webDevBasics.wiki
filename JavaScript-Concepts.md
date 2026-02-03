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
     }
    }

### JavaScript Objects

    var object1 = {};  //plain syntax
    var object1 = {
        
    }