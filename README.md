[Uploading Untitled-1.js…]()

const display = document.getElementById('display');

function appendChar(char) {
  display.value += char;
} 


function clearDisplay() {
  display.value = '';
}


function deleteChar() {
  display.value = display.value.slice(0, -1);
}


function calculate() {
  try {
    display.value = eval(display.value); 
  } catch (error) {
    display.value = 'Error';
  }
}

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calculator</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class = "container" >
        <H1>WEB TECHNOLOGY <BR> COMPUTER SCIENCE ND2B <br>GROUP A  </H1>
       <p>
      MUHAMMAD MUTTAQA ABUBAKAR ND/COM/23/0042 • 
      ALIYU KABIR ALI ND/COM/23/0049 • 
      ZAINAB SAGIR ND/COM/23/0055 • 
      SADIK HAMZA UMAR ND/COM/23/0006 • 
      ALI AHMAD SHARIF ND/COM/23/0148 • 
      YAHAYA YAHAYA ND/COM/23/0009 • 
      ABDULKADIR SHAMSUUDEEN ND/COM/23/0037 • 
      RADIYA MUHAMMAD LAWAN ND/COM/23/0065 • 
      SAADATU AHMAD BABA ND/COM/23/0057 • 
      ABDURRAHMAN ADAM ISA ND/COM/23/0025
    </p>
  </div>
          <div class="calculator">
    <input type="text" id="display" disabled>
    <div class="buttons">
      <button onclick="clearDisplay()">C</button>
      <button onclick="deleteChar()">DEL</button>
      <button onclick="appendChar('/')">÷</button>
      <button onclick="appendChar('*')">×</button>

      <button onclick="appendChar('7')">7</button>
      <button onclick="appendChar('8')">8</button>
      <button onclick="appendChar('9')">9</button>
      <button onclick="appendChar('-')">−</button>

      <button onclick="appendChar('4')">4</button>
      <button onclick="appendChar('5')">5</button>
      <button onclick="appendChar('6')">6</button>
      <button onclick="appendChar('+')">+</button>

      <button onclick="appendChar('1')">1</button>
      <button onclick="appendChar('2')">2</button>
      <button onclick="appendChar('3')">3</button>
      <button onclick="calculate()">=</button>

      <button onclick="appendChar('0')" class="zero">0</button>
      <button onclick="appendChar('.')">.</button>
    </div>
    
  </div>
</div>

  <script src="Untitled-1.js"></script>
</body>
</html>

body {
    background: #f4f4f4;
    font-family: Arial, Helvetica, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
  }
  
  .container {
    text-align: center;
  }
  
  h1 {
    color: #222;
    margin-bottom: 20px;
  }
  
  .calculator {
    background: #222;
    padding: 20px;
    border-radius: 15px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
    width: 300px;
    margin: 0 auto;
  }
  
  #display {
    width: 100%;
    height: 60px;
    background: #faf3f3;
    color: rgb(13, 14, 13);
    font-size: 2rem;
    text-align: right;
    border: none;
    padding: 10px;
    margin-bottom: 15px;
    border-radius: 10px;
    box-sizing: border-box;
  }
  
  .buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
  }
  
  button {
    background: #333;
    color: #fff;
    border: none;
    font-size: 1.5rem;
    padding: 15px;
    border-radius: 10px;
    cursor: pointer;
    transition: background 0.2s ease;
  }
  
  button:hover {
    background: #555;
  }
  
  button.zero {
    grid-column: span 2;
  }
  
