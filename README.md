>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Purr-fect Portfolio</title>
    <!-- Google Fonts untuk font yang soft dan clean -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@300..700&family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --bg-cream: #FFFDF9;
            --pastel-pink: #FFECEF;
            --pastel-mint: #E8F5E9;
            --soft-beige: #F5EBE6;
            --text-dark: #4A3E3D;
            --text-muted: #8A7A78;
            --accent-orange: #FFB37E;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Quicksand', sans-serif;
            color: var(--text-dark);
        }

        body {
            background-color: var(--bg-cream);
            overflow-x: hidden;
            line-height: 1.6;
            /* Kursor kustom berbentuk emoji jejak kaki kucing */
            cursor: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24'%3E%3Cpath fill='%23FFB37E' d='M12 14c-1.66 0-3 1.34-3 3s1.34 3 3 3s3-1.34 3-3s-1.34-3-3-3zm-4.5-2c-.83 0-1.5.67-1.5 1.5S6.67 15 7.5 15S9 14.33 9 13.5S8.33 12 7.5 12zm9 0c-.83 0-1.5.67-1.5 1.5s.67 1.5 1.5 1.5s1.5-.67 1.5-1.5s-.67-1.5-1.5-1.5zm-7.3-4c-.72 0-1.3.58-1.3 1.3c0 .72.58 1.3 1.3 1.3c.72 0 1.3-.58 1.3-1.3c0-.72-.58-1.3-1.3-1.3zm5.6 0c-.72 0-1.3.58-1.3 1.3c0 .72.58 1.3 1.3 1.3c.72 0 1.3-.58 1.3-1.3c0-.72-.58-1.3-1.3-1.3z'/%3E%3C/svg%3E"), auto;
        }

        h1, h2, h3 {
            font-family: 'Fredoka', sans-serif;
            font-weight: 600;
        }

        header {
            max-width: 1000px;
            margin: 0 auto;
            padding: 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            color: var(--accent-orange);
            text-decoration: none;
        }

        nav a {
            text-decoration: none;
            margin-left: 1.5rem;
            font-weight: 600;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent-orange);
        }

        /* Hero Section */
        .hero {
            max-width: 800px;
            margin: 4rem auto;
            padding: 2rem;
            text-align: center;
            background: var(--pastel-pink);
            border-radius: 30px;
            position: relative;
            box-shadow: 0 8px 24px rgba(224, 182, 189, 0.2);
        }

        .cat-note {
            background: white;
            padding: 0.5rem 1rem;
            border-radius: 20px;
            font-size: 0.85rem;
            display: inline-block;
            margin-bottom: 1rem;
            border: 1px dashed var(--accent-orange);
        }

        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-muted);
        }

        /* Container Utama */
        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 2rem;
        }

        section {
            margin-bottom: 5rem;
        }

        section h2 {
            font-size: 2rem;
            margin-bottom: 2rem;
            text-align: center;
            position: relative;
        }

        /* My Litter Box (Portfolio) */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .card {
            background: white;
            border-radius: 20px;
            padding: 1.5rem;
            box-shadow: 0 4px 12px rgba(0,0,0,0.03);
            border: 2px solid var(--soft-beige);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 24px rgba(0,0,0,0.06);
            border-color: var(--pastel-pink);
        }

        .card h3 {
            margin-bottom: 0.5rem;
        }

        .card p {
            font-size: 0.95rem;
            color: var(--text-muted);
            margin-bottom: 1rem;
        }

        .card a {
            text-decoration: none;
            font-weight: 700;
            font-size: 0.9rem;
            color: var(--accent-orange);
        }

        /* Cat-titude Skills */
        .skills-container {
            max-width: 600px;
            margin: 0 auto;
        }

        .skill-row {
            margin-bottom: 1.5rem;
        }

        .skill-info {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        /* Bar progress bentuk ekor/tulang ikan mini (representasi visual cerdas) */
        .skill-bar-bg {
            background: var(--soft-beige);
            height: 14px;
            border-radius: 7px;
            overflow: hidden;
            position: relative;
        }

        .skill-bar-fill {
            background: linear-gradient(90deg, var(--pastel-pink), var(--accent-orange));
            height: 100%;
            border-radius: 7px;
            width: 0;
            transition: width 1s ease-in-out;
        }

        /* Purr-modoro Widget */
        .purrmodoro {
            background: var(--pastel-mint);
            border-radius: 30px;
            padding: 2rem;
            text-align: center;
            max-width: 400px;
            margin: 0 auto;
            box-shadow: 0 6px 18px rgba(0,0,0,0.02);
        }

        .timer-display {
            font-family: 'Fredoka', sans-serif;
            font-size: 3.5rem;
            margin: 1rem 0;
            color: var(--text-dark);
        }

        .timer-btn {
            background: white;
            border: none;
            padding: 0.6rem 1.5rem;
            font-weight: 700;
            border-radius: 15px;
            margin: 0 0.5rem;
            box-shadow: 0 3px 6px rgba(0,0,0,0.05);
            transition: all 0.2s;
        }

        .timer-btn:hover {
            background: var(--accent-orange);
            color: white;
            transform: scale(1.05);
        }

        /* Kucing Tidur Animasi di Pojok Layar */
        .sleeping-cat {
            position: fixed;
            bottom: 10px;
            right: 10px;
            font-size: 2.5rem;
            animation: breathe 3s ease-in-out infinite;
            z-index: 100;
            pointer-events: none;
        }

        @keyframes breathe {
            0%, 100% { transform: scale(1) translateY(0); opacity: 0.8; }
            50% { transform: scale(1.05) translateY(-3px); opacity: 1; }
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 3rem;
            font-size: 0.9rem;
            color: var(--text-muted);
            border-top: 1px solid var(--soft-beige);
        }

        /* Responsif Ponsel Pintar */
        @media (max-width: 600px) {
            header { flex-direction: column; gap: 1rem; }
            nav a { margin: 0 0.7rem; }
            .hero h1 { font-size: 1.8rem; }
        }
    </style>
</head>
<body>

    <header>
        <a href="#" class="logo">🐾 MeowFolio</a>
        <nav>
            <a href="#projects">Litter Box</a>
            <a href="#skills">Cat-titude</a>
            <a href="#purrmodoro">Purr-modoro</a>
        </nav>
    </header>

    <div class="container">
        
        <!-- Hero Section -->
        <section class="hero">
            <div class="cat-note">🐈 Cat Assistant Note: "Babon peliharaan saya sedang luang, silakan disewa."</div>
            <h1>Halo! Saya [Nama Anda]</h1>
            <p>Seorang **[Profesi Anda, misal: Web Developer]** yang dikendalikan penuh oleh seekor kucing oren berbobot 6kg. Saya mengubah kafein dan camilan kucing menjadi baris kode yang estetik.</p>
        </section>

        <!-- Portfolio Section -->
        <section id="projects">
            <h2>My Litter Box 📦</h2>
            <div class="grid">
                <div class="card">
                    <h3>Proyek Hebat Satu</h3>
                    <p>Membangun sistem pelacakan jatah makan kucing berbasis AI. Berhasil mengurangi risiko dicakar di pagi hari hingga 80%.</p>
                    <a href="#" target="_blank">Intip Proyek →</a>
                </div>
                <div class="card">
                    <h3>Aplikasi Kucing Pintar</h3>
                    <p>Sebuah aplikasi e-commerce khusus untuk perdagangan bebas tanaman *catnip* organik bersertifikasi internasional.</p>
                    <a href="#" target="_blank">Intip Proyek →</a>
                </div>
                <div class="card">
                    <h3>Redesain Antarmuka</h3>
                    <p>Mengubah UI/UX dashboard korporat yang kaku menjadi selembut bulu kucing Persia setelah mandi salon.</p>
                    <a href="#" target="_blank">Intip Proyek →</a>
                </div>
            </div>
        </section>

        <!-- Skills Section -->
        <section id="skills">
            <h2>Cat-titude Skills 💪</h2>
            <div class="skills-container">
                <div class="skill-row">
                    <div class="skill-info"><span>HTML & CSS (Struktur Kasur Empuk)</span><span>90%</span></div>
                    <div class="skill-bar-bg"><div class="skill-bar-fill" style="width: 90%;"></div></div>
                </div>
                <div class="skill-row">
                    <div class="skill-info"><span>JavaScript (Kelincahan Mengejar Laser)</span><span>80%</span></div>
                    <div class="skill-bar-bg"><div class="skill-bar-fill" style="width: 80%;"></div></div>
                </div>
                <div class="skill-row">
                    <div class="skill-info"><span>UI/UX Design (Kepekaan Estetika Wadah Pasir)</span><span>85%</span></div>
                    <div class="skill-bar-bg"><div class="skill-bar-fill" style="width: 85%;"></div></div>
                </div>
            </div>
        </section>

        <!-- Interactive Widget -->
        <section id="purrmodoro">
            <h2>Purr-modoro Timer ⏱️</h2>
            <div class="purrmodoro">
                <p>Tetap fokus kerja bareng pengawasan saya. Jangan malas-malasan!</p>
                <div class="timer-display" id="timer">25:00</div>
                <button class="timer-btn" id="startBtn">Mulai</button>
                <button class="timer-btn" id="resetBtn">Reset</button>
                <p id="timerMessage" style="margin-top: 1rem; font-size: 0.9rem; font-weight: bold; color: var(--accent-orange);"></p>
            </div>
        </section>

    </div>

    <!-- Kucing Tidur Estetik -->
    <div class="sleeping-cat" title="Majikan sedang tidur, jangan berisik!">💤🐈</div>

    <footer>
        <p>© Copy-cat [Tahun]. Dibangun dengan penuh kasih sayang, elusan dagu, dan ancaman cakar maut.</p>
        <p style="font-size: 0.8rem; margin-top: 0.5rem;">Meow at me: <a href="mailto:emailmu@domain.com" style="color: var(--accent-orange);">emailmu@domain.com</a></p>
    </footer>

    <script>
        // Logika Purr-modoro Sederhana
        let timeLeft = 25 * 60;
        let timerId = null;

        const timerDisplay = document.getElementById('timer');
        const startBtn = document.getElementById('startBtn');
        const resetBtn = document.getElementById('resetBtn');
        const timerMessage = document.getElementById('timerMessage');

        function updateDisplay() {
            let minutes = Math.floor(timeLeft / 60);
            let seconds = timeLeft % 60;
            timerDisplay.textContent = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
        }

        startBtn.addEventListener('click', () => {
            if (timerId === null) {
                timerMessage.textContent = "🐾 Bagus, manusia! Fokus bekerja, saya awasi!";
                startBtn.textContent = "Pause";
                timerId = setInterval(() => {
                    timeLeft--;
                    updateDisplay();
                    if (timeLeft === 0) {
                        clearInterval(timerId);
                        timerId = null;
                        timeLeft = 25 * 60;
                        updateDisplay();
                        startBtn.textContent = "Mulai";
                        timerMessage.textContent = "🐱 MEOW! Waktu habis! Sana tumpahkan makanan basah ke mangkokku sekarang!";
                        alert("MEOW! Waktunya istirahat dan beri makan majikan!");
                    }
                }, 1000);
            } else {
                clearInterval(timerId);
                timerId = null;
                startBtn.textContent = "Mulai";
                timerMessage.textContent = "💤 Malas ya? Saya tidur lagi kalau kamu lengah.";
            }
        });

        resetBtn.addEventListener('click', () => {
            clearInterval(timerId);
            timerId = null;
            timeLeft = 25 * 60;
            updateDisplay();
            startBtn.textContent = "Mulai";
            timerMessage.textContent = "🔄 Diulang dari awal? Kucing pun tahu kamu tadi melamun.";
        });
    </script>
</body>
</html>
