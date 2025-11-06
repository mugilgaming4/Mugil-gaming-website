<!doctype html>

<html lang="ta">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Mugil Gaming — Official</title>
  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --neon-blue: #00bfff;
      --neon-red: #ff3860;
      --bg-dark: #05060a;
      --card: #0b1116;
    }
    body{font-family: 'Poppins', sans-serif; background: linear-gradient(180deg,#03040a 0%, #071025 100%); color: #e6eef8}
    .neon-title{font-family:'Orbitron',sans-serif; text-shadow: 0 0 8px rgba(0,191,255,.12), 0 0 16px rgba(0,191,255,.06);}
    .glow-blue{box-shadow: 0 6px 20px rgba(0,191,255,.08)}
    .btn-neon{background: linear-gradient(90deg,var(--neon-blue), var(--neon-red)); color:#041025}
    .card{background: linear-gradient(180deg, rgba(255,255,255, .02), rgba(255,255,255, .01)); border:1px solid rgba(255,255,255,.04)}
    .accent{color:var(--neon-blue)}
    /* simple responsive video container */
    .video-container{position:relative;padding-bottom:56.25%;height:0;overflow:hidden}
    .video-container iframe{position:absolute;top:0;left:0;width:100%;height:100%}
  </style>
</head>
<body class="min-h-screen">
  <!-- NAV -->
  <header class="w-full sticky top-0 backdrop-blur-md bg-black/40 z-50">
    <div class="max-w-6xl mx-auto flex items-center justify-between py-4 px-6">
      <a href="#home" class="flex items-center gap-3">
        <div class="w-12 h-12 rounded-full flex items-center justify-center bg-gradient-to-tr from-blue-500 to-red-500 text-black font-bold neon-title">MG</div>
        <div>
          <div class="neon-title text-xl">MUGIL GAMING</div>
          <div class="text-sm text-gray-300">Tamil Gaming • Gameplay • Moments</div>
        </div>
      </a>
      <nav class="hidden md:flex gap-6 items-center text-sm">
        <a href="#home" class="hover:underline">Home</a>
        <a href="#about" class="hover:underline">About</a>
        <a href="#games" class="hover:underline">Games</a>
        <a href="#gallery" class="hover:underline">Gallery</a>
        <a href="#moments" class="hover:underline">Moments</a>
        <a href="#contact" class="hover:underline">Contact</a>
        <a href="https://youtube.com/@MugilGaming" target="_blank" class="px-4 py-2 rounded-full btn-neon text-xs font-semibold">YouTube</a>
      </nav>
      <div class="md:hidden"> <!-- mobile menu button (non-functional) -->
        <button aria-label="menu" class="p-2 border rounded border-white/5">☰</button>
      </div>
    </div>
  </header>  <main class="max-w-6xl mx-auto px-6 py-8">
    <!-- HERO -->
    <section id="home" class="grid md:grid-cols-2 gap-8 items-center py-8">
      <div>
        <h1 class="text-4xl md:text-5xl font-bold neon-title">MUGIL GAMING <span class="text-sm ml-2">🎮</span></h1>
        <p class="mt-4 text-gray-300 leading-relaxed">Where Tamil gaming meets passion and epic moments. நான் முகில் — gameplay, reviews, & best reactions-ஐ உங்களுடன் பகிர்கிறேன்.</p>
        <div class="mt-6 flex gap-3">
          <a href="#moments" class="px-5 py-3 rounded-lg btn-neon shadow-md">Watch Moments</a>
          <a href="#gallery" class="px-5 py-3 rounded-lg border border-white/10">View Gallery</a>
        </div><div class="mt-8 card p-4 rounded-lg glow-blue">
      <div class="text-xs text-gray-300">Latest Upload</div>
      <div class="mt-3 video-container">
        <!-- Replace the src with your YouTube embed link -->
        <iframe src="https://www.youtube.com/embed/VIDEO_ID" title="Mugil Latest" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
      </div>
    </div>
  </div>

  <div class="flex flex-col gap-4">
    <div class="card p-4 rounded-lg">
      <h3 class="font-semibold">About Mugil</h3>
      <p class="mt-2 text-sm text-gray-300">Gaming is not just a hobby — it's a passion. Tamil gamer-ஐ உலகிற்கு represent பண்ண இதுதான் என் பயணம்.</p>
      <ul class="mt-3 text-sm text-gray-300 space-y-1">
        <li>🎯 Goal: Build a Tamil gaming identity</li>
        <li>📍 Based in: Tamil Nadu</li>
        <li>📅 Started: 2023</li>
      </ul>
    </div>

    <div class="card p-4 rounded-lg">
      <h3 class="font-semibold">Quick Links</h3>
      <div class="mt-3 flex flex-wrap gap-2">
        <a class="px-3 py-1 rounded-full bg-white/5 text-xs">Call of Duty Mobile</a>
        <a class="px-3 py-1 rounded-full bg-white/5 text-xs">BGMI</a>
        <a class="px-3 py-1 rounded-full bg-white/5 text-xs">Free Fire</a>
        <a class="px-3 py-1 rounded-full bg-white/5 text-xs">Asphalt 9</a>
      </div>
    </div>
  </div>
</section>

<!-- GAMES -->
<section id="games" class="py-8">
  <h2 class="text-2xl font-bold neon-title">Games I Play</h2>
  <p class="text-gray-300 mt-2">Tips, short reviews, and gameplay guides for these favorites.</p>

  <div class="mt-6 grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
    <!-- Game card -->
    <article class="card p-4 rounded-lg">
      <h3 class="font-semibold">Call of Duty Mobile</h3>
      <p class="text-sm text-gray-300 mt-1">Fast-paced shooter — strategy, teamwork, and clutch plays.</p>
    </article>

    <article class="card p-4 rounded-lg">
      <h3 class="font-semibold">BGMI</h3>
      <p class="text-sm text-gray-300 mt-1">Battle royale tactics, drop spots, and loadout guides.</p>
    </article>

    <article class="card p-4 rounded-lg">
      <h3 class="font-semibold">Free Fire</h3>
      <p class="text-sm text-gray-300 mt-1">Quick matches, creative plays, and entertaining moments.</p>
    </article>

    <article class="card p-4 rounded-lg">
      <h3 class="font-semibold">Asphalt 9</h3>
      <p class="text-sm text-gray-300 mt-1">High-speed racing and nitro boosts.</p>
    </article>

    <article class="card p-4 rounded-lg">
      <h3 class="font-semibold">GTA V</h3>
      <p class="text-sm text-gray-300 mt-1">Open world play — coming soon to Mugil Gaming!</p>
    </article>
  </div>
</section>

<!-- GALLERY -->
<section id="gallery" class="py-8">
  <h2 class="text-2xl font-bold neon-title">Gallery</h2>
  <p class="text-gray-300 mt-2">Screenshots, victory photos, and highlight stills.</p>

  <div class="mt-6 grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4">
    <!-- Replace with real images -->
    <img src="https://via.placeholder.com/400x250?text=Shot+1" alt="shot1" class="rounded-lg object-cover w-full h-40">
    <img src="https://via.placeholder.com/400x250?text=Shot+2" alt="shot2" class="rounded-lg object-cover w-full h-40">
    <img src="https://via.placeholder.com/400x250?text=Shot+3" alt="shot3" class="rounded-lg object-cover w-full h-40">
    <img src="https://via.placeholder.com/400x250?text=Shot+4" alt="shot4" class="rounded-lg object-cover w-full h-40">
    <img src="https://via.placeholder.com/400x250?text=Shot+5" alt="shot5" class="rounded-lg object-cover w-full h-40">
    <img src="https://via.placeholder.com/400x250?text=Shot+6" alt="shot6" class="rounded-lg object-cover w-full h-40">
  </div>

</section>

<!-- MOMENTS -->
<section id="moments" class="py-8">
  <h2 class="text-2xl font-bold neon-title">Moments</h2>
  <p class="text-gray-300 mt-2">Epic wins, funny fails, and best reactions — curated playlists below.</p>

  <div class="mt-6 grid md:grid-cols-2 gap-6">
    <div class="card p-4 rounded-lg">
      <h3 class="font-semibold">Epic Wins Playlist</h3>
      <div class="mt-3 video-container">
        <iframe src="https://www.youtube.com/embed/PLAYLIST_VIDEO_ID" title="Epic Wins" frameborder="0" allowfullscreen></iframe>
      </div>
    </div>

    <div class="card p-4 rounded-lg">
      <h3 class="font-semibold">Funny Fails & Reactions</h3>
      <div class="mt-3 video-container">
        <iframe src="https://www.youtube.com/embed/PLAYLIST_VIDEO_ID_2" title="Funny Fails" frameborder="0" allowfullscreen></iframe>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="py-8">
  <h2 class="text-2xl font-bold neon-title">Contact</h2>
  <p class="text-gray-300 mt-2">Collaborations, sponsorships, or say hi — send a message.</p>

  <div class="mt-6 grid md:grid-cols-2 gap-6">
    <div class="card p-4 rounded-lg">
      <h3 class="font-semibold">Get in touch</h3>
      <p class="text-sm text-gray-300 mt-2">Email: <span class="accent">mugilgamingyt@gmail.com</span></p>
      <p class="text-sm text-gray-300">YouTube: <a href="https://youtube.com/@MugilGaming" target="_blank" class="underline">@MugilGaming</a></p>
      <p class="text-sm text-gray-300">Instagram: <a href="#" class="underline">@MugilGaming</a></p>
      <p class="text-sm text-gray-300 mt-3">Discord: <span class="text-gray-200">Invite link here</span></p>
    </div>

    <form class="card p-4 rounded-lg" onsubmit="event.preventDefault(); alert('Message sent (placeholder)');">
      <label class="text-xs text-gray-300">Name</label>
      <input required class="w-full mt-2 p-2 rounded bg-transparent border border-white/10 text-white text-sm" placeholder="Your name">

      <label class="text-xs text-gray-300 mt-3 block">Email</label>
      <input required type="email" class="w-full mt-2 p-2 rounded bg-transparent border border-white/10 text-white text-sm" placeholder="you@example.com">

      <label class="text-xs text-gray-300 mt-3 block">Message</label>
      <textarea required class="w-full mt-2 p-2 rounded bg-transparent border border-white/10 text-white text-sm" rows="4" placeholder="Write your message..."></textarea>

      <button type="submit" class="mt-4 px-4 py-2 rounded btn-neon font-semibold">Send Message</button>
    </form>
  </div>
</section>

<!-- FOOTER -->
<footer class="mt-12 py-6 text-center text-gray-400">
  <div>© <span id="year">2025</span> Mugil Gaming — Designed with ❤️</div>
  <div class="mt-2 text-xs">Follow: <a href="#" class="underline">YouTube</a> • <a href="#" class="underline">Instagram</a> • <a href="#" class="underline">Discord</a></div>
</footer>

  </main>  <script>
    // Simple script to update year
    document.getElementById('year').textContent = new Date().getFullYear();
  </script></body>
</html>
