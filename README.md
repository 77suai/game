<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>五子棋 - 人机对战</title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background: #1a1a2e;
    font-family: 'Segoe UI', 'Microsoft YaHei', sans-serif;
    color: #fff;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
}
.container {
    text-align: center;
    max-width: 680px;
    width: 100%;
    padding: 10px;
}
.header { margin-bottom: 12px; }
.header h1 {
    font-size: 2rem;
    background: linear-gradient(135deg, #ff9800, #ff5722);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 10px;
}
.info-board {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}
.info-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 10px;
    padding: 6px 16px;
    min-width: 70px;
}
.info-item .label { font-size: 0.7rem; color: #888; letter-spacing: 1px; }
.info-item .value { font-size: 1.4rem; font-weight: bold; color: #ff9800; }
.game-wrapper {
    position: relative;
    display: inline-block;
    border: 2px solid rgba(255,255,255,0.15);
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 0 30px rgba(255,152,0,0.1);
}
canvas { display: block; background: #2c2c2c; cursor: pointer; }
.status-bar {
    margin: 10px 0;
    font-size: 1rem;
    color: #ccc;
    min-height: 24px;
}
.status-bar .highlight { color: #ff9800; font-weight: bold; }
.status-bar .ai-thinking { color: #64b5f6; }
.buttons {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-top: 8px;
    flex-wrap: wrap;
}
.action-btn {
    padding: 8px 18px;
    font-size: 0.85rem;
    border: 1px solid rgba(255,255,255,0.2);
    border-radius: 20px;
    background: rgba(255,255,255,0.08);
    color: #fff;
    cursor: pointer;
    transition: background 0.2s, transform 0.15s;
}
.action-btn:hover { background: rgba(255,255,255,0.15); }
.action-btn:active { transform: scale(0.95); }
.action-btn.primary {
    background: linear-gradient(135deg, #ff9800, #ff5722);
    border: none;
}
.action-btn.primary:hover {
    box-shadow: 0 0 16px rgba(255,152,0,0.4);
}
.overlay {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: rgba(0,0,0,0.85);
    border-radius: 6px;
    z-index: 10;
    transition: opacity 0.3s;
}
.overlay.hidden { display: none; }
.overlay h2 { font-size: 1.6rem; margin-bottom: 8px; }
.overlay p { font-size: 0.9rem; margin-bottom: 4px; color: #ccc; }
.overlay p span { color: #ff9800; font-weight: bold; }
.overlay button {
    margin-top: 12px;
    padding: 10px 32px;
    font-size: 0.95rem;
    border: none;
    border-radius: 20px;
    background: linear-gradient(135deg, #ff9800, #ff5722);
    color: #fff;
    cursor: pointer;
    font-weight: bold;
    transition: transform 0.2s, box-shadow 0.2s;
}
.overlay button:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px rgba(255,152,0,0.4);
}
.hint { margin-top: 8px; font-size: 0.7rem; color: #555; }
@media (max-width: 500px) {
    .header h1 { font-size: 1.5rem; }
    .info-board { gap: 10px; }
    .info-item { padding: 4px 11px; min-width: 55px; }
    .info-item .value { font-size: 1.1rem; }
    .buttons { gap: 6px; }
    .action-btn { padding: 6px 13px; font-size: 0.75rem; }
}
</style>
</head>
<body>
<div class="container">
    <div class="header">
        <h1>⚫ 五子棋</h1>
        <div class="info-board">
            <div class="info-item">
                <span class="label">你</span>
                <span id="playerScore" class="value">0</span>
            </div>
            <div class="info-item">
                <span class="label">AI</span>
                <span id="aiScore" class="value">0</span>
            </div>
            <div class="info-item">
                <span class="label">平局</span>
                <span id="drawScore" class="value">0</span>
            </div>
        </div>
    </div>
    <div class="game-wrapper" id="gameWrapper">
        <canvas id="board"></canvas>
        <div id="winScreen" class="overlay hidden">
            <h2 id="winTitle">🏆</h2>
            <p id="winText"></p>
            <button id="replayBtn">再来一局</button>
        </div>
        <div id="startScreen" class="overlay">
            <h2>⚫ 五子棋</h2>
            <p>你执<span>黑棋</span>先手</p>
            <p>AI 执<span>白棋</span>后手</p>
            <button id="startBtn">开始游戏</button>
        </div>
    </div>
    <div class="status-bar">
        <span id="turnText">点击「开始游戏」</span>
    </div>
    <div class="buttons">
        <button id="undoBtn" class="action-btn">↩ 悔棋</button>
        <button id="resetBtn" class="action-btn primary">🔄 新游戏</button>
    </div>
    <p class="hint">点击棋盘落子 · 黑棋先手 · 五子连珠即胜</p>
</div>

<script>
// ============ 配置 ============
const BOARD_SIZE = 15;
const CELL = 38;
const MARGIN = 30;
const PIECE_R = CELL / 2 - 3;
const CANVAS_W = BOARD_SIZE * CELL + MARGIN * 2;
const CANVAS_H = CANVAS_W;

const canvas = document.getElementById('board');
const ctx = canvas.getContext('2d');
canvas.width = CANVAS_W;
canvas.height = CANVAS_H;

const gameWrapper = document.getElementById('gameWrapper');
gameWrapper.style.width = CANVAS_W + 'px';

// ============ DOM 元素 ============
const playerScoreEl = document.getElementById('playerScore');
const aiScoreEl = document.getElementById('aiScore');
const drawScoreEl = document.getElementById('drawScore');
const turnText = document.getElementById('turnText');
const winScreen = document.getElementById('winScreen');
const startScreen = document.getElementById('startScreen');
const winTitle = document.getElementById('winTitle');
const winText = document.getElementById('winText');

// ============ 颜色 ============
const COLORS = {
    bg: '#2c2c2c',
    board: '#dcb35c',
    line: '#4a3728',
    black: '#1a1a1a',
    blackHighlight: '#444',
    white: '#f5f5f5',
    whiteHighlight: '#fff',
    highlight: '#ff5252',
    lastMarker: '#ff0000',
};

// ============ 游戏状态 ============
let board = [];
let current = 1;       // 1=黑(玩家), -1=白(AI)
let history = [];
let gameOver = true;
let winLine = [];
let lastMove = null;
let aiThinking = false;
let hoverPos = null;
let playerWins = 0, aiWins = 0, draws = 0;
let gameStarted = false;

// 从 localStorage 加载记录
const saved = localStorage.getItem('gomokuRecord');
if (saved) {
    try {
        const d = JSON.parse(saved);
        playerWins = d.player || 0;
        aiWins = d.ai || 0;
        draws = d.draw || 0;
    } catch(e) {}
}

// ============ AI ============
const AI = {
    dirs: [[0,1],[1,0],[1,1],[1,-1]],

    getMove(board, player) {
        if (history.length === 0) return [7, 7];

        let candidates = this._getCandidates(board);
        let bestScore = -Infinity;
        let bestMoves = [];

        for (const [r, c] of candidates) {
            const score = this._evaluate(board, r, c, player);
            if (score > bestScore) {
                bestScore = score;
                bestMoves = [[r, c]];
            } else if (score === bestScore) {
                bestMoves.push([r, c]);
            }
        }

        // 直接能赢就下
        for (const [r, c] of bestMoves) {
            board[r][c] = player;
            if (this._checkWin(board, r, c, player)) {
                board[r][c] = 0;
                return [r, c];
            }
            board[r][c] = 0;
        }

        // 必须堵对手
        const opp = -player;
        for (const [r, c] of candidates) {
            board[r][c] = opp;
            if (this._checkWin(board, r, c, opp)) {
                board[r][c] = 0;
                return [r, c];
            }
            board[r][c] = 0;
        }

        return bestMoves[Math.floor(Math.random() * bestMoves.length)];
    },

    _getCandidates(board) {
        const s = new Set();
        for (let r = 0; r < BOARD_SIZE; r++) {
            for (let c = 0; c < BOARD_SIZE; c++) {
                if (board[r][c] !== 0) {
                    for (let dr = -2; dr <= 2; dr++) {
                        for (let dc = -2; dc <= 2; dc++) {
                            const nr = r + dr, nc = c + dc;
                            if (nr >= 0 && nr < BOARD_SIZE && nc >= 0 && nc < BOARD_SIZE && board[nr][nc] === 0) {
                                s.add(nr * BOARD_SIZE + nc);
                            }
                        }
                    }
                }
            }
        }
        return [...s].map(v => [Math.floor(v / BOARD_SIZE), v % BOARD_SIZE]);
    },

    _checkWin(board, r, c, player) {
        for (const [dr, dc] of this.dirs) {
            let count = 1;
            for (let i = 1; i < 5; i++) {
                const nr = r + dr * i, nc = c + dc * i;
                if (nr >= 0 && nr < BOARD_SIZE && nc >= 0 && nc < BOARD_SIZE && board[nr][nc] === player) count++;
                else break;
            }
            for (let i = 1; i < 5; i++) {
                const nr = r - dr * i, nc = c - dc * i;
                if (nr >= 0 && nr < BOARD_SIZE && nc >= 0 && nc < BOARD_SIZE && board[nr][nc] === player) count++;
                else break;
            }
            if (count >= 5) return true;
        }
        return false;
    },

    _evaluate(board, r, c, player) {
        board[r][c] = player;
        const opp = -player;
        let attack = this._evalPos(board, r, c, player);
        board[r][c] = opp;
        let defense = this._evalPos(board, r, c, opp);
        board[r][c] = 0;
        return attack * 1.1 + defense;
    },

    _evalPos(board, r, c, player) {
        let total = 0;
        for (const [dr, dc] of this.dirs) {
            total += this._evalLine(board, r, c, dr, dc, player);
        }
        return total;
    },

    _evalLine(board, r, c, dr, dc, player) {
        let count = 1, block = 0;

        // 正方向
        let blocked = false;
        for (let i = 1; i < 5; i++) {
            const nr = r + dr * i, nc = c + dc * i;
            if (nr >= 0 && nr < BOARD_SIZE && nc >= 0 && nc < BOARD_SIZE) {
                if (board[nr][nc] === player) count++;
                else if (board[nr][nc] === 0) break;
                else { blocked = true; break; }
            } else { blocked = true; break; }
        }
        if (blocked) block++;

        // 反方向
        blocked = false;
        for (let i = 1; i < 5; i++) {
            const nr = r - dr * i, nc = c - dc * i;
            if (nr >= 0 && nr < BOARD_SIZE && nc >= 0 && nc < BOARD_SIZE) {
                if (board[nr][nc] === player) count++;
                else if (board[nr][nc] === 0) break;
                else { blocked = true; break; }
            } else { blocked = true; break; }
        }
        if (blocked) block++;

        if (count >= 5) return 1000000;
        if (block === 0) {
            if (count === 4) return 50000;
            if (count === 3) return 5000;
            if (count === 2) return 500;
            if (count === 1) return 50;
        } else if (block === 1) {
            if (count === 4) return 5000;
            if (count === 3) return 500;
            if (count === 2) return 50;
        }
        return 0;
    }
};

// ============ 游戏逻辑 ============
function initBoard() {
    board = Array.from({ length: BOARD_SIZE }, () => Array(BOARD_SIZE).fill(0));
    current = 1;
    history = [];
    gameOver = false;
    winLine = [];
    lastMove = null;
    aiThinking = false;
    hoverPos = null;
    updateTurnText();
    drawBoard();
}

function updateTurnText() {
    if (gameOver) return;
    turnText.innerHTML = aiThinking
        ? '<span class="ai-thinking">AI 思考中...</span>'
        : '轮到 <span class="highlight">你（●）</span> 落子';
}

function placePiece(r, c) {
    board[r][c] = current;
    history.push({ r, c, p: current });
    lastMove = { r, c };

    // 检查胜利
    const wl = checkWin(r, c, current);
    if (wl) {
        winLine = wl;
        gameOver = true;
        if (current === 1) {
            playerWins++;
            winTitle.textContent = '🎉 你赢了！';
            winText.innerHTML = '你战胜了 AI！<br>厉害！';
        } else {
            aiWins++;
            winTitle.textContent = '😔 AI 赢了';
            winText.innerHTML = 'AI 更胜一筹<br>再来一局吧！';
        }
        saveRecord();
        drawBoard();
        winScreen.classList.remove('hidden');
        return;
    }

    // 平局
    if (history.length === BOARD_SIZE * BOARD_SIZE) {
        gameOver = true;
        draws++;
        winTitle.textContent = '🤝 平局';
        winText.innerHTML = '棋盘已满，势均力敌！';
        saveRecord();
        drawBoard();
        winScreen.classList.remove('hidden');
        return;
    }

    // 切换
    current *= -1;
    drawBoard();

    // AI 走
    if (current === -1 && !gameOver) {
        aiThinking = true;
        updateTurnText();
        setTimeout(aiMove, 100);
    }
}

function aiMove() {
    if (gameOver) return;
    const [r, c] = AI.getMove(board, -1);
    aiThinking = false;
    placePiece(r, c);
}

function checkWin(r, c, player) {
    const dirs = [[1,0],[0,1],[1,1],[1,-1]];
    for (const [dr, dc] of dirs) {
        let line = [{ r, c }];
        for (let i = 1; i < 5; i++) {
            const nr = r + dr * i, nc = c + dc * i;
            if (nr >= 0 && nr < BOARD_SIZE && nc >= 0 && nc < BOARD_SIZE && board[nr][nc] === player)
                line.push({ r: nr, c: nc });
            else break;
        }
        for (let i = 1; i < 5; i++) {
            const nr = r - dr * i, nc = c - dc * i;
            if (nr >= 0 && nr < BOARD_SIZE && nc >= 0 && nc < BOARD_SIZE && board[nr][nc] === player)
                line.unshift({ r: nr, c: nc });
            else break;
        }
        if (line.length >= 5) return line.slice(0, 5);
    }
    return null;
}

function undo() {
    if (gameOver || aiThinking || history.length < 2) return;
    for (let i = 0; i < 2; i++) {
        if (!history.length) break;
        const { r, c } = history.pop();
        board[r][c] = 0;
    }
    current = 1;
    lastMove = history.length ? history[history.length - 1] : null;
    winLine = [];
    updateTurnText();
    drawBoard();
}

function saveRecord() {
    localStorage.setItem('gomokuRecord', JSON.stringify({ player: playerWins, ai: aiWins, draw: draws }));
    playerScoreEl.textContent = playerWins;
    aiScoreEl.textContent = aiWins;
    drawScoreEl.textContent = draws;
}

// ============ 绘制 ============
function drawBoard() {
    ctx.clearRect(0, 0, CANVAS_W, CANVAS_H);
    const m = MARGIN;

    // 棋盘底色
    ctx.fillStyle = COLORS.board;
    ctx.fillRect(m - 10, m - 10, BOARD_SIZE * CELL + 20, BOARD_SIZE * CELL + 20);
    ctx.strokeStyle = COLORS.line;
    ctx.lineWidth = 3;
    ctx.strokeRect(m - 10, m - 10, BOARD_SIZE * CELL + 20, BOARD_SIZE * CELL + 20);

    // 网格线
    ctx.strokeStyle = COLORS.line;
    ctx.lineWidth = 1;
    for (let i = 0; i < BOARD_SIZE; i++) {
        const p = m + i * CELL;
        ctx.beginPath(); ctx.moveTo(m, p); ctx.lineTo(m + BOARD_SIZE * CELL, p); ctx.stroke();
        ctx.beginPath(); ctx.moveTo(p, m); ctx.lineTo(p, m + BOARD_SIZE * CELL); ctx.stroke();
    }

    // 星位
    const stars = [[3,3],[3,7],[3,11],[7,3],[7,7],[7,11],[11,3],[11,7],[11,11]];
    ctx.fillStyle = COLORS.line;
    for (const [r, c] of stars) {
        const cx = m + c * CELL, cy = m + r * CELL;
        ctx.beginPath(); ctx.arc(cx, cy, 4, 0, Math.PI * 2); ctx.fill();
    }

    // 棋子
    for (let r = 0; r < BOARD_SIZE; r++) {
        for (let c = 0; c < BOARD_SIZE; c++) {
            if (board[r][c] !== 0) drawPiece(r, c, board[r][c]);
        }
    }

    // 获胜高亮
    for (const { r, c } of winLine) drawHighlight(r, c);

    // 最后落子标记
    if (lastMove && !gameOver) {
        const cx = m + lastMove.c * CELL, cy = m + lastMove.r * CELL;
        ctx.fillStyle = COLORS.lastMarker;
        ctx.beginPath(); ctx.arc(cx, cy, 3, 0, Math.PI * 2); ctx.fill();
    }

    // 悬停预览
    if (hoverPos && !gameOver && !aiThinking && current === 1) {
        const { r, c } = hoverPos;
        if (board[r][c] === 0) {
            const cx = m + c * CELL, cy = m + r * CELL;
            ctx.globalAlpha = 0.3;
            drawPiece(r, c, 1);
            ctx.globalAlpha = 1;
        }
    }
}

function drawPiece(r, c, player) {
    const cx = MARGIN + c * CELL, cy = MARGIN + r * CELL;
    const rad = PIECE_R;

    if (player === 1) {
        // 黑棋
        ctx.fillStyle = COLORS.black;
        ctx.beginPath(); ctx.arc(cx, cy, rad, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#000'; ctx.lineWidth = 0.5; ctx.stroke();
        // 高光
        ctx.fillStyle = COLORS.blackHighlight;
        ctx.beginPath(); ctx.arc(cx - rad + 6, cy - rad + 6, rad * 0.35, 0, Math.PI * 2); ctx.fill();
    } else {
        // 白棋
        ctx.fillStyle = COLORS.white;
        ctx.beginPath(); ctx.arc(cx, cy, rad, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#999'; ctx.lineWidth = 0.5; ctx.stroke();
        // 高光
        ctx.fillStyle = COLORS.whiteHighlight;
        ctx.beginPath(); ctx.arc(cx - rad + 5, cy - rad + 5, rad * 0.3, 0, Math.PI * 2); ctx.fill();
    }
}

function drawHighlight(r, c) {
    const cx = MARGIN + c * CELL, cy = MARGIN + r * CELL;
    ctx.strokeStyle = COLORS.highlight;
    ctx.lineWidth = 2.5;
    ctx.beginPath();
    ctx.arc(cx, cy, PIECE_R + 5, 0, Math.PI * 2);
    ctx.setLineDash([4, 3]);
    ctx.stroke();
    ctx.setLineDash([]);
}

// ============ 事件处理 ============
function getBoardPos(e) {
    const rect = canvas.getBoundingClientRect();
    const scaleX = CANVAS_W / rect.width;
    const scaleY = CANVAS_H / rect.height;
    const mx = (e.clientX - rect.left) * scaleX;
    const my = (e.clientY - rect.top) * scaleY;
    const c = Math.round((mx - MARGIN) / CELL);
    const r = Math.round((my - MARGIN) / CELL);
    return { r, c };
}

canvas.addEventListener('click', (e) => {
    if (gameOver || aiThinking || current !== 1) return;
    const { r, c } = getBoardPos(e);
    if (r < 0 || r >= BOARD_SIZE || c < 0 || c >= BOARD_SIZE) return;
    if (board[r][c] !== 0) return;
    placePiece(r, c);
});

canvas.addEventListener('mousemove', (e) => {
    if (gameOver || aiThinking) {
        if (hoverPos) { hoverPos = null; drawBoard(); }
        return;
    }
    const { r, c } = getBoardPos(e);
    const newHover = (r >= 0 && r < BOARD_SIZE && c >= 0 && c < BOARD_SIZE) ? { r, c } : null;
    if (JSON.stringify(hoverPos) !== JSON.stringify(newHover)) {
        hoverPos = newHover;
        drawBoard();
    }
});

canvas.addEventListener('mouseleave', () => {
    if (hoverPos) { hoverPos = null; drawBoard(); }
});

// 触屏支持
canvas.addEventListener('touchstart', (e) => {
    e.preventDefault();
    if (gameOver || aiThinking || current !== 1) return;
    const touch = e.touches[0];
    const { r, c } = getBoardPos(touch);
    if (r < 0 || r >= BOARD_SIZE || c < 0 || c >= BOARD_SIZE) return;
    if (board[r][c] !== 0) return;
    placePiece(r, c);
}, { passive: false });

// 按钮
document.getElementById('startBtn').addEventListener('click', () => {
    startScreen.classList.add('hidden');
    gameStarted = true;
    initBoard();
});

document.getElementById('replayBtn').addEventListener('click', () => {
    winScreen.classList.add('hidden');
    initBoard();
});

document.getElementById('resetBtn').addEventListener('click', () => {
    winScreen.classList.add('hidden');
    startScreen.classList.add('hidden');
    gameStarted = true;
    initBoard();
});

document.getElementById('undoBtn').addEventListener('click', undo);

// 键盘
document.addEventListener('keydown', (e) => {
    if (e.key === 'u' || e.key === 'U' || (e.key === 'z' && (e.ctrlKey || e.metaKey))) {
        e.preventDefault();
        undo();
    }
    if (e.key === 'r' || e.key === 'R') {
        e.preventDefault();
        winScreen.classList.add('hidden');
        startScreen.classList.add('hidden');
        gameStarted = true;
        initBoard();
    }
});

// ============ 初始化 ============
playerScoreEl.textContent = playerWins;
aiScoreEl.textContent = aiWins;
drawScoreEl.textContent = draws;
initBoard();
drawBoard();
// 初始显示开始画面
startScreen.classList.remove('hidden');
gameOver = true;
</script>
</body>
</html>
