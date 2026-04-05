[site jogo da velha.html](https://github.com/user-attachments/files/26490035/site.jogo.da.velha.html)

<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jogo da Velha 🔥</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      min-height: 100%;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }
    body {
      background: linear-gradient(135deg, #1a0033, #000, #001a33);
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      min-height: 100vh;
      padding: 16px 10px;
    }

    h1 {
      margin: 12px 0;
      font-size: clamp(1.2rem, 4vw, 2rem);
      text-align: center;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 10px;
      justify-content: center;
    }

    .controls button {
      margin: 0;
      padding: 9px 12px;
      border-radius: 10px;
      border: none;
      cursor: pointer;
      background: #222;
      color: white;
      font-size: clamp(0.72rem, 2.5vw, 1rem);
      min-width: 82px;
    }

    .controls button.active { background: #6a00ff; }

    .info {
      width: min(100%, 420px);
      margin-bottom: 12px;
      gap: 14px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      font-size: clamp(0.75rem, 2.2vw, 1rem);
      text-align: center;
    }

    .board {
      width: min(100%, 340px);
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: clamp(8px, 2vw, 12px);
      margin: 0 auto;
    }

    .cell {
      aspect-ratio: 1 / 1;
      width: 100%;
      font-size: clamp(1.4rem, 7vw, 2.3rem);
      font-weight: bold;
      background: rgba(255,255,255,0.12);
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: 0.2s;
      user-select: none;
      min-height: clamp(60px, 14vw, 110px);
    }

    .cell:hover { background: rgba(255,255,255,0.2); }

    .cell.win {
      background: #8a00ff;
      box-shadow: 0 0 12px rgba(138,0,255,0.9);
      color: #fff;
    }

    .result {
      margin-top: 13px;
      font-size: clamp(0.9rem, 2.8vw, 1.1rem);
      min-height: 24px;
      text-align: center;
      width: min(100%, 420px);
    }

    .btn {
      margin-top: 12px;
      padding: 10px 20px;
      border: none;
      border-radius: 10px;
      background: #6a00ff;
      color: #fff;
      cursor: pointer;
      font-size: clamp(0.8rem, 2.5vw, 1rem);
      min-width: 46%;
    }

    .btn + .btn { margin-left: 8px; }

    @media (max-width: 600px) {
      body { padding: 10px 8px; }
      .controls { gap: 6px; }
      .controls button { min-width: auto; flex: 1 1 45%; }
      .info { justify-content: center; }
      .btn { min-width: auto; flex: 1 1 100%; margin-left: 0; }
      .btn + .btn { margin-top: 8px; }
    }
  </style>
</head>
<body>

<h1>Jogo da Velha 🔥</h1>

<div class="controls">
  <button id="single" class="mode-btn active" onclick="setMode('single')">Singleplayer</button>
  <button id="multi" class="mode-btn" onclick="setMode('multi')">Multiplayer</button>
</div>

<div class="controls">
  <button id="facil" class="level-btn active" onclick="setLevel('facil')">Fácil</button>
  <button id="medio" class="level-btn" onclick="setLevel('medio')">Médio</button>
  <button id="dificil" class="level-btn" onclick="setLevel('dificil')">Difícil</button>
  <button id="lendario" class="level-btn" onclick="setLevel('lendario')">Lendário</button>
</div>

<div class="info">
  <div id="scoreboard">Placar: X 0 | O 0 | Empates 0</div>
  <div id="status">Sua vez</div>
</div>

<div class="board" id="board"></div>
<div class="result" id="result"></div>

<div class="controls" style="margin-top:6px;">
  <button class="btn" onclick="resetGame(false)">Reiniciar</button>
  <button class="btn" style="background:#444;" onclick="resetGame(true)">Reiniciar + zerar placar</button>
</div>

<script>
let board = Array(9).fill(null);
let level = "facil";
let mode = "single";
let currentPlayer = "X";
let gameOver = false;
let winningCombo = null;
let score = { X: 0, O: 0, draw: 0 };

const boardDiv = document.getElementById("board");
const resultDiv = document.getElementById("result");
const statusDiv = document.getElementById("status");
const scoreboardDiv = document.getElementById("scoreboard");

function render() {
  boardDiv.innerHTML = "";
  board.forEach((cell,i)=>{
    const div = document.createElement("div");
    div.className = "cell";
    if (winningCombo && winningCombo.includes(i)) div.classList.add("win");
    div.innerText = cell || "";
    div.onclick = () => playerMove(i);
    boardDiv.appendChild(div);
  });
  scoreboardDiv.innerText = `Placar: X ${score.X} | O ${score.O} | Empates ${score.draw}`;
}

function setMode(m) {
  mode = m;
  document.querySelectorAll(".mode-btn").forEach(btn => btn.classList.remove("active"));
  document.getElementById(m).classList.add("active");
  resetGame(false);
}

function setLevel(lvl) {
  level = lvl;
  document.querySelectorAll(".level-btn").forEach(btn => btn.classList.remove("active"));
  document.getElementById(lvl).classList.add("active");
}

function playerMove(i) {
  if (board[i] || gameOver) return;
  board[i] = currentPlayer;
  render();
  if (checkWinner()) return;

  if (mode === "multi") {
    currentPlayer = currentPlayer === "X" ? "O" : "X";
    statusDiv.innerText = `Vez de ${currentPlayer}`;
    return;
  }

  currentPlayer = "O";
  statusDiv.innerText = "IA pensando...";
  setTimeout(aiMove, 400);
}

function aiMove() {
  if (gameOver || mode === "multi") return;
  const empty = board.map((v,i)=>v===null?i:null).filter(v=>v!==null);
  if (!empty.length) { checkWinner(); return; }

  let move;
  if (level === "facil") move = randomMove();
  else if (level === "medio") move = Math.random() < 0.5 ? randomMove() : bestMove();
  else if (level === "dificil") move = Math.random() < 0.2 ? randomMove() : bestMove();
  else move = bestMove();

  board[move] = "O";
  currentPlayer = "X";
  render();
  if (checkWinner()) return;
  statusDiv.innerText = "Sua vez";
}

function randomMove() {
  const empty = board.map((v,i)=>v===null?i:null).filter(v=>v!==null);
  return empty[Math.floor(Math.random()*empty.length)];
}

function bestMove() {
  let bestScore = -Infinity;
  let move = null;
  for (let i = 0; i < 9; i++) {
    if (!board[i]) {
      board[i] = "O";
      let s = minimax(false);
      board[i] = null;
      if (s > bestScore) { bestScore = s; move = i; }
    }
  }
  return move ?? randomMove();
}

function minimax(isMax) {
  const winner = getWinner();
  if (winner === "O") return 1;
  if (winner === "X") return -1;
  if (winner === "draw") return 0;

  if (isMax) {
    let best = -Infinity;
    for (let i = 0; i < 9; i++) {
      if (!board[i]) {
        board[i] = "O";
        best = Math.max(best, minimax(false));
        board[i] = null;
      }
    }
    return best;
  } else {
    let best = Infinity;
    for (let i = 0; i < 9; i++) {
      if (!board[i]) {
        board[i] = "X";
        best = Math.min(best, minimax(true));
        board[i] = null;
      }
    }
    return best;
  }
}

function getWinner() {
  const combos = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
  for (let [a,b,c] of combos) {
    if (board[a] && board[a]===board[b] && board[a]===board[c]) {
      winningCombo = [a,b,c];
      return board[a];
    }
  }
  if (!board.includes(null)) { winningCombo = null; return "draw"; }
  winningCombo = null;
  return null;
}

function checkWinner() {
  const winner = getWinner();
  if (!winner) return false;
  gameOver = true;
  if (winner === "draw") {
    resultDiv.innerText = "Empate!";
    statusDiv.innerText = "Fim";
    score.draw += 1;
  } else {
    resultDiv.innerText = `Vencedor: ${winner}`;
    statusDiv.innerText = "Fim";
    score[winner] += 1;
  }
  render();
  return true;
}

function resetGame(clearScore = false) {
  board = Array(9).fill(null);
  currentPlayer = "X";
  gameOver = false;
  winningCombo = null;
  resultDiv.innerText = "";
  statusDiv.innerText = "Sua vez";
  if (clearScore) score = { X: 0, O: 0, draw: 0 };
  render();
}

render();
</script>
</body>
</html>
