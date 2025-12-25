<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="calculator-grid">
        <input type="text" id="inputtext" placeholder="0" disabled>
        <button onclick="operation('C')">C</button>
        <button onclick="operation('DEL')">DEL</button>
        <button onclick="operation('/')">/</button>
        <button onclick="operation('*')">*</button>
        <button onclick="operation('7')">7</button>
        <button onclick="operation('8')">8</button>
        <button onclick="operation('9')">9</button>
        <button onclick="operation('-')">-</button>
        <button onclick="operation('4')">4</button>
        <button onclick="operation('5')">5</button>
        <button onclick="operation('6')">6</button>
        <button onclick="operation('+')">+</button>
        <button onclick="operation('1')">1</button>
        <button onclick="operation('2')">2</button>
        <button onclick="operation('3')">3</button>
        <button onclick="operation('.')">.</button>
        <button onclick="operation('00')">00</button>
        <button onclick="operation('0')">0</button>
        <button class="span-two" onclick="operation('=')">=</button>
    </div>

    <script src="script.js"></script>
</body>
</html>
# Html-programming-
A simple calculator 
