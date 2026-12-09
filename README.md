# Ex.06 Design of a Standard Calculator
## Date: 11.11.2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :

<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Calculator</title>

    <style>
        body {
            background-color: #e6e6e6;
            font-family: Arial;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .calculator {
            background-color: #222;
            padding: 20px;
            border-radius: 15px;
            width: 280px;
        }

        #display {
            width: 100%;
            height: 55px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 15px;
            box-sizing: border-box;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            height: 50px;
            font-size: 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            background-color: #ddd;
        }

        button:hover {
            background-color: #aaa;
        }

        .operator {
            background-color: orange;
            color: white;
        }

        .clear {
            background-color: red;
            color: white;
        }

        .equal {
            background-color: green;
            color: white;
        }
    </style>
</head>

<body>

    <div class="calculator">

        <input type="text" id="display" readonly>

        <div class="buttons">

            <button class="clear" onclick="clearDisplay()">C</button>
            <button onclick="deleteLast()">DEL</button>
            <button class="operator" onclick="addValue('/')">÷</button>
            <button class="operator" onclick="addValue('*')">×</button>

            <button onclick="addValue('7')">7</button>
            <button onclick="addValue('8')">8</button>
            <button onclick="addValue('9')">9</button>
            <button class="operator" onclick="addValue('-')">−</button>

            <button onclick="addValue('4')">4</button>
            <button onclick="addValue('5')">5</button>
            <button onclick="addValue('6')">6</button>
            <button class="operator" onclick="addValue('+')">+</button>

            <button onclick="addValue('1')">1</button>
            <button onclick="addValue('2')">2</button>
            <button onclick="addValue('3')">3</button>
            <button class="equal" onclick="calculate()" style="grid-row: span 2;">=</button>

            <button onclick="addValue('0')">0</button>
            <button onclick="addValue('.')">.</button>

        </div>
    </div>

    <script>

        function addValue(value) {
            document.getElementById("display").value += value;
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        function deleteLast() {
            let display = document.getElementById("display");
            display.value = display.value.slice(0, -1);
        }

        function calculate() {
            let display = document.getElementById("display");

            try {
                let expression = display.value;

                if (expression === "") {
                    return;
                }

                if (!/^[0-9+\-*/.() ]+$/.test(expression)) {
                    throw new Error("Invalid Input");
                }

                if (/\/\s*0+(?![0-9.])/.test(expression)) {
                    throw new Error("Cannot divide by zero");
                }

                let result = Function(
                    '"use strict"; return (' + expression + ')'
                )();

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid Operation");
                }

                display.value = result;

            } catch (error) {
                display.value = "Error";
            }
        }

    </script>

</body>
</html>

## OUTPUT:

<img width="950" height="1000" alt="image" src="https://github.com/user-attachments/assets/5b04e7f4-dd56-449e-904e-1a05c8507b5a" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
