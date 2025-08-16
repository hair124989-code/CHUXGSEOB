<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>CHUXGSEOB | Sound & Media Artist</title>
  <meta name="description" content="CHUXGSEOB — 사운드·미디어 아티스트 포트폴리오" />
  <meta property="og:title" content="CHUXGSEOB" />
  <meta property="og:description" content="사운드·미디어 아티스트 포트폴리오" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="assets/og.jpg" />
  <style>
    /* —— 기본 스타일 —— */
    :root {
      --bg: #0f1012;
      --fg: #e8e9ec;
      --muted: #a9acb3;
      --acc: #6ef3d6;
      --card: #16181c;
      --border: #24272e;
    }
    html, body { height: 100%; }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, "Noto Sans KR", Apple SD Gothic Neo, Arial, sans-serif;
      background: var(--bg);
      color: var(--fg);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }
    a { color: var(--acc); text-decoration: none; }
    a:hover { text-decoration: underline; }

    /* —— 컨테이너 —— */
    .wrap { max-width: 980px; margin: 0 auto; padding: 0 20px; }

    /* —— 헤더/내브 —— */
    header {
      position: sticky; top: 0; z-index: 20;
      backdrop-filter: blur(10px);
      background: color-mix(in oklab, var(--bg) 80%, black 20% / 40%);
      border-bottom: 1px solid var(--border);
    }
    .nav { display: flex; align-items: center; justify-content: space-between; height: 64px; }
    .logo { font-weight: 700; letter-spacing: 0.5px; }
    .menu { display: flex; gap: 18px; }
    .menu a { color: var(--muted); font-size: 14px; }
    .menu a:hover { color: var(--fg); }
    .mobile-toggle { display: none; }

    @media (max-width: 720px) {
      .menu { display: none; }
      .mobile-toggle { display: block; background: transparent; border: 1px solid var(--border); color: var(--fg); padding: 6px 10px; border-radius: 10px; }
      .mobile-open .menu { display: flex; position: absolute; top: 64px; left: 0; right: 0; background: var(--card); border-bottom: 1px solid var(--border); padding: 12px 20px; gap: 14px; }
    }

    /* —— 히어로 —— */
    .hero { padding: 72px 0 42px; text-align: center; }
    .hero h1 { font-size: clamp(32px, 6vw, 56px); margin: 0 0 8px; letter-spacing: -0.02em; }
    .hero p { margin: 0; color: var(--muted); font-size: 16px; }

    /* —— 섹션 공통 —— */
    section { padding: 40px 0; border-top: 1px solid var(--border); }
    section h2 { font-size: 22px; margin: 0 0 16px; letter-spacing: 0.4px; }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 18px; }

    /* —— About —— */
    .about { display: grid; grid-template-columns: 160px 1fr; gap: 20px; align-items: start; }
    .about img { width: 160px; height: 160px; object-fit: cover; border-radius: 14px; border: 1px solid var(--border); }
    .about p { margin: 0; color: var(--fg); }
    .about small { color: var(--muted); }
    @media (max-width: 720px) { .about { grid-template-columns: 1fr; text-align: center; } .about img { margin: 0 auto; } }

    /* —— Music —— */
    .audio-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 14px; }
    .audio { display: grid; gap: 8px; }
    .audio .title { font-size: 14px; color: var(--muted); }
    audio { width: 100%; }
    .embed { aspect-ratio: 16/9; width: 100%; border: 0; border-radius: 12px; overflow: hidden; }
    @media (max-width: 720px) { .audio-grid { grid-template-columns: 1fr; } }

    /* —— Gallery —— */
    .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
    .grid img, .grid video { width: 100%; height: 100%; object-fit: cover; border-radius: 12px; border: 1px solid var(--border); }
    @media (max-width: 720px) { .grid { grid-template-columns: repeat(2, 1fr); } }

    /* —— Works —— */
    .works { display: grid; gap: 10px; }
    .work { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 12px 14px; border: 1px solid var(--border); border-radius: 12px; background: linear-gradient(0deg, rgba(255,255,255,0.02), rgba(255,255,255,0.02)); }
    .work .meta { display: grid; }
    .work .meta b { font-size: 15px; }
    .work .meta span { color: var(--muted); font-size: 13px; }

    /* —— Contact —— */
    .contact { display: grid; gap: 6px; }

    /* —— 푸터 —— */
    footer { border-top: 1px solid var(--border); color: var(--muted); font-size: 13px; padding: 20px 0 40px; text-align: center; }
  </style>
</head>
<body>
  <header>
    <div class="wrap nav">
      <div class="logo">CHUXGSEOB</div>
      <nav class="menu" id="menu">
        <a href="#about">About</a>
        <a href="#music">Music</a>
        <a href="#gallery">Gallery</a>
        <a href="#works">Works</a>
        <a href="#contact">Contact</a>
      </nav>
      <button class="mobile-toggle" aria-label="menu" onclick="document.body.classList.toggle('mobile-open')">Menu</button>
    </div>
  </header>

  <main class="wrap">
    <!-- Hero -->
    <div class="hero">
      <h1>CHUXGSEOB</h1>
      <p>Sound & Media Artist · Audio-Visual · Experimental</p>
    </div>

    <!-- About -->
    <section id="about">
      <h2>About</h2>
      <div class="about card">
        <!-- 👉 이미지 교체: assets/profile.jpg 로 파일 업로드 -->
        <img src="assets/profile.jpg" alt="CHUXGSEOB" />
        <div>
          <p>
            대중음악과 오디오비주얼을 기반으로 활동하는 사운드·미디어 아티스트.
            전시와 공연의 경계를 넘나들며 감각적 상호작용을 탐구한다.
            Max/MSP, TouchDesigner, Ableton Live를 활용해 난해하면서도 몰입적인 사운드를 빚는다.
          </p>
          <small>Artist alias: <b>CHUXGSEOB</b> · Based in KR · Email: <a href="mailto:chuxgseob@email.com">chuxgseob@email.com</a></small>
        </div>
      </div>
    </section>

    <!-- Music -->
    <section id="music">
      <h2>Music</h2>
      <div class="card">
        <div class="audio-grid">
          <!-- 👉 mp3 파일 교체: assets/track1.mp3, assets/track2.mp3 업로드 -->
          <div class="audio">
            <div class="title">Track 01 — Untitled</div>
            <audio controls preload="metadata">
              <source src="assets/track1.mp3" type="audio/mpeg" />
              이 브라우저는 오디오를 지원하지 않습니다.
            </audio>
          </div>
          <div class="audio">
            <div class="title">Track 02 — Live Excerpt</div>
            <audio controls preload="metadata">
              <source src="assets/track2.mp3" type="audio/mpeg" />
              이 브라우저는 오디오를 지원하지 않습니다.
            </audio>
          </div>
        </div>
      </div>

      <!-- 👉 SoundCloud/YouTube 임베드 (선택) : 링크 바꾸기만 하면 됨 -->
      <div style="height: 14px"></div>
      <iframe class="embed" allow="autoplay" src="https://www.youtube.com/embed/dQw4w9WgXcQ" title="YouTube player"></iframe>
      <!-- <iframe class="embed" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/000000000&color=%23ff5500&inverse=false&auto_play=false&show_user=true"></iframe> -->
    </section>

    <!-- Gallery -->
    <section id="gallery">
      <h2>Gallery</h2>
      <div class="grid">
        <!-- 👉 이미지 교체: assets/g1.jpg ~ g6.jpg 업로드 -->
        <img src="assets/g1.jpg" alt="work 1" />
        <img src="assets/g2.jpg" alt="work 2" />
        <img src="assets/g3.jpg" alt="work 3" />
        <img src="assets/g4.jpg" alt="work 4" />
        <img src="assets/g5.jpg" alt="work 5" />
        <img src="assets/g6.jpg" alt="work 6" />
      </div>
    </section>

    <!-- Works -->
    <section id="works">
      <h2>Works</h2>
      <div class="works">
        <!-- 👉 각 항목 링크/텍스트 수정 -->
        <a class="work" href="#" target="_blank" rel="noopener">
          <div class="meta">
            <b>Media Art Performance — "Dialogue of Particles"</b>
            <span>2025 · AV Performance · DDP</span>
          </div>
          <span>→</span>
        </a>
        <a class="work" href="#" target="_blank" rel="noopener">
          <div class="meta">
            <b>Interactive Installation — "Ocean Simulation"</b>
            <span>2025 · TouchDesigner · Real-time</span>
          </div>
          <span>→</span>
        </a>
        <a class="work" href="#" target="_blank" rel="noopener">
          <div class="meta">
            <b>Experimental Sound — "Strawberry Fields Study"</b>
            <span>2024 · Sound Design · Study</span>
          </div>
          <span>→</span>
        </a>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact">
      <h2>Contact</h2>
      <div class="card contact">
        <div>📧 Email — <a href="mailto:chuxgseob@email.com">chuxgseob@email.com</a></div>
        <div>📷 Instagram — <a href="https://instagram.com/chuxgseob" target="_blank" rel="noopener">@chuxgseob</a></div>
        <div>🎵 SoundCloud — <a href="https://soundcloud.com/" target="_blank" rel="noopener">/your-soundcloud</a></div>
        <div>📄 CV — <a href="assets/CHUXGSEOB_CV.pdf" target="_blank" rel="noopener">다운로드</a></div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap">© <span id="y"></span> CHUXGSEOB — Built for GitHub Pages</div>
  </footer>

  <script>
    // 연도 자동 갱신
    document.getElementById('y').textContent = new Date().getFullYear();
  </script>
</body>
</html>
