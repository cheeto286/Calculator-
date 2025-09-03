<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Calculator</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      margin: 0;
      padding: 10px;
    }

    h1 {
      user-select: none;
      cursor: pointer;
      text-align: center;
      font-size: 1.8rem;
      margin-bottom: 20px;
    }

    .calculator {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      width: 100%;
      max-width: 400px;
    }

    #display {
      width: 100%;
      height: 50px;
      margin-bottom: 15px;
      font-size: 2rem;
      text-align: right;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      box-sizing: border-box;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    .buttons button {
      font-size: 1.5rem;
      padding: 15px;
      border: none;
      background: #eee;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.2s;
    }

    .buttons button:hover {
      background: #ddd;
    }

    #video-player {
      display: none;
      margin-top: 20px;
      text-align: center;
    }

    iframe {
      width: 100%;
      max-width: 100%;
      height: 180px;
      border: none;
      border-radius: 10px;
    }

    /* Media Query for smaller devices */
    @media (max-width: 400px) {
      h1 {
        font-size: 1.5rem;
      }

      #display {
        font-size: 1.5rem;
      }

      .buttons button {
        font-size: 1.2rem;
        padding: 12px;
      }

      iframe {
        height: 160px;
      }
    }
  </style>
</head>
<body>
  <h1 id="title">Simple Calculator</h1>

  <div class="calculator">
    <input type="text" id="display" disabled />
    <div class="buttons">
      <button type="button" onclick="append('7')">7</button>
      <button type="button" onclick="append('8')">8</button>
      <button type="button" onclick="append('9')">9</button>
      <button type="button" onclick="append('/')">÷</button>

      <button type="button" onclick="append('4')">4</button>
      <button type="button" onclick="append('5')">5</button>
      <button type="button" onclick="append('6')">6</button>
      <button type="button" onclick="append('*')">×</button>

      <button type="button" onclick="append('1')">1</button>
      <button type="button" onclick="append('2')">2</button>
      <button type="button" onclick="append('3')">3</button>
      <button type="button" onclick="append('-')">−</button>

      <button type="button" onclick="append('0')">0</button>
      <button type="button" onclick="append('.')">.</button>
      <button type="button" onclick="calculate()">=</button>
      <button type="button" onclick="append('+')">+</button>

      <button type="button" onclick="clearDisplay()">C</button>
    </div>
  </div>

  <div id="video-player">
    <h2>Secret Videos 👀</h2>
    <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" allowfullscreen></iframe>
  </div>

  <script>
    const display = document.getElementById('display');
    const videoPlayer = document.getElementById('video-player');
    const title = document.getElementById('title');

    function append(value) {
      display.value += value;
    }

    function clearDisplay() {
      display.value = '';
    }

    function calculate() {
      try {
        display.value = eval(display.value);
      } catch {
        display.value = 'Error';
      }
    }

    // Double-click the title to toggle secret video
    title.addEventListener('dblclick', () => {
      videoPlayer.style.display = videoPlayer.style.display === 'none' ? 'block' : 'none';
    });
  </script>
</body>
</html>

