<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>TV do Lord - Real Madrid ao Vivo</title>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>

  <!-- GOOGLE ADSENSE - CÓDIGO OFICIAL (PRONTO) -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-2344403290232247"
       crossorigin="anonymous"></script>
</head>
<body style="margin: 0; padding: 0; background: #0b0b22 url('https://wallpapercave.com/wp/wp5484936.jpg') no-repeat center center fixed; background-size: cover; font-family: 'Orbitron', sans-serif; color: #fff; min-height: 100vh; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 20px; text-align: center;">

  <!-- TELA DE ANÚNCIO DO TIKTOK (5 SEGUNDOS) -->
  <div id="adContainer" style="display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: linear-gradient(45deg, #000000, #4a1a6a, #ff005c); color: white; z-index: 1000; flex-direction: column; justify-content: center; align-items: center; text-align: center; animation: glitch 2s infinite alternate;">
    <div style="font-size: 6rem; margin: 20px 0;">🎵</div>
    <div style="font-size: 2.2rem; font-weight: bold; color: #fff; text-shadow: 0 0 15px #ff005c, 0 0 25px #00ffe1; letter-spacing: 1px; animation: blink 1.5s step-start infinite;">
      @lordcris.animes.e.games
    </div>
    <p style="margin-top: 15px;">Seu conteúdo de animes e games é LENDÁRIO!</p>
    <div id="countdown" style="font-size: 2.5rem; margin-top: 30px; color: #00ff00;">5</div>
    <button id="skipBtn" style="margin-top: 40px; padding: 12px 30px; background: #1a1a1a; color: #888; border: 2px solid #555; border-radius: 50px; cursor: not-allowed; font-size: 1.1rem;">Pular anúncio (5s)</button>
  </div>

  <!-- PÁGINA PRINCIPAL -->
  <div class="container" style="max-width: 900px; width: 100%; padding: 40px; background: rgba(10, 15, 40, 0.85); backdrop-filter: blur(10px); border-radius: 20px; border: 1px solid #00a2ff; box-shadow: 0 0 30px rgba(0, 162, 255, 0.4), 0 0 60px rgba(255, 215, 0, 0.2); animation: pulse 3s infinite alternate;">
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Real_Madrid_CF.svg/1200px-Real_Madrid_CF.svg.png" alt="Logo Real Madrid" class="logo" style="width: 80px; height: 80px; margin: 0 auto 20px; border-radius: 50%; border: 3px solid #fff; box-shadow: 0 0 15px #fbbc05; animation: spin 8s linear infinite;"/>

    <h1 style="font-size: 2.8rem; color: #fff; text-shadow: 0 0 10px #00a2ff, 0 0 20px #00a2ff; margin-bottom: 20px; letter-spacing: 1px;">TV do Lord <span style="text-shadow: 0 0 15px #fbbc05, 0 0 25px #ff0000;">⚡</span></h1>
    <h2 style="color: #fbbc05;">Assista ao Real Madrid ao vivo!</h2>

    <button class="btn" onclick="showAd()" style="display: inline-block; margin-top: 20px; padding: 18px 40px; font-size: 1.4rem; font-weight: bold; color: #fff; background: linear-gradient(135deg, #00a2ff, #fbbc05); border: none; border-radius: 50px; cursor: pointer; transition: all 0.3s ease; text-transform: uppercase; letter-spacing: 1px; box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);">
      ▶️ REAL MADRID AO VIVO
    </button>

    <!-- PLAYER DE VÍDEO -->
    <div class="video-container" id="videoContainer" style="margin-top: 30px; display: none; width: 100%; overflow: hidden; border-radius: 12px; box-shadow: 0 0 25px rgba(0, 162, 255, 0.5);">
      <video id="videoPlayer" controls autoplay style="width: 100%; max-width: 640px; border-radius: 10px; background: #000;"></video>
    </div>

    <!-- ANÚNCIO DO GOOGLE ADSENSE (CENTRALIZADO) -->
    <div style="margin: 30px auto; text-align: center; max-width: 336px;">
      <ins class="adsbygoogle"
           style="display:block"
           data-ad-client="ca-pub-2344403290232247"
           data-ad-slot="1234567890"
           data-ad-format="auto"
           data-full-width-responsive="true"></ins>
      <script>
           (adsbygoogle = window.adsbygoogle || []).push({});
      </script>
    </div>

    <!-- BOTÃO DE DOAÇÃO (Nubank) -->
    <div class="donation-section" style="margin-top: 25px; padding: 15px; background: rgba(0, 0, 0, 0.4); border-radius: 12px; max-width: 400px; margin-left: auto; margin-right: auto;">
      <h3 style="color: #00ffe1; text-shadow: 0 0 10px rgba(0, 255, 225, 0.5); font-size: 1.3rem;">💙 Apoie o TV do Lord!</h3>
      <p style="font-size: 0.95rem; margin: 10px 0;">Seu apoio mantém o Real Madrid, animes e games no ar — sem travar, sem anúncios chatos. Qualquer valor ajuda!</p>
      <a 
        href="https://nubank.com.br/cobrar/109yaq/68a4d154-4472-4399-9afa-fe8cee56444a" 
        target="_blank" 
        style="
          display: inline-block;
          margin: 15px 0 5px;
          padding: 12px 25px;
          background: linear-gradient(45deg, #8C00BA, #00C8FF);
          color: white;
          font-weight: bold;
          text-decoration: none;
          border-radius: 50px;
          font-size: 1.1rem;
          box-shadow: 0 0 15px rgba(140, 0, 186, 0.6);
          transition: 0.3s;
        "
      >
        💰 DOAR AGORA (PIX)
      </a>
      <p style="font-size: 0.85rem; color: #aaa;">(Você será redirecionado para o Nubank)</p>
    </div>

    <!-- RODAPÉ -->
    <div class="footer" style="margin-top: 30px; font-size: 0.9rem; color: #aaa;">
      <p>Transmissão de alta qualidade | TV do Lord © 2025</p>
      <div style="display: inline-block; width: 60px; height: 60px; background: url('https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Real_Madrid_CF.svg/1200px-Real_Madrid_CF.svg.png') no-repeat center; background-size: contain; margin: 10px;"></div>
    </div>
  </div>

  <!-- ÁUDIO DE NOTIFICAÇÃO -->
  <audio id="notificationSound" src="https://assets.mixkit.co/sfx/preview/mixkit-software-interface-start-2574.mp3" preload="auto"></audio>

  <!-- SCRIPTS -->
  <script>
    const adContainer = document.getElementById('adContainer');
    const videoContainer = document.getElementById('videoContainer');
    const video = document.getElementById('videoPlayer');
    const countdown = document.getElementById('countdown');
    const skipBtn = document.getElementById('skipBtn');
    const notificationSound = document.getElementById('notificationSound');

    function showAd() {
      adContainer.style.display = 'flex';
      let timeLeft = 5;

      notificationSound.play().catch(() => console.log("Som bloqueado"));

      const timer = setInterval(() => {
        timeLeft--;
        countdown.textContent = timeLeft;
        if (timeLeft <= 0) {
          clearInterval(timer);
          skipBtn.textContent = "⏭️ PULAR AGORA";
          skipBtn.style.color = "#00ff00";
          skipBtn.style.cursor = "pointer";
          skipBtn.onclick = startStream;
          startStream();
        }
      }, 1000);

      setTimeout(() => {
        skipBtn.style.color = "#00ff00";
        skipBtn.style.cursor = "pointer";
        skipBtn.onclick = () => {
          adContainer.style.display = 'none';
          startStream();
        };
      }, 5000);
    }

    function startStream() {
      adContainer.style.display = 'none';
      videoContainer.style.display = 'block';

      const m3u8Url = "https://cloud7-l2-user98745241-2.s27-usa-cloudfront-net.online/secret_key/396a35a18e7b515ce6f39a4cafc84a11.m3u8";

      if (Hls.isSupported()) {
        const hls = new Hls();
        hls.loadSource(m3u8Url);
        hls.attachMedia(video);
        hls.on(Hls.Events.MANIFEST_PARSED, () => video.play().catch(e => console.error(e)));
        hls.on(Hls.Events.ERROR, (event, data) => data.fatal && alert("Erro no stream. Tente mais tarde."));
      } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
        video.src = m3u8Url;
        video.addEventListener('loadedmetadata', () => video.play().catch(e => console.error(e)));
      } else {
        alert("Seu navegador não suporta HLS. Use Chrome, Edge ou Safari.");
      }
    }
  </script>
</body>
</html>
