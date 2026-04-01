# Snake Game 規格書 (Specification)

## 1. 系統總覽
- 本專案為瀏覽器上的經典貪食蛇遊戲，使用 HTML / CSS / JavaScript (vanilla JS)。
- 遊戲在一個 30 × 30 的方格地圖上進行，蛇透過鍵盤方向鍵移動、吃食物加分並變長，撞到自己會結束遊戲。
- 使用者介面提供 **Start(重新開始)** 按鈕、**Pause(暫停)** 按鈕，以及分數顯示。

## 2. 資料結構 (Data Structures)

### 2.1 全域常數
- `GRID_SIZE: number = 30`
  - 定義棋盤的寬度與高度(單位為格子數)。

### 2.2 DOM 元素
- `board: HTMLElement`
  - 對應 [index.html](index.html) 中的 `#gameBoard`，作為地圖格子的容器。

### 2.3 遊戲狀態變數
在 [main.js](main.js) 開頭以 `let` 宣告：
- `snake: Array<{ x: number, y: number }>`
  - 蛇身座標陣列，**索引 0 為蛇頭**。
  - 每一節身體為一個物件：`{ x, y }`，以格子座標表示。
- `direction: { x: number, y: number }`
  - 目前實際移動方向向量（單位為「格」／每次更新）。
- `nextDirection: { x: number, y: number }`
  - 下一個方向（由鍵盤事件更新），每次移動前會先將 `direction = { ...nextDirection }`。
- `food: { x: number, y: number }`
  - 目前食物所在格子座標。
- `score: number`
  - 玩家目前分數，吃到一個食物 +1。
- `speed: number`
  - 遊戲迴圈間隔 (ms)，數值越小更新越快；每吃一個食物會略為加速。
- `gameInterval: number | null`
  - `setInterval` 產生的計時器 ID，用來控制遊戲主迴圈。
- `isRunning: boolean`
  - 遊戲是否處於「進行中」狀態。
  - `startGame()` 時設定為 `true`，蛇死亡時設為 `false`。

## 3. 地圖繪製 (Board Rendering)

### 3.1 HTML 結構
- [index.html](index.html)
  - `#gameBoard`：承載整個遊戲棋盤。
  - `#controls`：包含按鈕與分數顯示。

### 3.2 CSS 佈局
- [style.css](style.css)
  - `#gameBoard`
    - 寬高皆為 600px。
    - `display: grid;`
    - `grid-template-columns: repeat(30, 1fr);`
    - `grid-template-rows: repeat(30, 1fr);`
    - 形成 30 × 30 的均分格子。
  - `.cell`
    - 棋盤中的單一格子 `div`，用 CSS grid 自動排列。
  - `.snake`
    - 套用在蛇身所在格子上，背景為 `var(--primary)` (白色)。
  - `.food`
    - 套用在食物所在格子上，背景為 `var(--accent)` (紅色)。

### 3.3 棋盤初始化邏輯
- 函式：`initBoard()` in [main.js](main.js)
  - 先將 `board.innerHTML = ''` 清空原有內容。
  - 巢狀迴圈 `y: 0..GRID_SIZE-1`, `x: 0..GRID_SIZE-1`：
    - 為每一個 `(x, y)` 建立一個 `div.cell`。
    - 使用 `dataset.x`、`dataset.y` 存座標，方便之後查找。
    - 依序 append 至 `#gameBoard`，完成整個棋盤。

## 4. 遊戲邏輯與流程 (Game Flow)

### 4.1 遊戲開始與重新開始 (Start / Restart)
- 函式：`startGame()`
  - 清除舊的 `gameInterval` 計時器。
  - 呼叫 `initBoard()` 重新繪製棋盤格子。
  - 初始化蛇身：`snake = [{ x: 2, y: 0 }, { x: 1, y: 0 }, { x: 0, y: 0 }]`
    - 蛇頭起始於 `(2, 0)`，向右水平排列三節。
  - 設定初始方向：`direction = { x: 1, y: 0 }` (向右)，`nextDirection` 同步。
  - 生成一個新的食物：`food = randomFood()`。
  - 分數歸零：`score = 0`，並更新畫面上的 `#score` 文字。
  - 設定初始速度：`speed = 200` ms。
  - `isRunning = true`。
  - 啟動主迴圈：`gameInterval = setInterval(gameLoop, speed)`。
- UI 綁定：
  - `#startBtn` 的 click 事件呼叫 `startGame()`。
  - 因為 `startGame()` 會完全重置狀態，所以此按鈕同時扮演「開始」與「重新開始」的功能。

### 4.2 暫停 / 繼續 (Pause / Resume)
- 函式：`togglePause()`
  - 若 `!isRunning`（遊戲已結束），直接 `return`，不做任何事。
  - 若 `gameInterval` 目前存在：
    - `clearInterval(gameInterval)` 並將其設成 `null` → 視為「暫停」，不再自動呼叫 `gameLoop()`。
  - 否則（`gameInterval == null` 且 `isRunning == true`）：
    - 重新呼叫 `setInterval(gameLoop, speed)` → 視為「繼續」。
- UI 綁定：
  - `#pauseBtn` 的 click 事件呼叫 `togglePause()`。

### 4.3 主迴圈 (Game Loop)
- 函式：`gameLoop()`
  - 若 `!isRunning` 則直接 `return`，不再更新。
  - 依序呼叫：
    1. `update()`：更新資料狀態（蛇位置、碰撞、吃食物、加分、加速）。
    2. `draw()`：依最新狀態重新繪製棋盤上的蛇與食物。
- 執行頻率：由 `speed` 變數控制，單位為毫秒，使用 `setInterval(gameLoop, speed)` 啟動。

## 5. 移動與控制 (Movement & Input)

### 5.1 鍵盤方向鍵控制
- 函式：`handleKey(e: KeyboardEvent)`
  - 建立 `dirs` 對照表：
    - `ArrowUp    → { x: 0,  y: -1 }`
    - `ArrowDown  → { x: 0,  y: 1 }`
    - `ArrowLeft  → { x: -1, y: 0 }`
    - `ArrowRight → { x: 1,  y: 0 }`
  - 根據 `e.code` 取得 `newDir`。
  - 若 `newDir` 存在，並且不允許直接反向（`newDir.x + direction.x !== 0 || newDir.y + direction.y !== 0`），
    - 則將 `nextDirection = newDir`。
- UI 綁定：
  - `window.addEventListener('keydown', handleKey)`。
  - 因此玩家可用方向鍵在地圖上操控貪食蛇移動。

### 5.2 蛇頭位移計算
- 函式：`moveSnake()`
  - 先將 `direction = { ...nextDirection }`，確保每個 game tick 僅採用最新合法方向。
  - 取目前蛇頭 `head = snake[0]`。
  - 計算新蛇頭：`{ x: head.x + direction.x, y: head.y + direction.y }`。
  - 將結果丟入 `wrapPosition()` 處理邊界（地圖邊緣傳送）。

### 5.3 地圖邊緣傳送 (Wrap Around)
- 函式：`wrapPosition({ x, y })`
  - 若 `x < 0` ⇒ `x = GRID_SIZE - 1`。
  - 若 `x >= GRID_SIZE` ⇒ `x = 0`。
  - 若 `y < 0` ⇒ `y = GRID_SIZE - 1`。
  - 若 `y >= GRID_SIZE` ⇒ `y = 0`。
  - 回傳調整後的 `{ x, y }`。
- 效果：
  - 蛇從左邊界走出會從右邊界出現，從上走出會從下出現，反之亦然。

## 6. 食物系統 (Food System)

### 6.1 食物生成
- 函式：`randomFood()`
  - 回傳一組亂數座標：
    - `x = Math.floor(Math.random() * GRID_SIZE)`
    - `y = Math.floor(Math.random() * GRID_SIZE)`
  - **目前實作未檢查是否與蛇身重疊**，理論上有機會生成在蛇身上。
- `startGame()` 與 `handleFood()` 會呼叫 `randomFood()` 產生新食物。

### 6.2 吃食物與加分、加速、變長
- 函式：`handleFood(head)`
  - 若 `head.x === food.x && head.y === food.y`：
    - `score++`，並更新 `#score` 文字為 `Score: ${score}`。
    - 重新生成食物：`food = randomFood()`。
    - 提升速度：`speed = Math.max(10, speed - 2)`（最小間隔 10ms）。
    - 重新設定計時器：
      - `clearInterval(gameInterval)`
      - `gameInterval = setInterval(gameLoop, speed)`
    - 回傳 `true` 表示有吃到食物。
  - 否則回傳 `false`。
- 與蛇變長的關係：
  - 在 `update()` 中，蛇每次 `snake.unshift(newHead)` 後，
    - 若 `!handleFood(newHead)` 則會 `snake.pop()`（維持長度）。
    - 若回傳 `true`（吃到食物），則不 `pop()`，蛇身長度 +1。

## 7. 碰撞與死亡條件 (Collision & Death)

### 7.1 自撞檢測
- 函式：`isCollision({ x, y })`
  - 回傳 `snake.some(seg => seg.x === x && seg.y === y)`。
  - 用於判斷新蛇頭位置是否已被蛇身佔據。

### 7.2 更新邏輯與死亡處理
- 函式：`update()`
  1. 呼叫 `moveSnake()` 計算新蛇頭座標 `newHead`。
  2. 若 `isCollision(newHead)` 為 `true`：
     - `clearInterval(gameInterval)`。
     - `isRunning = false`。
     - `alert('Game Over')` 顯示結束對話框。
     - `return`，不再進一步更新蛇與食物。
  3. 若未死亡：
     - 先 `snake.unshift(newHead)`，將新頭插入陣列前端。
     - 呼叫 `handleFood(newHead)`：
       - 若為 `false`（沒吃到食物）：`snake.pop()` 移除尾巴，維持原長度。
       - 若為 `true`：不移除尾巴 ⇒ 蛇身長度增加 1 節。

## 8. 畫面更新 (Rendering)

### 8.1 取得格子元素
- 函式：`getCell(x, y)`
  - 使用 `document.querySelector('.cell[data-x="x"][data-y="y"]')` 查找特定座標的格子。

### 8.2 清除畫面
- 函式：`clearBoard()`
  - `document.querySelectorAll('.cell').forEach(c => c.classList.remove('snake', 'food'))`。
  - 將所有格子的 `.snake` 與 `.food` 樣式清掉。

### 8.3 繪製食物與蛇
- 函式：`drawFood()`
  - 呼叫 `getCell(food.x, food.y)`，若存在則加上 `.food` class。
- 函式：`drawSnake()`
  - 對 `snake` 陣列每一節：
    - 呼叫 `getCell(segment.x, segment.y)`。
    - 若存在則加上 `.snake` class。
- 函式：`draw()`
  - 先 `clearBoard()`，再依序 `drawFood()`、`drawSnake()`。

## 9. UI 元件與事件綁定 (UI & Events)

### 9.1 控制面板
- [index.html](index.html)
  - `#startBtn`：Start 按鈕，對應 `startGame()`。
  - `#pauseBtn`：Pause 按鈕，對應 `togglePause()`。
  - `#score`：顯示目前分數，格式為 `Score: <number>`。

### 9.2 事件綁定總覽
- 在 [main.js](main.js) 結尾：
  - `document.getElementById('startBtn').addEventListener('click', startGame);`
  - `document.getElementById('pauseBtn').addEventListener('click', togglePause);`
  - `window.addEventListener('keydown', handleKey);`
  - `initBoard();` 於載入時初始化棋盤。

## 10. 已知限制與未來可擴充項目 (Known Limitations & Future Work)

- 食物生成目前可能出現在蛇身上，未做避開邏輯。
- 撞牆目前採用「傳送」而非結束遊戲，如需經典規則可在 `wrapPosition` 或 `update` 中改為死亡判定。
- 暫停狀態下，`isRunning` 仍為 `true`，是透過是否有 `gameInterval` 來區分是否真正在跑迴圈。
- 尚未實作難度選擇、關卡或牆壁障礙等進階功能，可在此規格書基礎上持續擴充。
