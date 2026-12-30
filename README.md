<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="icon" href="OIP.jpg" type="image/png">
    <title>stone paper scissor</title>
    <link rel="stylesheet" href="SPS.css">
</head>
<body>
    <div class="box" >
    <h1>Stone Papper sissor</h1>

    <button onclick="playGame('rock')"> stone </button>
    <button onclick="playGame('paper')"> papper </button>
    <button onclick="playGame('scissors')"> sissor </button>
<div>
    <p id="scoreDisplay"></p>
</div>
<button onclick="updateScore()">Score</button>
</div>  
<script src="SPS.js"></script>
</body>
</html>
