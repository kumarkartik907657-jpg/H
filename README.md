# H
AI se YouTube video banane ka project (script + prompt + ideas)
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>AI Video Project</title>

  <style>
    body {
      font-family: Arial;
      background: #0f172a;
      color: white;
      text-align: center;
      margin: 0;
    }
    header {
      background: #1e293b;
      padding: 20px;
    }
    h1 {
      color: #38bdf8;
    }
    section {
      padding: 20px;
    }
    .card {
      background: #1e293b;
      margin: 20px;
      padding: 20px;
      border-radius: 12px;
    }
    img {
      width: 80%;
      border-radius: 10px;
    }
    video {
      width: 80%;
      border-radius: 10px;
    }
    iframe {
      width: 80%;
      height: 300px;
      border-radius: 10px;
    }
    button {
      background: #38bdf8;
      border: none;
      padding: 10px 20px;
      border-radius: 5px;
      cursor: pointer;
    }
  </style>
</head>

<body>

<header>
  <h1>🎬 My AI Video Project</h1>
  <p>AI से वीडियो बनाने की वेबसाइट 🚀</p>
</header>

<section>

  <!-- IMAGE -->
  <div class="card">
    <h2>🖼️ Project Image</h2>
    <img src="https://via.placeholder.com/600x300.png?text=AI+Video+Project" alt="Project Image">
  </div>

  <!-- VIDEO FILE -->
  <div class="card">
    <h2>🎥 Sample Video</h2>
    <video controls>
      <source src="sample.mp4" type="video/mp4">
      Your browser does not support video.
    </video>
    <p>👉 (अपनी video upload करके नाम same रखना: sample.mp4)</p>
  </div>

  <!-- YOUTUBE EMBED -->
  <div class="card">
    <h2>📺 YouTube Video</h2>
    <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ"
      allowfullscreen>
    </iframe>
  </div>

  <div class="card">
    <h2>🚀 About</h2>
    <p>मैं AI tools की मदद से YouTube वीडियो बनाता हूँ</p>
  </div>

  <button onclick="alert('Thanks for visiting 😊')">
    Click Me
  </button>

</section>

</body>
</html>
