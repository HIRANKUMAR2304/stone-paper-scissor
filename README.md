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

<script>
        let userScore = 0;
    let computerScore = 0;
    let equal = 0;

    if (result === 'you win 👍') {
        userScore++;
    } else if (result === 'you loss 👎') {
        computerScore++;
    } else if(result === 'tie 🤝'){
        equal++;
    }


    function playGame(userChoice) {
        let random = Math.random();
        let computerChoice = '';

        if (random >= 0 && random < 1/3) {
            computerChoice = 'rock';
        } else if (random >= 1/3 && random < 2/3) {
            computerChoice = 'paper';
        } else {
            computerChoice = 'scissors';
        }

        let result = '';

        if (userChoice === 'rock') {
            if (computerChoice === 'rock') {
                result = 'tie 🤝';
                equal++;
            } else if (computerChoice === 'paper') {
                result = 'you loss 👎';
                computerScore++;
            } else {
                result = 'you win 👍';
                userScore++;
            }
        } else if (userChoice === 'paper') {
            if (computerChoice === 'rock') {
                result = 'you win 👍';
                userScore++;
            } else if (computerChoice === 'paper') {
                result = 'tie 🤝';
                equal++;
            } else {
                result = 'you loss 👎';
                computerScore++;
            }
        } else { // scissors
            if (computerChoice === 'rock') {
                result = 'you loss 👎';
                computerScore++;
            } else if (computerChoice === 'paper') {
                result = 'you win 👍';
                userScore++;
            } else {
                result = 'tie 🤝';
                equal++;
            }
        }

        alert(`Computer chose ${computerChoice} and you ${result}`);
    }
function updateScore() {
        let score = `User Score: ${userScore} | Computer Score: ${computerScore} | ties:${equal}`;
        document.getElementById('scoreDisplay').innerText = score;
    }
</script>
