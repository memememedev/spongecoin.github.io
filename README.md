<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>$SPONGE | 我准备好了！赚大钱！</title>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka+One&display=swap" rel="stylesheet">
  <style>
    * { margin:0; padding:0; box-sizing:border-box; }
    body {
      background: #87CEEB;
      font-family: 'Fredoka One', cursive;
      color: #fff;
      text-align: center;
      overflow-x: hidden;
    }
    .container { padding: 20px; }
    h1 {
      font-size: 3.5rem;
      text-shadow: 4px 4px 0 #FF69B4;
      margin: 20px 0;
      animation: bounce 2s infinite;
    }
    .sponge {
      width: 200px;
      height: 200px;
      background: #FFD700;
      border: 8px solid #FFA500;
      border-radius: 30px;
      margin: 20px auto;
      position: relative;
      box-shadow: 0 10px 20px rgba(0,0,0,0.3);
    }
    .eye {
      width: 50px; height: 60px;
      background: white;
      border-radius: 50%;
      display: inline-block;
      margin: 40px 20px;
      position: relative;
    }
    .dollar {
      font-size: 40px;
      font-weight: bold;
      position: absolute;
      top: 8px; left: 8px;
    }
    .btn {
      display: inline-block;
      margin: 20px;
      padding: 15px 30px;
      background: #FF69B4;
      color: white;
      text-decoration: none;
      border-radius: 50px;
      font-size: 1.5rem;
      box-shadow: 0 5px 15px rgba(0,0,0,0.3);
      transition: all 0.3s;
    }
    .btn:hover { transform: scale(1.1); background: #FF1493; }
    footer { margin-top: 50px; font-size: 0.9rem; opacity: 0.8; }

    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-20px); }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>我准备好了！</h1>
    <div class="sponge">
      <div class="eye"><div class="dollar">$</div></div>
      <div class="eye"><div class="dollar">$</div></div>
    </div>
    <h2>$SPONGE 海绵宝宝币</h2>
    <p>总供应：10 亿 | Solana 链 | 50% LP 已锁</p>
    
    <a href="https://raydium.io/swap/?inputCurrency=sol&outputCurrency=Sponge1uvcF5qW3xT9zK8eR7tP6yM4nB2aD9xJ5hG8kL" class="btn" target="_blank">
      🚀 立即购买 (Raydium)
    </a>
    <a href="https://t.me/SpongeArmy" class="btn" target="_blank">💬 TG 社区</a>
    <a href="https://twitter.com/SpongeCoin" class="btn" target="_blank">🐦 X 官方</a>

    <footer>
      $SPONGE 系 Meme 币，无内在价值，仅供娱乐。<br>
      CA: Sponge1uvcF5qW3xT9zK8eR7tP6yM4nB2aD9xJ5hG8kL
    </footer>
  </div>
</body>
</html>
