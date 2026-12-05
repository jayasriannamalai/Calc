# Ex.06 Design of a Standard Calculator
## Date:05-12-2026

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
```
calculator.html
<html>
    <head>
        <title>Calculator</title>
        <script src="calculator.js"></script>
        <link href="calculator.css" rel="stylesheet">
    </head>
    <body>
        <div class="calculator">
            <input type="text" id="t1" disabled>
            <br><br>
            <button onclick="AC()">AC</button>
            <button onclick="AppendNumber('1')">1</button>
            <button onclick="AppendNumber('2')">2</button>
            <button onclick="AppendOperator('*')">X</button>
            <br><br>
            <button onclick="AppendNumber('3')">3</button>
            <button onclick="AppendNumber('4')">4</button>
            <button onclick="AppendNumber('5')">5</button>
            <button onclick="AppendOperator('/')">/</button>
            <br><br>
            <button onclick="AppendNumber('6')">6</button>
            <button onclick="AppendNumber('7')">7</button>
            <button onclick="AppendNumber('8')">8</button>
            <button onclick="AppendOperator('+')">+</button>
            <br><br>
            <button onclick="AppendNumber('9')">9</button>
            <button onclick="AppendNumber('0')">0</button>
            <button onclick="AppendOperator('-')">-</button>
            <button onclick="result()">=</button>
        </div>
    </body>
</html>

calculator.css
body
{
    display: flex;
    align-items: center;
    background-color: lightpink;
    justify-content: center;
}
.calculator
{
    border: dashed skyblue;
    border-width: 5px;
    border-radius: 20px;
    padding: 10px;
    width: 250px;
    height: 280px;
    text-align: center;
    background-color: lavender;
}
input
{
    width: 250px;
    height: 50px;
    font-size: 20px;
    border-radius: 30px;
    border-width: 5px;
    background-color: lightgreen;
    color: black;
}
button
{
    width: 50px;
    height: 30px;
    border-radius: 50px;
    background-color: orange;
    color: rgb(38, 16, 243);
    border-width: 5px;
    font-size: 20px;
}
button:hover
{
    background-color: brown;
}

calculator.js
function AppendNumber(x)
{
    document.getElementById('t1').value+=x;
}
function AppendOperator(y)
{
    document.getElementById('t1').value+=y;
}
function AC()
{
    document.getElementById('t1').value="";
}
function result()
{
    var expr=document.getElementById('t1').value;
    document.getElementById('t1').value=eval(expr);
}
```

## OUTPUT:
![alt text](<Screenshot (79).png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
