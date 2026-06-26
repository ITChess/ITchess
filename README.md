<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Responsive Chess</title>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/cm-chessboard@8/assets/chessboard.css">
<link rel="stylesheet" href="style.css">
</head>
<body class="light">

<div class="container">

    <h1>♟ Responsive Chess</h1>

    <div id="board"></div>

    <div class="controls">
        <button id="undo">Undo</button>
        <button id="restart">Restart</button>
        <button id="theme">Dark Mode</button>
    </div>

    <div class="history">
        <h3>Move History</h3>
        <ol id="moves"></ol>
    </div>

</div>

<script src="https://cdn.jsdelivr.net/npm/chess.js@1.0.0-beta.8/dist/chess.min.js"></script>

<script type="module" src="script.js"></script>

</body>
</html>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    transition:.3s;
}

.container{
    max-width:900px;
    margin:auto;
    padding:20px;
    text-align:center;
}

#board{
    width:min(90vw,600px);
    margin:20px auto;
}

.controls{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:10px;
    margin:20px 0;
}

button{
    padding:10px 20px;
    border:none;
    border-radius:8px;
    cursor:pointer;
    font-size:16px;
}

.history{
    text-align:left;
    margin:auto;
    max-width:400px;
}

.history ol{
    padding-left:20px;
}

.light{
    background:#f5f5f5;
    color:#222;
}

.light button{
    background:#222;
    color:white;
}

.dark{
    background:#1f1f1f;
    color:white;
}

.dark button{
    background:white;
    color:#222;
}

@media(max-width:600px){

.controls{
    flex-direction:column;
}

button{
    width:100%;
}

}
import {
    Chessboard,
    COLOR,
    INPUT_EVENT_TYPE
} from "https://cdn.jsdelivr.net/npm/cm-chessboard@8/src/Chessboard.js";

const game = new Chess();

const board = new Chessboard(document.getElementById("board"), {
    position: "start",
    sprite: {
        url: "https://cdn.jsdelivr.net/npm/cm-chessboard@8/assets/images/chessboard-sprite-staunty.svg"
    },
    style: {
        cssClass: "default",
        showCoordinates: true
    }
});

board.enableMoveInput(inputHandler);

function inputHandler(event) {

    switch(event.type){

        case INPUT_EVENT_TYPE.moveInputStarted:
            return true;

        case INPUT_EVENT_TYPE.validateMoveInput:

            let move = game.move({
                from:event.squareFrom,
                to:event.squareTo,
                promotion:"q"
            });

            if(move){

                board.setPosition(game.fen());

                updateHistory();

                return true;
            }

            return false;

    }

}

function updateHistory(){

    const history = game.history();

    const list = document.getElementById("moves");

    list.innerHTML="";

    history.forEach(move=>{

        let li=document.createElement("li");

        li.textContent=move;

        list.appendChild(li);

    });

}

document.getElementById("undo").onclick=()=>{

    game.undo();

    board.setPosition(game.fen());

    updateHistory();

};

document.getElementById("restart").onclick=()=>{

    game.reset();

    board.setPosition(game.fen());

    updateHistory();

};

document.getElementById("theme").onclick=()=>{

    document.body.classList.toggle("dark");
    document.body.classList.toggle("light");

    const btn=document.getElementById("theme");

    btn.textContent=document.body.classList.contains("dark")
        ?"Light Mode"
        :"Dark Mode";

};
