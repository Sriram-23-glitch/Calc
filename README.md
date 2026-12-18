# Ex.06 Design of a Standard Calculator
## Date:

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
    <title>Standard Calculator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 30px;
            background-color: #ffffff;
        }
        .calc {
            width: 260px;
            margin: 20px auto;
            padding: 12px;
            border: 1px solid #444444;
            border-radius: 6px;
            background-color: #f8f9fa;
        }
        #display {
            width: 94%;
            height: 42px;
            font-size: 24px;
            text-align: right;
            margin-bottom: 10px;
            padding: 6px;
            border: 1px solid #666666;
            background-color: #eeeeee;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 6px;
        }
        button {
            height: 42px;
            font-size: 16px;
            border: 1px solid #666666;
            border-radius: 4px;
            background-color: #e6e6e6;
            cursor: pointer;
        }
        .op {
            background-color: #6ea8fe;
            color: #000000;
        }
        .del {
            background-color: #f1948a;
        }
        .eq {
            grid-column: span 2;
            background-color: #6ea8fe;
        }
    </style>
</head>
<body>

    <h2>Standard Calculator - S. Sriram (26019657)</h2>

    <div class="calc">
        <input type="text" id="display" value="24" readonly>
        <div class="grid">
            <button onclick="clearDisplay()">C</button>
            <button class="del" onclick="deleteLast()">DEL</button>
            <button onclick="appendVal('%')">%</button>
            <button class="op" onclick="appendVal('/')">/</button>

            <button onclick="appendVal('7')">7</button>
            <button onclick="appendVal('8')">8</button>
            <button onclick="appendVal('9')">9</button>
            <button class="op" onclick="appendVal('*')">*</button>

            <button onclick="appendVal('4')">4</button>
            <button onclick="appendVal('5')">5</button>
            <button onclick="appendVal('6')">6</button>
            <button class="op" onclick="appendVal('-')">-</button>

            <button onclick="appendVal('1')">1</button>
            <button onclick="appendVal('2')">2</button>
            <button onclick="appendVal('3')">3</button>
            <button class="op" onclick="appendVal('+')">+</button>

            <button onclick="appendVal('0')">0</button>
            <button onclick="appendVal('.')">.</button>
            <button class="eq" onclick="calculate()">=</button>
        </div>
    </div>

    <script>
        const display = document.getElementById("display");

        function appendVal(val) {
            if (display.value === "Error") display.value = "";
            display.value += val;
        }

        function clearDisplay() {
            display.value = "";
        }

        function deleteLast() {
            display.value = display.value.slice(0, -1);
        }

        function calculate() {
            try {
                // Supports +, -, *, /, and % (percentage/modulo)
                let expr = display.value.replace(/%/g, "/100");
                display.value = Function('"use strict"; return (' + expr + ')')();
            } catch {
                display.value = "Error";
            }
        }
    </script>

</body>
</html>

## OUTPUT:
<img width="2688" height="1512" alt="calc" src="https://github.com/user-attachments/assets/1bf73fc4-226e-4687-bd28-ad8139a7122f" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
