https://github.com/Rauschbringer/Rauschbringer-cloud.git# <!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>rauschbringer.cloud | Techno Community</title>
    <meta name="description" content="Die offizielle Techno Community App von Rauschbringer - Bilder, Events, Musik und mehr">
    <style>
        :root {
            --primary-bg: #000000;
            --secondary-bg: #111111;
            --accent-color: #FFD700;
            --text-color: #FFFFFF;
            --border-color: #333333;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--primary-bg);
            color: var(--text-color);
            overflow-x: hidden;
            min-height: 100vh;
        }
        
        .app-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            padding-bottom: 100px; /* Platz für Music Player */
        }
        
        /* Header Styles */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
            border-bottom: 2px solid var(--accent-color);
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        
        .logo {
            font-family: 'Arial Black', sans-serif;
            font-size: 2.5rem;
            color: var(--accent-color);
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 10px;
        }
        
        .graffiti {
            font-family: 'Impact', sans-serif;
            position: relative;
            display: inline-block;
        }
        
        .graffiti::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--accent-color);
            box-shadow: 0 0 10px var(--accent-color);
        }
        
        nav ul {
            display: flex;
            list-style: none;
            flex-wrap: wrap;
        }
        
        nav li {
            margin-left: 15px;
            margin-bottom: 10px;
        }
        
        nav a {
            color: var(--text-color);
            text-decoration: none;
            font-weight: bold;
            padding: 10px 15px;
            border-radius: 5px;
            transition: all 0.3s ease;
            display: block;
        }
        
        nav a:hover, nav a.active {
            background-color: var(--accent-color);
            color: var(--primary-bg);
        }
        
        /* Main Content Styles */
        .main-content {
            display: none;
            min-height: 500px;
        }
        
        .main-content.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        h1, h2, h3 {
            color: var(--accent-color);
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        h1 {
            font-size: 2.2rem;
            border-bottom: 1px solid var(--accent-color);
            padding-bottom: 10px;
        }
        
        h2 {
            font-size: 1.8rem;
        }
        
        /* Gallery Styles */
        .gallery-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 5px;
            height: 200px;
            cursor: pointer;
            transition: transform 0.3s ease;
            background: var(--secondary-bg);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .gallery-item:hover {
            transform: scale(1.05);
        }
        
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .upload-btn {
            background-color: var(--accent-color);
            color: var(--primary-bg);
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            margin-bottom: 20px;
            transition: all 0.3s ease;
        }
        
        .upload-btn:hover {
            background-color: #ffed4a;
            box-shadow: 0 0 15px var(--accent-color);
        }
        
        /* Music Player Styles */
        .music-player {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: var(--secondary-bg);
            padding: 15px;
            border-top: 2px solid var(--accent-color);
            display: flex;
            align-items: center;
            z-index: 1000;
        }
        
        .player-controls {
            display: flex;
            align-items: center;
            margin-right: 20px;
        }
        
        .player-btn {
            background: none;
            border: none;
            color: var(--accent-color);
            font-size: 1.5rem;
            cursor: pointer;
            margin: 0 10px;
            padding: 5px;
        }
        
        .player-info {
            flex-grow: 1;
        }
        
        .player-title {
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .progress-bar {
            width: 100%;
            height: 5px;
            background-color: var(--border-color);
            border-radius: 5px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background-color: var(--accent-color);
            width: 30%;
        }
        
        /* Bulletin Board Styles */
        .post-form {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        
        .form-control {
            width: 100%;
            padding: 10px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            color: var(--text-color);
        }
        
        textarea.form-control {
            min-height: 100px;
            resize: vertical;
        }
        
        .posts-container {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .post {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            border-left: 3px solid var(--accent-color);
        }
        
        .post-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            flex-wrap: wrap;
        }
        
        .post-author {
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .post-date {
            color: #999;
            font-size: 0.9rem;
        }
        
        .post-content {
            margin-bottom: 15px;
        }
        
        .post-media {
            margin-bottom: 15px;
        }
        
        .post-media img, .post-media video, .post-media audio {
            max-width: 100%;
            border-radius: 5px;
        }
        
        /* Calendar Styles */
        .calendar-container {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 10px;
        }
        
        .calendar-day {
            background-color: var(--primary-bg);
            padding: 10px;
            border-radius: 5px;
            text-align: center;
            min-height: 80px;
        }
        
        .calendar-day.header {
            background-color: transparent;
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .event {
            background-color: var(--accent-color);
            color: var(--primary-bg);
            padding: 5px;
            border-radius: 3px;
            margin-top: 5px;
            font-size: 0.8rem;
            cursor: pointer;
        }
        
        /* Video Player Styles */
        .video-container {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .video-player {
            width: 100%;
            height: 400px;
            background-color: var(--primary-bg);
            border-radius: 5px;
            margin-bottom: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--accent-color);
            font-size: 1.2rem;
        }
        
        .video-input {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .video-input input {
            flex-grow: 1;
            padding: 10px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            color: var(--text-color);
            min-width: 200px;
        }
        
        /* Footer Styles */
        footer {
            text-align: center;
            padding: 20px 0;
            margin-top: 50px;
            border-top: 1px solid var(--border-color);
            color: #999;
        }
        
        /* Loading Spinner */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,215,0,.3);
            border-radius: 50%;
            border-top-color: var(--accent-color);
            animation: spin 1s ease-in-out infinite;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        /* Mobile Optimization */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 20px;
                justify-content: center;
            }
            
            nav li {
                margin: 5px;
            }
            
            .logo {
                font-size: 2rem;
            }
            
            .music-player {
                flex-direction: column;
                align-items: flex-start;
                padding: 10px;
            }
            
            .player-controls {
                margin-bottom: 10px;
                width: 100%;
                justify-content: center;
            }
            
            .player-info {
                width: 100%;
            }
            
            .gallery-container {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
            
            .video-player {
                height: 250px;
            }
            
            .calendar-grid {
                grid-template-columns: repeat(7, 1fr);
                gap: 5px;
                font-size: 0.8rem;
            }
            
            .calendar-day {
                padding: 5px;
                min-height: 60px;
            }
            
            h1 {
                font-size: 1.8rem;
            }
            
            h2 {
                font-size: 1.5rem;
            }
        }
        
        @media (max-width: 480px) {
            .app-container {
                padding: 10px;
                padding-bottom: 120px;
            }
            
            .gallery-container {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .calendar-grid {
                grid-template-columns: repeat(7, 1fr);
                font-size: 0.7rem;
            }
            
            .calendar-day {
                min-height: 50px;
                padding: 3px;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <header>
            <div class="logo">
                <span class="graffiti">rauschbringer.cloud</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#" class="nav-link active" data-target="gallery">Bildergalerie</a></li>
                    <li><a href="#" class="nav-link" data-target="bulletin">Schwarzes Brett</a></li>
                    <li><a href="#" class="nav-link" data-target="calendar">Terminkalender</a></li>
                    <li><a href="#" class="nav-link" data-target="video">Video-Player</a></li>
                </ul>
            </nav>
        </header>
        
        <main>
            <!-- Bildergalerie Section -->
            <section id="gallery" class="main-content active">
                <h1>Bildergalerie</h1>
                <p>Teile deine besten Techno-Momente mit der Community!</p>
                
                <button class="upload-btn" id="upload-image">Bild hochladen</button>
                
                <div class="gallery-container" id="image-gallery">
                    <!-- Gallery items will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Schwarzes Brett Section -->
            <section id="bulletin" class="main-content">
                <h1>Schwarzes Brett</h1>
                <p>Tausche dich mit der Community aus!</p>
                
                <div class="post-form">
                    <h3>Neuen Beitrag erstellen</h3>
                    <div class="form-group">
                        <label for="post-title">Titel</label>
                        <input type="text" id="post-title" class="form-control" placeholder="Titel deines Beitrags">
                    </div>
                    <div class="form-group">
                        <label for="post-content">Inhalt</label>
                        <textarea id="post-content" class="form-control" placeholder="Was möchtest du teilen?"></textarea>
                    </div>
                    <div class="form-group">
                        <label for="post-media">Medien-URL (Bild, Video oder Audio)</label>
                        <input type="text" id="post-media" class="form-control" placeholder="https://...">
                    </div>
                    <button class="upload-btn" id="create-post">Beitrag posten</button>
                </div>
                
                <div class="posts-container" id="bulletin-posts">
                    <!-- Posts will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Terminkalender Section -->
            <section id="calendar" class="main-content">
                <h1>Terminkalender</h1>
                <p>Verpasse keine Party! Hier findest du alle kommenden Events.</p>
                
                <div class="calendar-container">
                    <div class="calendar-header">
                        <h2 id="current-month">November 2023</h2>
                        <div>
                            <button class="player-btn" id="prev-month">‹</button>
                            <button class="player-btn" id="next-month">›</button>
                        </div>
                    </div>
                    
                    <div class="calendar-grid" id="calendar-days">
                        <!-- Calendar will be populated by JavaScript -->
                    </div>
                </div>
                
                <h2>Kommende Events</h2>
                <div class="posts-container" id="events-list">
                    <!-- Events will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Video-Player Section -->
            <section id="video" class="main-content">
                <h1>Video-Player</h1>
                <p>Teile und schaue Live-Streams und Videos mit der Community!</p>
                
                <div class="video-container">
                    <div class="video-player" id="main-video-player">
                        Video-Player - Füge einen Link hinzu, um zu starten
                    </div>
                    
                    <div class="video-input">
                        <input type="text" id="video-url" class="form-control" placeholder="YouTube, Twitch oder andere Video-URL">
                        <button class="upload-btn" id="load-video">Video laden</button>
                    </div>
                </div>
                
                <h2>Empfohlene Streams</h2>
                <div class="posts-container" id="stream-list">
                    <!-- Recommended streams will be populated by JavaScript -->
                </div>
            </section>
        </main>
        
        <footer>
            <p>rauschbringer.cloud - Die Techno Community App | Admin: Rauschbringer</p>
            <p>© 2023 Alle Rechte vorbehalten</p>
        </footer>
    </div>
    
    <!-- Music Player -->
    <div class="music-player" id="music-player" style="display: none;">
        <div class="player-controls">
            <button class="player-btn" id="prev-btn">⏮</button>
            <button class="player-btn" id="play-btn">▶</button>
            <button class="player-btn" id="next-btn">⏭</button>
        </div>
        <div class="player-info">
            <div class="player-title">Rauschbringer - Techno Beats</div>
            <div class="progress-bar">
                <div class="progress" id="music-progress"></div>
            </div>
        </div>
        <div class="player-volume">
            <button class="player-btn" id="volume-btn">🔊</button>
        </div>
    </div>

    <script>
        // Navigation between sections
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                
                // Remove active class from all links and sections
                document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
                document.querySelectorAll('.main-content').forEach(s => s.classList.remove('active'));
                
                // Add active class to clicked link and corresponding section
                this.classList.add('active');
                const targetId = this.getAttribute('data-target');
                document.getElementById(targetId).classList.add('active');
                
                // Start music player when gallery <!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>rauschbringer.cloud | Techno Community</title>
    <meta name="description" content="Die offizielle Techno Community App von Rauschbringer - Bilder, Events, Musik und mehr">
    <style>
        :root {
            --primary-bg: #000000;
            --secondary-bg: #111111;
            --accent-color: #FFD700;
            --text-color: #FFFFFF;
            --border-color: #333333;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--primary-bg);
            color: var(--text-color);
            overflow-x: hidden;
            min-height: 100vh;
        }
        
        .app-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            padding-bottom: 100px; /* Platz für Music Player */
        }
        
        /* Header Styles */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
            border-bottom: 2px solid var(--accent-color);
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        
        .logo {
            font-family: 'Arial Black', sans-serif;
            font-size: 2.5rem;
            color: var(--accent-color);
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 10px;
        }
        
        .graffiti {
            font-family: 'Impact', sans-serif;
            position: relative;
            display: inline-block;
        }
        
        .graffiti::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--accent-color);
            box-shadow: 0 0 10px var(--accent-color);
        }
        
        nav ul {
            display: flex;
            list-style: none;
            flex-wrap: wrap;
        }
        
        nav li {
            margin-left: 15px;
            margin-bottom: 10px;
        }
        
        nav a {
            color: var(--text-color);
            text-decoration: none;
            font-weight: bold;
            padding: 10px 15px;
            border-radius: 5px;
            transition: all 0.3s ease;
            display: block;
        }
        
        nav a:hover, nav a.active {
            background-color: var(--accent-color);
            color: var(--primary-bg);
        }
        
        /* Main Content Styles */
        .main-content {
            display: none;
            min-height: 500px;
        }
        
        .main-content.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        h1, h2, h3 {
            color: var(--accent-color);
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        h1 {
            font-size: 2.2rem;
            border-bottom: 1px solid var(--accent-color);
            padding-bottom: 10px;
        }
        
        h2 {
            font-size: 1.8rem;
        }
        
        /* Gallery Styles */
        .gallery-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 5px;
            height: 200px;
            cursor: pointer;
            transition: transform 0.3s ease;
            background: var(--secondary-bg);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .gallery-item:hover {
            transform: scale(1.05);
        }
        
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .upload-btn {
            background-color: var(--accent-color);
            color: var(--primary-bg);
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            margin-bottom: 20px;
            transition: all 0.3s ease;
        }
        
        .upload-btn:hover {
            background-color: #ffed4a;
            box-shadow: 0 0 15px var(--accent-color);
        }
        
        /* Music Player Styles */
        .music-player {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: var(--secondary-bg);
            padding: 15px;
            border-top: 2px solid var(--accent-color);
            display: flex;
            align-items: center;
            z-index: 1000;
        }
        
        .player-controls {
            display: flex;
            align-items: center;
            margin-right: 20px;
        }
        
        .player-btn {
            background: none;
            border: none;
            color: var(--accent-color);
            font-size: 1.5rem;
            cursor: pointer;
            margin: 0 10px;
            padding: 5px;
        }
        
        .player-info {
            flex-grow: 1;
        }
        
        .player-title {
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .progress-bar {
            width: 100%;
            height: 5px;
            background-color: var(--border-color);
            border-radius: 5px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background-color: var(--accent-color);
            width: 30%;
        }
        
        /* Bulletin Board Styles */
        .post-form {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        
        .form-control {
            width: 100%;
            padding: 10px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            color: var(--text-color);
        }
        
        textarea.form-control {
            min-height: 100px;
            resize: vertical;
        }
        
        .posts-container {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .post {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            border-left: 3px solid var(--accent-color);
        }
        
        .post-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            flex-wrap: wrap;
        }
        
        .post-author {
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .post-date {
            color: #999;
            font-size: 0.9rem;
        }
        
        .post-content {
            margin-bottom: 15px;
        }
        
        .post-media {
            margin-bottom: 15px;
        }
        
        .post-media img, .post-media video, .post-media audio {
            max-width: 100%;
            border-radius: 5px;
        }
        
        /* Calendar Styles */
        .calendar-container {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 10px;
        }
        
        .calendar-day {
            background-color: var(--primary-bg);
            padding: 10px;
            border-radius: 5px;
            text-align: center;
            min-height: 80px;
        }
        
        .calendar-day.header {
            background-color: transparent;
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .event {
            background-color: var(--accent-color);
            color: var(--primary-bg);
            padding: 5px;
            border-radius: 3px;
            margin-top: 5px;
            font-size: 0.8rem;
            cursor: pointer;
        }
        
        /* Video Player Styles */
        .video-container {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .video-player {
            width: 100%;
            height: 400px;
            background-color: var(--primary-bg);
            border-radius: 5px;
            margin-bottom: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--accent-color);
            font-size: 1.2rem;
        }
        
        .video-input {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .video-input input {
            flex-grow: 1;
            padding: 10px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            color: var(--text-color);
            min-width: 200px;
        }
        
        /* Footer Styles */
        footer {
            text-align: center;
            padding: 20px 0;
            margin-top: 50px;
            border-top: 1px solid var(--border-color);
            color: #999;
        }
        
        /* Loading Spinner */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,215,0,.3);
            border-radius: 50%;
            border-top-color: var(--accent-color);
            animation: spin 1s ease-in-out infinite;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        /* Mobile Optimization */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 20px;
                justify-content: center;
            }
            
            nav li {
                margin: 5px;
            }
            
            .logo {
                font-size: 2rem;
            }
            
            .music-player {
                flex-direction: column;
                align-items: flex-start;
                padding: 10px;
            }
            
            .player-controls {
                margin-bottom: 10px;
                width: 100%;
                justify-content: center;
            }
            
            .player-info {
                width: 100%;
            }
            
            .gallery-container {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
            
            .video-player {
                height: 250px;
            }
            
            .calendar-grid {
                grid-template-columns: repeat(7, 1fr);
                gap: 5px;
                font-size: 0.8rem;
            }
            
            .calendar-day {
                padding: 5px;
                min-height: 60px;
            }
            
            h1 {
                font-size: 1.8rem;
            }
            
            h2 {
                font-size: 1.5rem;
            }
        }
        
        @media (max-width: 480px) {
            .app-container {
                padding: 10px;
                padding-bottom: 120px;
            }
            
            .gallery-container {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .calendar-grid {
                grid-template-columns: repeat(7, 1fr);
                font-size: 0.7rem;
            }
            
            .calendar-day {
                min-height: 50px;
                padding: 3px;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <header>
            <div class="logo">
                <span class="graffiti">rauschbringer.cloud</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#" class="nav-link active" data-target="gallery">Bildergalerie</a></li>
                    <li><a href="#" class="nav-link" data-target="bulletin">Schwarzes Brett</a></li>
                    <li><a href="#" class="nav-link" data-target="calendar">Terminkalender</a></li>
                    <li><a href="#" class="nav-link" data-target="video">Video-Player</a></li>
                </ul>
            </nav>
        </header>
        
        <main>
            <!-- Bildergalerie Section -->
            <section id="gallery" class="main-content active">
                <h1>Bildergalerie</h1>
                <p>Teile deine besten Techno-Momente mit der Community!</p>
                
                <button class="upload-btn" id="upload-image">Bild hochladen</button>
                
                <div class="gallery-container" id="image-gallery">
                    <!-- Gallery items will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Schwarzes Brett Section -->
            <section id="bulletin" class="main-content">
                <h1>Schwarzes Brett</h1>
                <p>Tausche dich mit der Community aus!</p>
                
                <div class="post-form">
                    <h3>Neuen Beitrag erstellen</h3>
                    <div class="form-group">
                        <label for="post-title">Titel</label>
                        <input type="text" id="post-title" class="form-control" placeholder="Titel deines Beitrags">
                    </div>
                    <div class="form-group">
                        <label for="post-content">Inhalt</label>
                        <textarea id="post-content" class="form-control" placeholder="Was möchtest du teilen?"></textarea>
                    </div>
                    <div class="form-group">
                        <label for="post-media">Medien-URL (Bild, Video oder Audio)</label>
                        <input type="text" id="post-media" class="form-control" placeholder="https://...">
                    </div>
                    <button class="upload-btn" id="create-post">Beitrag posten</button>
                </div>
                
                <div class="posts-container" id="bulletin-posts">
                    <!-- Posts will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Terminkalender Section -->
            <section id="calendar" class="main-content">
                <h1>Terminkalender</h1>
                <p>Verpasse keine Party! Hier findest du alle kommenden Events.</p>
                
                <div class="calendar-container">
                    <div class="calendar-header">
                        <h2 id="current-month">November 2023</h2>
                        <div>
                            <button class="player-btn" id="prev-month">‹</button>
                            <button class="player-btn" id="next-month">›</button>
                        </div>
                    </div>
                    
                    <div class="calendar-grid" id="calendar-days">
                        <!-- Calendar will be populated by JavaScript -->
                    </div>
                </div>
                
                <h2>Kommende Events</h2>
                <div class="posts-container" id="events-list">
                    <!-- Events will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Video-Player Section -->
            <section id="video" class="main-content">
                <h1>Video-Player</h1>
                <p>Teile und schaue Live-Streams und Videos mit der Community!</p>
                
                <div class="video-container">
                    <div class="video-player" id="main-video-player">
                        Video-Player - Füge einen Link hinzu, um zu starten
                    </div>
                    
                    <div class="video-input">
                        <input type="text" id="video-url" class="form-control" placeholder="YouTube, Twitch oder andere Video-URL">
                        <button class="upload-btn" id="load-video">Video laden</button>
                    </div>
                </div>
                
                <h2>Empfohlene Streams</h2>
                <div class="posts-container" id="stream-list">
                    <!-- Recommended streams will be populated by JavaScript -->
                </div>
            </section>
        </main>
        
        <footer>
            <p>rauschbringer.cloud - Die Techno Community App | Admin: Rauschbringer</p>
            <p>© 2023 Alle Rechte vorbehalten</p>
        </footer>
    </div>
    
    <!-- Music Player -->
    <div class="music-player" id="music-player" style="display: none;">
        <div class="player-controls">
            <button class="player-btn" id="prev-btn">⏮</button>
            <button class="player-btn" id="play-btn">▶</button>
            <button class="player-btn" id="next-btn">⏭</button>
        </div>
        <div class="player-info">
            <div class="player-title">Rauschbringer - Techno Beats</div>
            <div class="progress-bar">
                <div class="progress" id="music-progress"></div>
            </div>
        </div>
        <div class="player-volume">
            <button class="player-btn" id="volume-btn">🔊</button>
        </div>
    </div>

    <script>
        // Navigation between sections
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                
                // Remove active class from all links and sections
                document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
                document.querySelectorAll('.main-content').forEach(s => s.classList.remove('active'));
                
                // Add active class to clicked link and corresponding section
                this.classList.add('active');
                const targetId = this.getAttribute('data-target');
                document.getElementById(targetId).classList.add('active');
                
                // Start music player when gallery is opened
                if (targetId === 'gallery') {
                    document.getElementById('music-player').style.display = 'flex';
                    // Simulate music starting
                    if (!window.musicStarted) {
                        window.musicStarted = true;
                     <!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>rauschbringer.cloud | Techno Community</title>
    <meta name="description" content="Die offizielle Techno Community App von Rauschbringer - Bilder, Events, Musik und mehr">
    <style>
        :root {
            --primary-bg: #000000;
            --secondary-bg: #111111;
            --accent-color: #FFD700;
            --text-color: #FFFFFF;
            --border-color: #333333;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--primary-bg);
            color: var(--text-color);
            overflow-x: hidden;
            min-height: 100vh;
        }
        
        .app-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            padding-bottom: 100px; /* Platz für Music Player */
        }
        
        /* Header Styles */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
            border-bottom: 2px solid var(--accent-color);
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        
        .logo {
            font-family: 'Arial Black', sans-serif;
            font-size: 2.5rem;
            color: var(--accent-color);
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 10px;
        }
        
        .graffiti {
            font-family: 'Impact', sans-serif;
            position: relative;
            display: inline-block;
        }
        
        .graffiti::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--accent-color);
            box-shadow: 0 0 10px var(--accent-color);
        }
        
        nav ul {
            display: flex;
            list-style: none;
            flex-wrap: wrap;
        }
        
        nav li {
            margin-left: 15px;
            margin-bottom: 10px;
        }
        
        nav a {
            color: var(--text-color);
            text-decoration: none;
            font-weight: bold;
            padding: 10px 15px;
            border-radius: 5px;
            transition: all 0.3s ease;
            display: block;
        }
        
        nav a:hover, nav a.active {
            background-color: var(--accent-color);
            color: var(--primary-bg);
        }
        
        /* Main Content Styles */
        .main-content {
            display: none;
            min-height: 500px;
        }
        
        .main-content.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        h1, h2, h3 {
            color: var(--accent-color);
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        h1 {
            font-size: 2.2rem;
            border-bottom: 1px solid var(--accent-color);
            padding-bottom: 10px;
        }
        
        h2 {
            font-size: 1.8rem;
        }
        
        /* Gallery Styles */
        .gallery-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 5px;
            height: 200px;
            cursor: pointer;
            transition: transform 0.3s ease;
            background: var(--secondary-bg);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .gallery-item:hover {
            transform: scale(1.05);
        }
        
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .upload-btn {
            background-color: var(--accent-color);
            color: var(--primary-bg);
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            margin-bottom: 20px;
            transition: all 0.3s ease;
        }
        
        .upload-btn:hover {
            background-color: #ffed4a;
            box-shadow: 0 0 15px var(--accent-color);
        }
        
        /* Music Player Styles */
        .music-player {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: var(--secondary-bg);
            padding: 15px;
            border-top: 2px solid var(--accent-color);
            display: flex;
            align-items: center;
            z-index: 1000;
        }
        
        .player-controls {
            display: flex;
            align-items: center;
            margin-right: 20px;
        }
        
        .player-btn {
            background: none;
            border: none;
            color: var(--accent-color);
            font-size: 1.5rem;
            cursor: pointer;
            margin: 0 10px;
            padding: 5px;
        }
        
        .player-info {
            flex-grow: 1;
        }
        
        .player-title {
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .progress-bar {
            width: 100%;
            height: 5px;
            background-color: var(--border-color);
            border-radius: 5px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background-color: var(--accent-color);
            width: 30%;
        }
        
        /* Bulletin Board Styles */
        .post-form {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        
        .form-control {
            width: 100%;
            padding: 10px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            color: var(--text-color);
        }
        
        textarea.form-control {
            min-height: 100px;
            resize: vertical;
        }
        
        .posts-container {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .post {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            border-left: 3px solid var(--accent-color);
        }
        
        .post-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            flex-wrap: wrap;
        }
        
        .post-author {
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .post-date {
            color: #999;
            font-size: 0.9rem;
        }
        
        .post-content {
            margin-bottom: 15px;
        }
        
        .post-media {
            margin-bottom: 15px;
        }
        
        .post-media img, .post-media video, .post-media audio {
            max-width: 100%;
            border-radius: 5px;
        }
        
        /* Calendar Styles */
        .calendar-container {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 10px;
        }
        
        .calendar-day {
            background-color: var(--primary-bg);
            padding: 10px;
            border-radius: 5px;
            text-align: center;
            min-height: 80px;
        }
        
        .calendar-day.header {
            background-color: transparent;
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .event {
            background-color: var(--accent-color);
            color: var(--primary-bg);
            padding: 5px;
            border-radius: 3px;
            margin-top: 5px;
            font-size: 0.8rem;
            cursor: pointer;
        }
        
        /* Video Player Styles */
        .video-container {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .video-player {
            width: 100%;
            height: 400px;
            background-color: var(--primary-bg);
            border-radius: 5px;
            margin-bottom: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--accent-color);
            font-size: 1.2rem;
        }
        
        .video-input {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .video-input input {
            flex-grow: 1;
            padding: 10px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            color: var(--text-color);
            min-width: 200px;
        }
        
        /* Footer Styles */
        footer {
            text-align: center;
            padding: 20px 0;
            margin-top: 50px;
            border-top: 1px solid var(--border-color);
            color: #999;
        }
        
        /* Loading Spinner */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,215,0,.3);
            border-radius: 50%;
            border-top-color: var(--accent-color);
            animation: spin 1s ease-in-out infinite;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        /* Mobile Optimization */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 20px;
                justify-content: center;
            }
            
            nav li {
                margin: 5px;
            }
            
            .logo {
                font-size: 2rem;
            }
            
            .music-player {
                flex-direction: column;
                align-items: flex-start;
                padding: 10px;
            }
            
            .player-controls {
                margin-bottom: 10px;
                width: 100%;
                justify-content: center;
            }
            
            .player-info {
                width: 100%;
            }
            
            .gallery-container {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
            
            .video-player {
                height: 250px;
            }
            
            .calendar-grid {
                grid-template-columns: repeat(7, 1fr);
                gap: 5px;
                font-size: 0.8rem;
            }
            
            .calendar-day {
                padding: 5px;
                min-height: 60px;
            }
            
            h1 {
                font-size: 1.8rem;
            }
            
            h2 {
                font-size: 1.5rem;
            }
        }
        
        @media (max-width: 480px) {
            .app-container {
                padding: 10px;
                padding-bottom: 120px;
            }
            
            .gallery-container {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .calendar-grid {
                grid-template-columns: repeat(7, 1fr);
                font-size: 0.7rem;
            }
            
            .calendar-day {
                min-height: 50px;
                padding: 3px;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <header>
            <div class="logo">
                <span class="graffiti">rauschbringer.cloud</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#" class="nav-link active" data-target="gallery">Bildergalerie</a></li>
                    <li><a href="#" class="nav-link" data-target="bulletin">Schwarzes Brett</a></li>
                    <li><a href="#" class="nav-link" data-target="calendar">Terminkalender</a></li>
                    <li><a href="#" class="nav-link" data-target="video">Video-Player</a></li>
                </ul>
            </nav>
        </header>
        
        <main>
            <!-- Bildergalerie Section -->
            <section id="gallery" class="main-content active">
                <h1>Bildergalerie</h1>
                <p>Teile deine besten Techno-Momente mit der Community!</p>
                
                <button class="upload-btn" id="upload-image">Bild hochladen</button>
                
                <div class="gallery-container" id="image-gallery">
                    <!-- Gallery items will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Schwarzes Brett Section -->
            <section id="bulletin" class="main-content">
                <h1>Schwarzes Brett</h1>
                <p>Tausche dich mit der Community aus!</p>
                
                <div class="post-form">
                    <h3>Neuen Beitrag erstellen</h3>
                    <div class="form-group">
                        <label for="post-title">Titel</label>
                        <input type="text" id="post-title" class="form-control" placeholder="Titel deines Beitrags">
                    </div>
                    <div class="form-group">
                        <label for="post-content">Inhalt</label>
                        <textarea id="post-content" class="form-control" placeholder="Was möchtest du teilen?"></textarea>
                    </div>
                    <div class="form-group">
                        <label for="post-media">Medien-URL (Bild, Video oder Audio)</label>
                        <input type="text" id="post-media" class="form-control" placeholder="https://...">
                    </div>
                    <button class="upload-btn" id="create-post">Beitrag posten</button>
                </div>
                
                <div class="posts-container" id="bulletin-posts">
                    <!-- Posts will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Terminkalender Section -->
            <section id="calendar" class="main-content">
                <h1>Terminkalender</h1>
                <p>Verpasse keine Party! Hier findest du alle kommenden Events.</p>
                
                <div class="calendar-container">
                    <div class="calendar-header">
                        <h2 id="current-month">November 2023</h2>
                        <div>
                            <button class="player-btn" id="prev-month">‹</button>
                            <button class="player-btn" id="next-month">›</button>
                        </div>
                    </div>
                    
                    <div class="calendar-grid" id="calendar-days">
                        <!-- Calendar will be populated by JavaScript -->
                    </div>
                </div>
                
                <h2>Kommende Events</h2>
                <div class="posts-container" id="events-list">
                    <!-- Events will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Video-Player Section -->
            <section id="video" class="main-content">
                <h1>Video-Player</h1>
                <p>Teile und schaue Live-Streams und Videos mit der Community!</p>
                
                <div class="video-container">
                    <div class="video-player" id="main-video-player">
                        Video-Player - Füge einen Link hinzu, um zu starten
                    </div>
                    
                    <div class="video-input">
                        <input type="text" id="video-url" class="form-control" placeholder="YouTube, Twitch oder andere Video-URL">
                        <button class="upload-btn" id="load-video">Video laden</button>
                    </div>
                </div>
                
                <h2>Empfohlene Streams</h2>
                <div class="posts-container" id="stream-list">
                    <!-- Recommended streams will be populated by JavaScript -->
                </div>
            </section>
        </main>
        
        <footer>
            <p>rauschbringer.cloud - Die Techno Community App | Admin: Rauschbringer</p>
            <p>© 2023 Alle Rechte vorbehalten</p>
        </footer>
    </div>
    
    <!-- Music Player -->
    <div class="music-player" id="music-player" style="display: none;">
        <div class="player-controls">
            <button class="player-btn" id="prev-btn">⏮</button>
            <button class="player-btn" id="play-btn">▶</button>
            <button class="player-btn" id="next-btn">⏭</button>
        </div>
        <div class="player-info">
            <div class="player-title">Rauschbringer - Techno Beats</div>
            <div class="progress-bar">
                <div class="progress" id="music-progress"></div>
            </div>
        </div>
        <div class="player-volume">
            <button class="player-btn" id="volume-btn">🔊</button>
        </div>
    </div>

    <script>
        // Navigation between sections
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                
                // Remove active class from all links and sections
                document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
                document.querySelectorAll('.main-content').forEach(s => s.classList.remove('active'));
                
                // Add active class to clicked link and corresponding section
                this.classList.add('active');
                const targetId = this.getAttribute('data-target');
                document.getElementById(targetId).classList.add('active');
                
                // Start music player when gallery is opened
                if (targetId === 'gallery') {
                    document.getElementById('music-player').style.display = 'flex';
                    // Simulate music starting
                    if (!window.musicStarted) {
                        window.musicStarted = true;
                     <!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>rauschbringer.cloud | Techno Community</title>
    <meta name="description" content="Die offizielle Techno Community App von Rauschbringer - Bilder, Events, Musik und mehr">
    <style>
        :root {
            --primary-bg: #000000;
            --secondary-bg: #111111;
            --accent-color: #FFD700;
            --text-color: #FFFFFF;
            --border-color: #333333;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--primary-bg);
            color: var(--text-color);
            overflow-x: hidden;
            min-height: 100vh;
        }
        
        .app-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            padding-bottom: 100px; /* Platz für Music Player */
        }
        
        /* Header Styles */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
            border-bottom: 2px solid var(--accent-color);
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        
        .logo {
            font-family: 'Arial Black', sans-serif;
            font-size: 2.5rem;
            color: var(--accent-color);
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 10px;
        }
        
        .graffiti {
            font-family: 'Impact', sans-serif;
            position: relative;
            display: inline-block;
        }
        
        .graffiti::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--accent-color);
            box-shadow: 0 0 10px var(--accent-color);
        }
        
        nav ul {
            display: flex;
            list-style: none;
            flex-wrap: wrap;
        }
        
        nav li {
            margin-left: 15px;
            margin-bottom: 10px;
        }
        
        nav a {
            color: var(--text-color);
            text-decoration: none;
            font-weight: bold;
            padding: 10px 15px;
            border-radius: 5px;
            transition: all 0.3s ease;
            display: block;
        }
        
        nav a:hover, nav a.active {
            background-color: var(--accent-color);
            color: var(--primary-bg);
        }
        
        /* Main Content Styles */
        .main-content {
            display: none;
            min-height: 500px;
        }
        
        .main-content.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        h1, h2, h3 {
            color: var(--accent-color);
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        h1 {
            font-size: 2.2rem;
            border-bottom: 1px solid var(--accent-color);
            padding-bottom: 10px;
        }
        
        h2 {
            font-size: 1.8rem;
        }
        
        /* Gallery Styles */
        .gallery-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 5px;
            height: 200px;
            cursor: pointer;
            transition: transform 0.3s ease;
            background: var(--secondary-bg);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .gallery-item:hover {
            transform: scale(1.05);
        }
        
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .upload-btn {
            background-color: var(--accent-color);
            color: var(--primary-bg);
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            margin-bottom: 20px;
            transition: all 0.3s ease;
        }
        
        .upload-btn:hover {
            background-color: #ffed4a;
            box-shadow: 0 0 15px var(--accent-color);
        }
        
        /* Music Player Styles */
        .music-player {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: var(--secondary-bg);
            padding: 15px;
            border-top: 2px solid var(--accent-color);
            display: flex;
            align-items: center;
            z-index: 1000;
        }
        
        .player-controls {
            display: flex;
            align-items: center;
            margin-right: 20px;
        }
        
        .player-btn {
            background: none;
            border: none;
            color: var(--accent-color);
            font-size: 1.5rem;
            cursor: pointer;
            margin: 0 10px;
            padding: 5px;
        }
        
        .player-info {
            flex-grow: 1;
        }
        
        .player-title {
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .progress-bar {
            width: 100%;
            height: 5px;
            background-color: var(--border-color);
            border-radius: 5px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background-color: var(--accent-color);
            width: 30%;
        }
        
        /* Bulletin Board Styles */
        .post-form {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        
        .form-control {
            width: 100%;
            padding: 10px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            color: var(--text-color);
        }
        
        textarea.form-control {
            min-height: 100px;
            resize: vertical;
        }
        
        .posts-container {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .post {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            border-left: 3px solid var(--accent-color);
        }
        
        .post-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            flex-wrap: wrap;
        }
        
        .post-author {
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .post-date {
            color: #999;
            font-size: 0.9rem;
        }
        
        .post-content {
            margin-bottom: 15px;
        }
        
        .post-media {
            margin-bottom: 15px;
        }
        
        .post-media img, .post-media video, .post-media audio {
            max-width: 100%;
            border-radius: 5px;
        }
        
        /* Calendar Styles */
        .calendar-container {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 10px;
        }
        
        .calendar-day {
            background-color: var(--primary-bg);
            padding: 10px;
            border-radius: 5px;
            text-align: center;
            min-height: 80px;
        }
        
        .calendar-day.header {
            background-color: transparent;
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .event {
            background-color: var(--accent-color);
            color: var(--primary-bg);
            padding: 5px;
            border-radius: 3px;
            margin-top: 5px;
            font-size: 0.8rem;
            cursor: pointer;
        }
        
        /* Video Player Styles */
        .video-container {
            background-color: var(--secondary-bg);
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        
        .video-player {
            width: 100%;
            height: 400px;
            background-color: var(--primary-bg);
            border-radius: 5px;
            margin-bottom: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--accent-color);
            font-size: 1.2rem;
        }
        
        .video-input {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .video-input input {
            flex-grow: 1;
            padding: 10px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            color: var(--text-color);
            min-width: 200px;
        }
        
        /* Footer Styles */
        footer {
            text-align: center;
            padding: 20px 0;
            margin-top: 50px;
            border-top: 1px solid var(--border-color);
            color: #999;
        }
        
        /* Loading Spinner */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,215,0,.3);
            border-radius: 50%;
            border-top-color: var(--accent-color);
            animation: spin 1s ease-in-out infinite;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        /* Mobile Optimization */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 20px;
                justify-content: center;
            }
            
            nav li {
                margin: 5px;
            }
            
            .logo {
                font-size: 2rem;
            }
            
            .music-player {
                flex-direction: column;
                align-items: flex-start;
                padding: 10px;
            }
            
            .player-controls {
                margin-bottom: 10px;
                width: 100%;
                justify-content: center;
            }
            
            .player-info {
                width: 100%;
            }
            
            .gallery-container {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
            
            .video-player {
                height: 250px;
            }
            
            .calendar-grid {
                grid-template-columns: repeat(7, 1fr);
                gap: 5px;
                font-size: 0.8rem;
            }
            
            .calendar-day {
                padding: 5px;
                min-height: 60px;
            }
            
            h1 {
                font-size: 1.8rem;
            }
            
            h2 {
                font-size: 1.5rem;
            }
        }
        
        @media (max-width: 480px) {
            .app-container {
                padding: 10px;
                padding-bottom: 120px;
            }
            
            .gallery-container {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .calendar-grid {
                grid-template-columns: repeat(7, 1fr);
                font-size: 0.7rem;
            }
            
            .calendar-day {
                min-height: 50px;
                padding: 3px;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <header>
            <div class="logo">
                <span class="graffiti">rauschbringer.cloud</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#" class="nav-link active" data-target="gallery">Bildergalerie</a></li>
                    <li><a href="#" class="nav-link" data-target="bulletin">Schwarzes Brett</a></li>
                    <li><a href="#" class="nav-link" data-target="calendar">Terminkalender</a></li>
                    <li><a href="#" class="nav-link" data-target="video">Video-Player</a></li>
                </ul>
            </nav>
        </header>
        
        <main>
            <!-- Bildergalerie Section -->
            <section id="gallery" class="main-content active">
                <h1>Bildergalerie</h1>
                <p>Teile deine besten Techno-Momente mit der Community!</p>
                
                <button class="upload-btn" id="upload-image">Bild hochladen</button>
                
                <div class="gallery-container" id="image-gallery">
                    <!-- Gallery items will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Schwarzes Brett Section -->
            <section id="bulletin" class="main-content">
                <h1>Schwarzes Brett</h1>
                <p>Tausche dich mit der Community aus!</p>
                
                <div class="post-form">
                    <h3>Neuen Beitrag erstellen</h3>
                    <div class="form-group">
                        <label for="post-title">Titel</label>
                        <input type="text" id="post-title" class="form-control" placeholder="Titel deines Beitrags">
                    </div>
                    <div class="form-group">
                        <label for="post-content">Inhalt</label>
                        <textarea id="post-content" class="form-control" placeholder="Was möchtest du teilen?"></textarea>
                    </div>
                    <div class="form-group">
                        <label for="post-media">Medien-URL (Bild, Video oder Audio)</label>
                        <input type="text" id="post-media" class="form-control" placeholder="https://...">
                    </div>
                    <button class="upload-btn" id="create-post">Beitrag posten</button>
                </div>
                
                <div class="posts-container" id="bulletin-posts">
                    <!-- Posts will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Terminkalender Section -->
            <section id="calendar" class="main-content">
                <h1>Terminkalender</h1>
                <p>Verpasse keine Party! Hier findest du alle kommenden Events.</p>
                
                <div class="calendar-container">
                    <div class="calendar-header">
                        <h2 id="current-month">November 2023</h2>
                        <div>
                            <button class="player-btn" id="prev-month">‹</button>
                            <button class="player-btn" id="next-month">›</button>
                        </div>
                    </div>
                    
                    <div class="calendar-grid" id="calendar-days">
                        <!-- Calendar will be populated by JavaScript -->
                    </div>
                </div>
                
                <h2>Kommende Events</h2>
                <div class="posts-container" id="events-list">
                    <!-- Events will be populated by JavaScript -->
                </div>
            </section>
            
            <!-- Video-Player Section -->
            <section id="video" class="main-content">
                <h1>Video-Player</h1>
                <p>Teile und schaue Live-Streams und Videos mit der Community!</p>
                
                <div class="video-container">
                    <div class="video-player" id="main-video-player">
                        Video-Player - Füge einen Link hinzu, um zu starten
                    </div>
                    
                    <div class="video-input">
                        <input type="text" id="video-url" class="form-control" placeholder="YouTube, Twitch oder andere Video-URL">
                        <button class="upload-btn" id="load-video">Video laden</button>
                    </div>
                </div>
                
                <h2>Empfohlene Streams</h2>
                <div class="posts-container" id="stream-list">
                    <!-- Recommended streams will be populated by JavaScript -->
                </div>
            </section>
        </main>
        
        <footer>
            <p>rauschbringer.cloud - Die Techno Community App | Admin: Rauschbringer</p>
            <p>© 2023 Alle Rechte vorbehalten</p>
        </footer>
    </div>
    
    <!-- Music Player -->
    <div class="music-player" id="music-player" style="display: none;">
        <div class="player-controls">
            <button class="player-btn" id="prev-btn">⏮</button>
            <button class="player-btn" id="play-btn">▶</button>
            <button class="player-btn" id="next-btn">⏭</button>
        </div>
        <div class="player-info">
            <div class="player-title">Rauschbringer - Techno Beats</div>
            <div class="progress-bar">
                <div class="progress" id="music-progress"></div>
            </div>
        </div>
        <div class="player-volume">
            <button class="player-btn" id="volume-btn">🔊</button>
        </div>
    </div>

    <script>
        // Navigation between sections
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                
                // Remove active class from all links and sections
                document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
                document.querySelectorAll('.main-content').forEach(s => s.classList.remove('active'));
                
                // Add active class to clicked link and corresponding section
                this.classList.add('active');
                const targetId = this.getAttribute('data-target');
                document.getElementById(targetId).classList.add('active');
                
                // Start music player when gallery is opened
                if (targetId === 'gallery') {
                    document.getElementById('music-player').style.display = 'flex';
                    // Simulate music starting
                    if (!window.musicStarted) {
                        window.musicStarted = true;
                     is opened
                if (targetId === 'gallery') {
                    document.getElementById('music-player').style.display = 'flex';
                    // Simulate music starting
                    
                    if (!window.musicStarted) {
                        window.musicStarted = true;
                     
