# Seni-seviyorum-
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bizi Özledim</title>
  <style>
    body {
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      background-color: #fff0f5;
      font-family: "Comic Sans MS", Arial, sans-serif;
      text-align: center;
    }
    #question {
      display: none;
      margin-top: 20px;
    }
    h2 {
      font-size: 24px;
      color: #d6336c;
    }
    button {
      padding: 12px 24px;
      font-size: 18px;
      margin: 10px;
      cursor: pointer;
      border: none;
      border-radius: 8px;
      transition: transform 0.2s;
    }
    button:hover {
      transform: scale(1.05);
    }
    .yes {
      background-color: #ff6b81;
      color: white;
    }
    .no {
      background-color: #888;
      color: white;
    }
    #animation {
      margin-top: 20px;
      display: none;
    }
    .heart {
      color: red;
      font-size: 48px;
      animation: rise 1.5s ease-out infinite;
    }
    @keyframes rise {
      0% { transform: translateY(0); opacity: 1; }
      100% { transform: translateY(-100px); opacity: 0; }
    }
  </style>
</head>
<body>
  <div id="videoWrapper">
    <!-- YouTube embed -->
    <iframe id="ytplayer" width="560" height="315"
      src="https://www.youtube.com/embed/2Q5auYik7iY?autoplay=1&controls=0"
      frameborder="0" allow="autoplay; encrypted-media" allowfullscreen>
    </iframe>
  </div>

  <div id="question">
    <h2>Bizi özledim ❤️ Yeniden mutlu olalım mı?</h2>
    <button class="yes" id="yesBtn">Evet 💖</button>
    <button class="no" id="noBtn">Biraz düşüneyim 🙈</button>
  </div>

  <div id="animation">
    <div class="heart">❤️</div>
    <div class="heart" style="animation-delay: 0.5s">❤️</div>
    <div class="heart" style="animation-delay: 1s">❤️</div>
  </div>

  <script>
    const iframe = document.getElementById('ytplayer');
    const questionDiv = document.getElementById('question');
    const videoWrapper = document.getElementById('videoWrapper');
    const animationDiv = document.getElementById('animation');
    const yesBtn = document.getElementById('yesBtn');
    const noBtn = document.getElementById('noBtn');

    // Videonun süresine göre ayarlayabilirsin (ms cinsinden).
    // Örneğin 20 saniyelik video için: 20000
    const waitTime = 20000;

    setTimeout(() => {
      videoWrapper.style.display = 'none';
      questionDiv.style.display = 'block';
    }, waitTime);

    yesBtn.addEventListener('click', () => {
      questionDiv.style.display = 'none';
      animationDiv.style.display = 'block';
    });

    noBtn.addEventListener('click', () => {
      noBtn.textContent = "Ama ben bizi çok özledim 💔";
      noBtn.disabled = true;
    });
  </script>
</body>
</html>
