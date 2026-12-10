# Ex.No:06 JavaScript Calculator
## Date:24.11.2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<html>
    <head>
        <title>CALCULATOR</title>
        <style>
            .calc{
                height: 600px;
                width: 500px;
                border-radius: 10px;
                border-color: black;
                border: 10px solid rgba(168, 11, 235, 0.518);
                background-image: url("c:/Users/acer/OneDrive/Pictures/Screenshots/Screenshot 2026-12-07 104926.png");
                background-repeat: no-repeat;
                background-size: cover;
            }
            body{
                display: flex;
                justify-content: center;
                align-items: center;
                height: 600px;
                background-image: url("C:/Users/acer/OneDrive/Pictures/Screenshots/Screenshot 2026-12-05 195144.png");
                background-repeat: no-repeat;
                background-size: cover;
            }
            h1{
                text-align: center;
                text-transform: capitalize;
                text-shadow: 5px;
                text-decoration-color: rgb(255, 255, 255);
            }
            .calculator{
                width: 400px;
                height: 60px;
                text-align: right;
                font-size: 28px;
                margin: 30px auto;
                padding: 20px;
                margin-bottom: 30px;
                border: 4px solid;
                border-color: blueviolet;
                margin-right: 20px;
                margin-left: 50px;
            }
            .row input[type="button"]{
                width: 80px;
                height: 75px;
                margin: 2px;
                font-size: 18px;
                border: 2px solid;
                border-color: blueviolet;
            }
            .row{
                display: flex;
                justify-content: center;
                gap: 8px;
                margin-bottom: 8px;
            }
            .row input[value="="]{
                background-color: rgb(0, 255, 0);
            }
            .row input[value="C"]{
                background-color: rgb(255, 0, 0);
            }

        </style>
    </head>
    <body>
        <div class="calc">
            <h1 style = 'color:rgb(255, 255, 255)'>SIMPLE CALCULATOR</h1>
            <input type="text" class="calculator" id="cal">
            <div class="row">
                <input type="button" value="1" onclick="cal.value += '1'">
                <input type="button" value="2" onclick="cal.value += '2'">
                <input type="button" value="3" onclick="cal.value += '3'">
                <input type="button" value="+" onclick="cal.value += '+'">
            </div>
            <div class="row">
                <input type="button" value="4" onclick="cal.value += '4'">
                <input type="button" value="5" onclick="cal.value += '5'">
                <input type="button" value="6" onclick="cal.value += '6'">
                <input type="button" value="-" onclick="cal.value += '-'">
            </div>
            <div class="row">
                <input type="button" value="7" onclick="cal.value += '7'">
                <input type="button" value="8" onclick="cal.value += '8'">
                <input type="button" value="9" onclick="cal.value += '9'">
                <input type="button" value="*" onclick="cal.value += '*'">
            </div>
            <div class="row">
                <input type="button" value="0" onclick="cal.value += '0'">
                <input type="button" value="=" onclick="cal.value = eval(cal.value)">
                <input type="button" value="C" onclick="cal.value = ''">
                <input type="button" value="/" onclick="cal.value = '/'">
            </div>
        </div>
    </body>
</html>

```
## OUTPUT
![alt text](<Screenshot 2026-12-07 105516.png>)
![alt text](<Screenshot 2026-12-07 105606.png>)
## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


