<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="icon" href="OIP.jpg" type="image/png">
    <title>stone paper scissor</title>
    <style>
         body{
            background-color: lightblue;
            display:flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh; 
        }
        .box{
            text-align: center;
            border: 2px solid black;
            width: 300px;
            height: 300px;
            background-color: white;
            border-radius: 10px;
        }
        button{
            margin: 10px;
            padding: 10px;
            font-size: 16px;
            border-radius: 5px;
            cursor: pointer;
        }
        p{
            font-size: 14px;
            color: rgb(21, 21, 21);
            padding: 5px;
            border-radius: 5px;
            width: 250px;
            text-align: center;
            margin: auto;
            margin-top: 40px;
            height: 20px;
        }
        #scoreDisplay{
            margin-top: 20px;
            font-weight: bold;

        }


    </style>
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
