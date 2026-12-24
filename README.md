# Ex.No:06 JavaScript Calculator
## Date:24/12/2026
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
calci.html
<html>
<head>
    <title>Calculator</title>
    <script src="calci.js"></script>
    <link href="calci.css" rel="stylesheet">
    
</head>
<body>
    <div class="calculator">
        <input type="text" id="a1" disabled>
        <br><br><br>
        <button onclick="AC()">AC</button>
        <button onclick="AppendNumber('1')">1</button>
        <button onclick="AppendNumber('2')">2</button>
        <button onclick="AppendOperator('*')">*</button>
        <br><br><br>
        <button onclick="AppendNumber('3')">3</button>
        <button onclick="AppendNumber('4')">4</button>
        <button onclick="AppendNumber('5')">5</button>
        <button onclick="AppendOperator('/')">/</button>
        <br><br><br>
        <button onclick="AppendNumber('6')">6</button>
        <button onclick="AppendNumber('7')">7</button>
        <button onclick="AppendNumber('8')">8</button>
        <button  onclick="AppendOperator('+')">+</button>
        <br><br> <br>
        <button onclick="AppendNumber('9')">9</button>
        <button onclick="AppendNumber('0')">0</button>
        <button onclick="AppendOperator('-')">-</button>
        <button onclick="result()">=</button>
    </div>
</body>
</html>

calci.css
body
{
    margin: 40;
    display: flex;
    align-items: center;
    background-color: rgb(144, 213, 255);
    justify-content: center;
}
.calculator
{
    
    border-width: 15px;
    border-radius: 30px;
    padding: 25px;
    border: solid rgb(9, 16, 12);
    width: 200px;
    text-align:left;
    background-color: rgb(12, 103, 125);
}
input
{
    width: 210px;
    height: 40px;
    border-radius: 10px;
    font-size: 30px;
    text-align: right;
    border: none;
    background-color: rgb(216, 0, 245);
}
button
{
    width: 45px;
    border-radius: 30px;
    height: 40px;
    background-color: rgb(33, 241, 206);
    color: rgb(21, 159, 161);
    border: wheat;
    border-width: 15px;
    font-size: 16px;
}
button:hover
{
    background-color: rgb(74, 155, 16) ;
}

calci.js

function AppendNumber(x)
{
     document.getElementById('a1').value+=x;
}
function AppendOperator(y)
{
    document.getElementById('a1').value+=y;
}

function AC()
{
    document.getElementById('a1').value="";
}
function result()
{
    var exp=document.getElementById('a1').value;
    document.getElementById('a1').value=eval(exp);
}
```

## OUTPUT
<img width="1442" height="762" alt="image" src="https://github.com/user-attachments/assets/98f149ae-5eec-4453-aca5-2102a7aad46d" />



## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

