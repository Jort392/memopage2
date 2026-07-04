<!DOCTYPE html>
<html lang="en">
    <style>
.card:hover{

    transform:scale(1.05);

}

.card.flip:hover{

    transform:rotateY(180deg) scale(1.05);

}

.card.matched{

    animation:match .8s;

}

@keyframes match{

    0%{

        transform:rotateY(180deg) scale(1);

    }

    50%{

        transform:rotateY(180deg) scale(1.12);

    }

    100%{

        transform:rotateY(180deg) scale(1);

    }

}

/*==========================
    BUTTON
===========================*/

button{

    margin:35px auto 0;

    display:block;

    padding:16px 40px;

    border:none;

    border-radius:15px;

    background:#38bdf8;

    color:white;

    font-size:18px;

    font-weight:600;

    cursor:pointer;

    transition:.3s;

}

button:hover{

    background:#0ea5e9;

    transform:translateY(-3px);

}

/*==========================
    MODAL
===========================*/

.modal{

    position:fixed;

    inset:0;

    background:rgba(0,0,0,.7);

    display:none;

    justify-content:center;

    align-items:center;

    z-index:999;

}

.modal.active{

    display:flex;

}

.modal-content{

    width:90%;

    max-width:450px;

    background:white;

    color:#111827;

    padding:40px;

    border-radius:25px;

    text-align:center;

    animation:popup .5s;

}

@keyframes popup{

    from{

        transform:scale(.5);

        opacity:0;

    }

    to{

        transform:scale(1);

        opacity:1;

    }

}

.modal h2{

    font-size:35px;

    margin-bottom:15px;

}

.modal p{

    font-size:20px;

    margin:12px 0;

}

/*==========================
    RESPONSIVE
===========================*/

@media(max-width:900px){

.game-board{

grid-template-columns:repeat(3,1fr);

}

}

@media(max-width:650px){

.container{

padding:20px;

}

h1{

font-size:34px;

}

.game-board{

grid-template-columns:repeat(2,1fr);

gap:15px;

}

.info{

font-size:17px;

padding:12px 18px;

}

button{

width:100%;

}

}
</style>
<head>

    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Do & Make Memory Game</title>

    <link rel="stylesheet" href="style.css">

    <!-- Google Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

    <!-- FontAwesome -->
    <link rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.2/dist/confetti.browser.min.js"></script>

</head>

<body>

<div class="background"></div>

<div class="container">

    <h1>
        🧠 Do & Make
        <span>Memory Game</span>
    </h1>

    <div class="top-info">

        <div class="info">

            <i class="fa-solid fa-clock"></i>

            <span id="timer">
                00:00
            </span>

        </div>

        <div class="info">

            <i class="fa-solid fa-arrow-pointer"></i>

            <span id="moves">
                0
            </span>

            Moves

        </div>

    </div>

    <div class="game-board" id="gameBoard">

    </div>

    <button id="restart">

        <i class="fa-solid fa-rotate-right"></i>

        Restart Game

    </button>

</div>

<!-- WIN MODAL -->

<div id="winModal" class="modal">

    <div class="modal-content">

        <h2>

            🎉 Congratulations!

        </h2>

        <p>

            You matched all the cards!

        </p>

        <p>

            Time:
            <strong id="finalTime"></strong>

        </p>

        <p>

            Moves:
            <strong id="finalMoves"></strong>

        </p>

        <button id="playAgain">

            Play Again

        </button>

    </div>

</div>

<script src="script.js"></script>

</body>
<script>
    //==============================
// DO & MAKE MEMORY GAME
//==============================

// Imágenes (6 parejas)

const images = [

{
word:"DO HOMEWORK",
img:"https://images.unsplash.com/photo-1455390582262-044cdead277a?w=500"
},

{
word:"MAKE A CAKE",
img:"https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=500"
},

{
word:"DO EXERCISE",
img:"https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=500"
},

{
word:"MAKE DINNER",
img:"https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=500"
},

{
word:"DO THE DISHES",
img:"https://images.unsplash.com/photo-1586201375761-83865001e31c?w=500"
},

{
word:"MAKE THE BED",
img:"https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?w=500"
}

];

// Duplicar cartas

let cards=[...images,...images];

// Variables

const board=document.getElementById("gameBoard");

const timer=document.getElementById("timer");

const moves=document.getElementById("moves");

const restart=document.getElementById("restart");

const modal=document.getElementById("winModal");

const finalTime=document.getElementById("finalTime");

const finalMoves=document.getElementById("finalMoves");

const playAgain=document.getElementById("playAgain");

let firstCard=null;

let secondCard=null;

let lock=false;

let moveCount=0;

let matches=0;

let seconds=0;

let interval;

//==============================
// SHUFFLE
//==============================

function shuffle(array){

for(let i=array.length-1;i>0;i--){

const j=Math.floor(Math.random()*(i+1));

[array[i],array[j]]=[array[j],array[i]];

}

}

shuffle(cards);
//==============================
// CREATE BOARD
//==============================

function createBoard(){

board.innerHTML="";

cards.forEach((card,index)=>{

const div=document.createElement("div");

div.classList.add("card");

div.dataset.word=card.word;

div.innerHTML=`

<div class="card-face front">

?

</div>

<div class="card-face back">

<img src="${card.img}">

</div>

`;

div.addEventListener("click",flipCard);

board.appendChild(div);

});

}

createBoard();
//==============================
// TIMER
//==============================

function startTimer(){

interval=setInterval(()=>{

seconds++;

let min=Math.floor(seconds/60);

let sec=seconds%60;

timer.innerHTML=

`${String(min).padStart(2,"0")}:${String(sec).padStart(2,"0")}`;

},1000);

}
//==============================
// CHECK MATCH
//==============================

function checkMatch(){

let same=

firstCard.dataset.word===secondCard.dataset.word;

same ? disableCards() : unflipCards();

}

function disableCards(){

firstCard.classList.add("matched");

secondCard.classList.add("matched");

firstCard.removeEventListener("click",flipCard);

secondCard.removeEventListener("click",flipCard);

matches++;

resetCards();

if(matches===6){

winGame();

}

}

function unflipCards(){

lock=true;

setTimeout(()=>{

firstCard.classList.remove("flip");

secondCard.classList.remove("flip");

resetCards();

},900);

}

function resetCards(){

[firstCard,secondCard]=[null,null];

lock=false;

}
//==============================
// WIN
//==============================

function winGame(){

clearInterval(interval);

confetti({

particleCount:250,

spread:180,

origin:{y:.6}

});

finalTime.innerHTML=timer.innerHTML;

finalMoves.innerHTML=moveCount;

modal.classList.add("active");

}
//==============================
// RESTART
//==============================

function restartGame(){

clearInterval(interval);

seconds=0;

timer.innerHTML="00:00";

moveCount=0;

moves.innerHTML="0";

matches=0;

firstCard=null;

secondCard=null;

lock=false;

modal.classList.remove("active");

cards=[...images,...images];

shuffle(cards);

createBoard();

}

restart.addEventListener("click",restartGame);

playAgain.addEventListener("click",restartGame);

    </script>
</html>