<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>07 Club </title>
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
      color: white;
      text-align: center;

      background-size: cover;
    }

    #startScreen {
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
      background: rgba(0,0,0,0.7);
    }

    #startButton {
      background: linear-gradient(45deg, #00ff00, #00ccff);
      color: black;
      border: none;
      padding: 70px 50px;
      font-size: 30px;
      border-radius: 100%;
      cursor: pointer;
      font-weight: bold;
      box-shadow: 0px 0px 30px #00ff99;
      animation: glow 1.5s infinite alternate;
    }

    @keyframes glow {
      from { box-shadow: 0 0 15px #00ffcc; }
      to { box-shadow: 0 0 40px #00ff99; }
    }

    #mainScreen {
      display: none;
      background: rgba(0, 0, 0, 0.6);
      min-height: 100vh;
      padding-bottom: 40px;
    }

    header {
      padding: 15px;
      background: rgba(0,0,0,0.8);
      border-bottom: 2px solid gold;
    }

    header img {
      height: 70px;
    }

    .prediction-box {
      margin-top: 40px;
    }

    .logo img {
      width: 200px;
    }

    .result {
      font-size: 60px;
      font-weight: bold;
      margin: 20px;
      color: gold;
      text-shadow: 0px 0px 25px yellow, 0px 0px 40px red;
    }

    .timer {
      font-size: 45px;
      color: cyan;
      text-shadow: 0px 0px 15px aqua, 0px 0px 25px blue;
    }
  </style>
</head>
<body>
  <!-- Start Screen -->
  <div id="startScreen">
    <button id="startButton">START</button>
  </div>

  <!-- Main Screen -->
  <div id="mainScreen">
    <header>
      <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>07club </title>
  <style>
    body {
      background-color: black;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .logo {
      font-family: Arial, sans-serif;
      font-weight: bold;
      font-size: 100px;
      display: flex;
      align-items: center;
    }
    .orange {
      color: orange;
    }
    .green {
      color: green;
  
    }
  </style>
</head>
<body>
  <div class="logo">
    <span class="orange">07</span>
    <span class="green">club</span>
   

    </header>

    <div class="prediction-box">
      <div class="logo">
        <img src="" alt="">
      </div>
      <div id="result" class="result">--</div>
      <div id="timer" class="timer">--</div>
    </div>
  </div>

  <script>
    const startBtn = document.getElementById("startButton");
    const startScreen = document.getElementById("startScreen");
    const mainScreen = document.getElementById("mainScreen");

    startBtn.addEventListener("click", () => {
      startScreen.style.display = "none";
      mainScreen.style.display = "block";
    });

    function updatePrediction() {
      const now = new Date();

      // Har minute ek prediction
      const minute = now.getMinutes();
      const seed = now.getHours() * 60 + minute;
      const random = (seed % 2 === 0) ? "Big" : "Small";

      document.getElementById("result").innerText = random;

      // Timer
      const sec = now.getSeconds();
      const left = 60 - sec;
      document.getElementById("timer").innerText = left + "s";
    }

    setInterval(updatePrediction, 1000);
    updatePrediction();
  </script>
</body>
</html