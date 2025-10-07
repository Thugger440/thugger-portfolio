# thugger-portfolio
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Thugger Portfolio</title>
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <style>
    body { margin:0; font-family: Arial, Helvetica, sans-serif; background:#0b0b0b; color:#e6d6b8; }
    .container { max-width:900px; margin:30px auto; padding:20px; }
    header { display:flex; align-items:center; gap:20px; }
    .avatar { width:120px; height:120px; border-radius:10px; overflow:hidden; border:3px solid #b88b1a; }
    .avatar img { width:100%; height:100%; object-fit:cover; }
    h1 { margin:0; font-size:28px; color:#ffd66b; }
    p.lead { margin-top:6px; color:#ddd; }
    .cards { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:12px; margin-top:20px; }
    .card { background:#111; padding:14px; border-radius:8px; border:1px solid #222; }
    a.btn { display:inline-block; margin-top:8px; padding:8px 12px; background:#b88b1a; color:#080808; text-decoration:none; border-radius:6px; font-weight:700; }
    footer { margin-top:30px; color:#999; font-size:13px; text-align:center; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="avatar"><img src="car_scene.png" alt="Thugger"></div>
      <div>
        <h1>Adedipe Tomide <span style="font-size:14px;color:#ddd">/ Oluwathugger</span></h1>
        <p class="lead">Internet guru • Voiceover • Web developer • Creative connector</p>
        <p><a class="btn" href="#contact">Hire / Contact</a></p>
      </div>
    </header>

    <section class="cards">
      <div class="card">
        <h3>Voiceover Gigs</h3>
        <p>Professional Nigerian English & Pidgin voiceovers for ads, jingles, and TikToks.</p>
        <a class="btn" href="#voice">Demos</a>
      </div>
      <div class="card">
        <h3>Web & Brand</h3>
        <p>Fast, affordable websites, logo & social starter kits. Templates + custom work.</p>
        <a class="btn" href="#web">Packages</a>
      </div>
      <div class="card">
        <h3>Merch & Events</h3>
        <p>Streetwear drops and pop-up creative meetups — build a community.</p>
        <a class="btn" href="#merch">Shop</a>
      </div>
    </section>

    <section style="margin-top:22px;">
      <h2 style="color:#ffd66b">About</h2>
      <p style="color:#ddd">I mix street wisdom with internet strategy — voice, visuals, and web. I help creators and small brands get loud online.</p>
    </section>

    <section id="contact" style="margin-top:18px;">
      <h2 style="color:#ffd66b">Contact</h2>
      <p style="color:#ddd">Email: adedipetomide0147@outlook.com</p>
    </section>

    <footer>
      Built with AI + Thugger energy • © Thugger Mode
    </footer>
  </div>
</body>
</html>
