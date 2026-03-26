<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BGMI - FREE EXCLUSIVE REWARDS</title>
    <link href="https://fonts.googleapis.com" rel="stylesheet">
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Oswald', sans-serif;
            background: #121212;
            color: #fff;
            text-align: center;
        }
        .header {
            background: #000;
            padding: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid #ffcc00;
        }
        .hero-section {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://via.placeholder.com'); /* यहाँ अपनी गन इमेज डालें */
            background-size: cover;
            padding: 40px 20px;
        }
        .gun-img {
            width: 80%;
            max-width: 500px;
            filter: drop-shadow(0 0 20px #00e5ff);
        }
        .promo-text {
            font-size: 28px;
            color: #ffcc00;
            text-transform: uppercase;
            margin: 20px 0;
            font-weight: bold;
            text-shadow: 2px 2px #000;
        }
        .rewards-grid {
            display: flex;
            justify-content: center;
            gap: 15px;
            padding: 20px;
            flex-wrap: wrap;
        }
        .card {
            background: #a31111; /* लाल बैकग्राउंड इमेज की तरह */
            border: 2px solid #fff;
            padding: 15px;
            width: 100px;
            border-radius: 5px;
        }
        .card img { width: 100%; }
        .card .qty { font-weight: bold; margin-bottom: 10px; }
        .collect-btn {
            background: #ffcc00;
            color: #000;
            border: none;
            padding: 8px 15px;
            font-weight: bold;
            cursor: pointer;
            text-transform: uppercase;
            width: 100%;
            margin-top: 10px;
        }
        .collect-btn:hover { background: #fff; }
        .footer {
            font-size: 12px;
            color: #888;
            padding: 20px;
        }
    </style>
</head>
<body>

    <div class="header">
        <img src="https://via.placeholder.com" alt="BGMI">
        <img src="https://via.placeholder.com" alt="KRAFTON">
    </div>

    <div class="hero-section">
        <img src="https://via.placeholder.com" alt="M416 Glacier" class="gun-img">
        <div class="promo-text">COLLECT YOUR FREE EXCLUSIVE REWARDS NOW</div>
    </div>

    <div class="rewards-grid">
        <!-- Card 1 -->
        <div class="card">
            <img src="https://via.placeholder.com" alt="Item">
            <div class="qty">10</div>
            <button class="collect-btn" onclick="claim()">COLLECT</button>
        </div>
        <!-- Card 2 -->
        <div class="card">
            <img src="https://via.placeholder.com" alt="Item">
            <div class="qty">10</div>
            <button class="collect-btn" onclick="claim()">COLLECT</button>
        </div>
        <!-- Card 3 -->
        <div class="card">
            <img src="https://via.placeholder.com" alt="Item">
            <div class="qty">10</div>
            <button class="collect-btn" onclick="claim()">COLLECT</button>
        </div>
    </div>

    <div class="footer">
        © 2026 KRAFTON, Inc. All rights reserved. <br>
        <a href="#" style="color:#888;">Privacy Policy</a> | <a href="#" style="color:#888;">Terms</a>
    </div>

    <script>
        function claim() {
            alert("Redirecting to Official BGMI Redemption Center...");
            window.location.href = "https://www.battlegroundsmobileindia.com";
        }
    </script>
</body>
</html>
