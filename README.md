<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Matka X Pro | Premium Gaming</title>
    <style>
        :root {
            --gold: #F0C850;
            --gold-dark: #C49B20;
            --green: #00E676;
            --red: #FF5252;
            --bg: #06060E;
            --surface: #0E0E1A;
            --surface2: #161625;
            --surface3: #1E1E30;
            --text: #EDEDF0;
            --text2: #A0A0B8;
            --text3: #6A6A80;
            --border: #252540;
            --glow-gold: 0 0 30px rgba(240, 200, 80, 0.35);
            --glow-green: 0 0 30px rgba(0, 230, 118, 0.35);
            --radius-sm: 10px;
            --radius: 16px;
            --radius-lg: 22px;
            --radius-xl: 28px;
            --font: 'Segoe UI', system-ui, -apple-system, sans-serif;
            --transition: 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        html {
            font-size: 16px;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            background: var(--bg);
            color: var(--text);
            font-family: var(--font);
            min-height: 100vh;
            min-height: 100dvh;
            overflow-x: hidden;
            padding-bottom: 90px;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
            user-select: none;
            -webkit-user-select: none;
        }

        /* PARTICLE CANVAS */
        #particleCanvas {
            position: fixed;
            inset: 0;
            z-index: 0;
            pointer-events: none;
            opacity: 0.5;
        }

        /* TOAST CONTAINER */
        #toastContainer {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 9999;
            display: flex;
            flex-direction: column;
            gap: 8px;
            pointer-events: none;
            width: 90%;
            max-width: 400px;
        }
        .toast {
            padding: 14px 20px;
            border-radius: var(--radius);
            font-weight: 600;
            font-size: 0.9rem;
            text-align: center;
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            animation: toastIn 0.4s ease-out, toastOut 0.35s ease-in forwards;
            pointer-events: auto;
            letter-spacing: 0.01em;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
        }
        .toast.success {
            background: rgba(0, 200, 83, 0.2);
            border: 1px solid rgba(0, 230, 118, 0.5);
            color: #00E676;
        }
        .toast.error {
            background: rgba(255, 50, 50, 0.2);
            border: 1px solid rgba(255, 82, 82, 0.5);
            color: #FF5252;
        }
        .toast.info {
            background: rgba(240, 200, 80, 0.15);
            border: 1px solid rgba(240, 200, 80, 0.5);
            color: #F0C850;
        }
        @keyframes toastIn {
            from {
                opacity: 0;
                transform: translateY(-30px) scale(0.9);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }
        @keyframes toastOut {
            0%,
            70% {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
            100% {
                opacity: 0;
                transform: translateY(-20px) scale(0.85);
            }
        }

        /* SPLASH */
        #splash {
            position: fixed;
            inset: 0;
            background: radial-gradient(ellipse at center, #0a0a1a 0%, #000 100%);
            z-index: 2000;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            transition: opacity 0.7s ease-out, visibility 0.7s ease-out;
        }
        #splash.hidden {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }
        .splash-logo {
            font-size: clamp(3rem, 8vw, 5rem);
            font-weight: 900;
            letter-spacing: -4px;
            background: linear-gradient(135deg, #F0C850 0%, #FFE082 40%, #C49B20 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: logoPulse 2s ease-in-out infinite;
            text-shadow: none;
        }
        @keyframes logoPulse {
            0%,
            100% {
                filter: brightness(1);
            }
            50% {
                filter: brightness(1.4);
            }
        }
        .splash-subtitle {
            font-size: 0.85rem;
            color: #707090;
            letter-spacing: 0.3em;
            margin-top: 8px;
            text-transform: uppercase;
        }
        .splash-quote {
            font-size: 0.9rem;
            color: #8888A8;
            font-style: italic;
            margin-top: 28px;
            text-align: center;
            max-width: 85%;
            line-height: 1.6;
            opacity: 0;
            animation: fadeSlideUp 1.2s forwards 0.6s;
        }
        @keyframes fadeSlideUp {
            from {
                opacity: 0;
                transform: translateY(18px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .splash-loader {
            margin-top: 30px;
            width: 50px;
            height: 3px;
            background: #1a1a30;
            border-radius: 3px;
            overflow: hidden;
        }
        .splash-loader div {
            height: 100%;
            background: var(--gold);
            border-radius: 3px;
            animation: loaderBar 2s ease-in-out infinite;
            width: 30%;
        }
        @keyframes loaderBar {
            0% {
                transform: translateX(-100%);
            }
            100% {
                transform: translateX(400%);
            }
        }

        /* RULES OVERLAY */
        #rulesOverlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.92);
            z-index: 1900;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 24px;
        }
        #rulesOverlay.show {
            display: flex;
        }
        .rules-card {
            background: var(--surface2);
            border: 1px solid var(--border);
            padding: 28px 24px;
            border-radius: var(--radius-lg);
            max-width: 420px;
            width: 100%;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6);
        }
        .rules-card h2 {
            font-size: 1.5rem;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .rules-list {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .rules-list li {
            background: var(--surface3);
            padding: 12px 16px;
            border-radius: var(--radius-sm);
            font-size: 0.85rem;
            color: #c0c0d0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 1px solid transparent;
            transition: var(--transition);
        }
        .rules-list li:hover {
            border-color: var(--border);
        }
        .rules-list li b {
            color: var(--gold);
            font-weight: 700;
        }
        .rules-list .payout-tag {
            background: rgba(240, 200, 80, 0.15);
            color: var(--gold);
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 700;
        }
        .btn-primary {
            background: linear-gradient(135deg, #F0C850, #C49B20);
            color: #000;
            border: none;
            padding: 15px 24px;
            border-radius: var(--radius);
            font-weight: 700;
            font-size: 0.95rem;
            cursor: pointer;
            width: 100%;
            margin-top: 16px;
            letter-spacing: 0.02em;
            transition: var(--transition);
            box-shadow: 0 4px 20px rgba(240, 200, 80, 0.2);
        }
        .btn-primary:active {
            transform: scale(0.97);
            box-shadow: 0 2px 10px rgba(240, 200, 80, 0.35);
        }
        .btn-secondary {
            background: var(--surface3);
            color: #fff;
            border: 1px solid var(--border);
            padding: 13px 20px;
            border-radius: var(--radius);
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            width: 100%;
            margin-top: 10px;
            transition: var(--transition);
        }
        .btn-secondary:active {
            background: #2a2a40;
        }

        /* TOP DASHBOARD */
        .top-dash {
            background: rgba(14, 14, 26, 0.85);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            padding: 16px 20px;
            display: flex;
            justify-content: space-around;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid var(--border);
            gap: 8px;
        }
        .asset-item {
            text-align: center;
            flex: 1;
        }
        .asset-item small {
            display: block;
            color: var(--text3);
            font-size: 0.68rem;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            margin-bottom: 4px;
        }
        .asset-item .val {
            font-size: 1.25rem;
            font-weight: 800;
            color: var(--gold);
            letter-spacing: -0.02em;
        }
        .asset-item .val.usdt {
            color: var(--green);
        }
        .asset-divider {
            width: 1px;
            height: 30px;
            background: var(--border);
            flex-shrink: 0;
        }

        /* MAIN CONTAINER */
        .container {
            padding: 16px;
            max-width: 460px;
            margin: auto;
            position: relative;
            z-index: 1;
        }

        /* REWARD ROW */
        .reward-row {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 8px;
            margin-bottom: 16px;
        }
        .action-box {
            background: var(--surface2);
            border: 1px solid var(--border);
            padding: 14px 8px;
            border-radius: var(--radius);
            text-align: center;
            cursor: pointer;
            font-size: 0.78rem;
            font-weight: 600;
            transition: var(--transition);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            letter-spacing: 0.02em;
        }
        .action-box:active {
            transform: scale(0.95);
            background: var(--surface3);
        }
        .action-box .icon {
            font-size: 1.4rem;
        }
        .action-box.highlight {
            border-color: rgba(0, 230, 118, 0.5);
            color: var(--green);
            background: rgba(0, 230, 118, 0.06);
        }
        .action-box.disabled {
            opacity: 0.45;
            pointer-events: none;
        }

        /* GAME BOX */
        .game-box {
            background: var(--surface);
            border: 1px solid var(--border);
            padding: 22px 18px;
            border-radius: var(--radius-lg);
            box-shadow: 0 8px 40px rgba(0, 0, 0, 0.3);
        }
        .game-box h3 {
            font-size: 1rem;
            margin-bottom: 14px;
            color: var(--text2);
            letter-spacing: 0.03em;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .card-row {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin: 22px 0;
            flex-wrap: wrap;
        }
        .card-slot {
            width: 58px;
            height: 82px;
            background: #0a0a16;
            border: 2px solid var(--border);
            border-radius: var(--radius-sm);
            font-size: 2.4rem;
            font-weight: 900;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: all 0.3s ease;
            color: #fff;
            position: relative;
            overflow: hidden;
            letter-spacing: -1px;
        }
        .card-slot.revealed {
            border-color: var(--gold);
            color: var(--gold);
            box-shadow: var(--glow-gold);
            animation: cardReveal 0.5s ease-out;
        }
        .card-slot.sum-slot {
            border-color: #444;
            background: #0f0f1f;
        }
        .card-slot.sum-slot.revealed {
            border-color: var(--green);
            color: var(--green);
            box-shadow: var(--glow-green);
        }
        @keyframes cardReveal {
            0% {
                transform: rotateY(90deg) scale(0.7);
            }
            60% {
                transform: rotateY(-10deg) scale(1.08);
            }
            100% {
                transform: rotateY(0) scale(1);
            }
        }

        select,
        input {
            width: 100%;
            padding: 14px 16px;
            margin-bottom: 10px;
            background: var(--surface3);
            border: 1px solid var(--border);
            color: #fff;
            border-radius: var(--radius-sm);
            font-size: 0.9rem;
            font-family: var(--font);
            transition: var(--transition);
            outline: none;
            -webkit-appearance: none;
            appearance: none;
        }
        select {
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%23888' stroke-width='2'%3E%3Cpath d='M6 9l6 6 6-6'%3E%3C/path%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: right 16px center;
            padding-right: 40px;
            cursor: pointer;
        }
        input:focus,
        select:focus {
            border-color: #555;
            box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.03);
        }
        input::placeholder {
            color: #505060;
        }
        .play-btn {
            background: linear-gradient(135deg, #F0C850 0%, #D4A020 100%);
            color: #000;
            font-weight: 800;
            width: 100%;
            padding: 17px;
            border-radius: var(--radius);
            border: none;
            cursor: pointer;
            font-size: 1rem;
            letter-spacing: 0.04em;
            transition: var(--transition);
            box-shadow: 0 6px 24px rgba(200, 150, 30, 0.3);
            position: relative;
            overflow: hidden;
        }
        .play-btn:active {
            transform: scale(0.96);
            box-shadow: 0 3px 12px rgba(200, 150, 30, 0.5);
        }
        .play-btn:disabled {
            background: #333;
            color: #666;
            box-shadow: none;
            pointer-events: none;
        }
        .play-btn .btn-shimmer {
            position: absolute;
            inset: 0;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.25), transparent);
            transform: translateX(-100%);
            animation: shimmer 2.5s infinite;
        }
        @keyframes shimmer {
            100% {
                transform: translateX(100%);
            }
        }

        /* PROFILE */
        #profileView {
            display: none;
        }
        #profileView.show {
            display: block;
        }
        #gameView.hidden {
            display: none;
        }
        .profile-header {
            text-align: center;
            padding: 20px 0;
        }
        .avatar-circle {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: var(--surface3);
            margin: 0 auto 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.4rem;
            border: 3px solid var(--gold);
            box-shadow: var(--glow-gold);
        }
        .badge {
            display: inline-block;
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 700;
            letter-spacing: 0.06em;
            margin-bottom: 16px;
            transition: var(--transition);
        }
        .badge.unverified {
            background: #2a1015;
            color: #FF5252;
            border: 1px solid #441;
        }
        .badge.verified {
            background: #0a2015;
            color: #00E676;
            border: 1px solid #141;
        }
        .stat-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 8px;
        }
        .stat-item {
            background: var(--surface2);
            border: 1px solid var(--border);
            padding: 14px;
            border-radius: var(--radius);
            text-align: center;
        }
        .stat-item .stat-val {
            font-size: 1.3rem;
            font-weight: 800;
            color: var(--gold);
        }
        .stat-item .stat-label {
            font-size: 0.68rem;
            color: var(--text3);
            text-transform: uppercase;
            letter-spacing: 0.06em;
            margin-top: 2px;
        }

        /* MODALS */
        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.9);
            z-index: 1500;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        .modal.show {
            display: flex;
        }
        .modal-content {
            background: var(--surface2);
            padding: 24px;
            border-radius: var(--radius-lg);
            width: 100%;
            max-width: 380px;
            border: 1px solid var(--border);
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.7);
            animation: modalIn 0.3s ease-out;
        }
        @keyframes modalIn {
            from {
                opacity: 0;
                transform: scale(0.9) translateY(20px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }
        .modal-content h3 {
            margin-bottom: 12px;
            font-size: 1.2rem;
        }
        .modal-close {
            float: right;
            background: none;
            border: none;
            color: #888;
            font-size: 1.3rem;
            cursor: pointer;
            padding: 4px 8px;
        }
        .history-list {
            max-height: 250px;
            overflow-y: auto;
            margin: 10px 0;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }
        .history-item {
            background: var(--surface3);
            padding: 10px 14px;
            border-radius: var(--radius-sm);
            font-size: 0.8rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 1px solid transparent;
        }
        .history-item.win {
            border-color: rgba(0, 230, 118, 0.3);
        }
        .history-item.loss {
            border-color: rgba(255, 82, 82, 0.2);
        }

        /* NAV */
        nav {
            position: fixed;
            bottom: 0;
            width: 100%;
            background: rgba(10, 10, 20, 0.9);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-around;
            padding: 10px 0 16px;
            z-index: 100;
            gap: 4px;
        }
        .nav-item {
            color: #555;
            font-size: 0.72rem;
            cursor: pointer;
            text-align: center;
            padding: 8px 16px;
            border-radius: 20px;
            transition: var(--transition);
            font-weight: 600;
            letter-spacing: 0.03em;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
        }
        .nav-item .nav-icon {
            font-size: 1.3rem;
        }
        .nav-item.active {
            color: var(--gold);
            background: rgba(240, 200, 80, 0.08);
        }

        /* CONFETTI */
        .confetti-piece {
            position: fixed;
            z-index: 3000;
            pointer-events: none;
            animation: confettiFall linear forwards;
        }
        @keyframes confettiFall {
            0% {
                transform: translateY(-120vh) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(110vh) rotate(720deg);
                opacity: 0;
            }
        }

        /* SCROLLBAR */
        ::-webkit-scrollbar {
            width: 4px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #2a2a40;
            border-radius: 4px;
        }

        /* RESPONSIVE */
        @media (max-width: 380px) {
            .card-slot {
                width: 48px;
                height: 68px;
                font-size: 1.8rem;
            }
            .card-row {
                gap: 6px;
            }
            .top-dash {
                padding: 12px 10px;
            }
            .asset-item .val {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>

    <!-- Particle Background -->
    <canvas id="particleCanvas"></canvas>

    <!-- Toast Container -->
    <div id="toastContainer"></div>

    <!-- Splash Screen -->
    <div id="splash">
        <div class="splash-logo">MATKA X</div>
        <div class="splash-subtitle">PREMIUM</div>
        <div class="splash-quote">"Fortune favors the bold. Every shuffle is a new destiny."</div>
        <div class="splash-loader"><div></div></div>
    </div>

    <!-- Rules Overlay -->
    <div id="rulesOverlay">
        <div class="rules-card">
            <h2>📜 Game Rules</h2>
            <ul class="rules-list">
                <li><b>ANK</b> Single Digit <span class="payout-tag">9x</span></li>
                <li><b>JODI</b> Two-Digit Pair <span class="payout-tag">90x</span></li>
                <li><b>PANA</b> Three-Digit Exact <span class="payout-tag">800x</span></li>
            </ul>
            <p style="font-size:0.7rem;color:#666;margin-top:8px;">3 cards drawn • ANK = sum mod 10 • JODI = first 2 cards • PANA = all 3</p>
            <button class="btn-primary" onclick="closeRules()">I UNDERSTAND — LET'S PLAY</button>
        </div>
    </div>

    <!-- Top Dashboard -->
    <div class="top-dash">
        <div class="asset-item">
            <small>Coin Balance</small>
            <div class="val" id="coinBal">1000</div>
        </div>
        <div class="asset-divider"></div>
        <div class="asset-item">
            <small>USD Value</small>
            <div class="val usdt" id="usdtBal">$10.00</div>
        </div>
        <div class="asset-divider"></div>
        <div class="asset-item">
            <small>Total Plays</small>
            <div class="val" id="totalPlays" style="color:#ccc;">0</div>
        </div>
    </div>

    <!-- Game View -->
    <div class="container" id="gameView">
        <div class="reward-row">
            <div class="action-box" id="dailyBtn" onclick="claimDaily()">
                <span class="icon">🎁</span> Daily +100
            </div>
            <div class="action-box" onclick="watchAd()">
                <span class="icon">📺</span> Ad +50
            </div>
            <div class="action-box highlight" onclick="openBuyModal()">
                <span class="icon">💎</span> Deposit
            </div>
        </div>

        <div class="game-box">
            <h3>🎯 Place Your Bet</h3>
            <select id="gameType" onchange="onGameTypeChange()">
                <option value="ank">ANK — Single Digit (0-9) • Payout 9x</option>
                <option value="jodi">JODI — Two Digits (00-99) • Payout 90x</option>
                <option value="pana">PANA — Three Digits (000-999) • Payout 800x</option>
            </select>
            <input type="number" id="betAmt" placeholder="Bet Amount in Coins (min 10)" min="10">
            <input type="text" id="betNum" placeholder="Your Number" inputmode="numeric" maxlength="3">
            <button class="play-btn" id="playBtn" onclick="playGame()">
                <span class="btn-shimmer"></span>
                🎰 CONFIRM & SHUFFLE
            </button>
            <div class="card-row">
                <div class="card-slot" id="c1">?</div>
                <div class="card-slot" id="c2">?</div>
                <div class="card-slot" id="c3">?</div>
                <div class="card-slot sum-slot" id="cSum" style="font-size:1.2rem;">SUM</div>
            </div>
            <p style="text-align:center;font-size:0.7rem;color:#555;margin-top:4px;" id="gameHint">Guess the sum digit (0-9)</p>
        </div>

        <!-- Quick Stats -->
        <div class="stat-grid" style="margin-top:12px;">
            <div class="stat-item">
                <div class="stat-val" id="statWins">0</div>
                <div class="stat-label">Wins</div>
            </div>
            <div class="stat-item">
                <div class="stat-val" style="color:#FF5252;" id="statLosses">0</div>
                <div class="stat-label">Losses</div>
            </div>
        </div>
    </div>

    <!-- Profile View -->
    <div class="container" id="profileView">
        <div class="profile-header">
            <div class="avatar-circle">👤</div>
            <h3 style="margin:4px 0;">Player_ADI</h3>
            <div class="badge unverified" id="verifyBadge">⚠ UNVERIFIED</div>
            <button class="btn-secondary" onclick="openVerifyModal()" style="max-width:250px;margin:0 auto;">
                🔐 Start KYC Verification
            </button>
        </div>
        <div class="stat-grid">
            <div class="stat-item">
                <div class="stat-val" id="profWins">0</div>
                <div class="stat-label">Total Wins</div>
            </div>
            <div class="stat-item">
                <div class="stat-val" style="color:#FF5252;" id="profLosses">0</div>
                <div class="stat-label">Total Losses</div>
            </div>
            <div class="stat-item">
                <div class="stat-val" style="color:#ccc;" id="profWagered">0</div>
                <div class="stat-label">Coins Wagered</div>
            </div>
            <div class="stat-item">
                <div class="stat-val" style="color:var(--green);" id="profWon">0</div>
                <div class="stat-label">Coins Won</div>
            </div>
        </div>
        <button class="btn-secondary" onclick="openHistoryModal()" style="margin-top:12px;">📋 View Bet History</button>
        <button class="btn-secondary" onclick="resetAllData()" style="margin-top:6px;color:#FF5252;">🗑 Reset All Data</button>
    </div>

    <!-- Buy Modal -->
    <div class="modal" id="buyModal">
        <div class="modal-content">
            <button class="modal-close" onclick="closeModals()">✕</button>
            <h3 style="color:var(--green);">💎 Deposit Coins</h3>
            <p style="font-size:0.8rem;color:#888;">Range: 1,000 – 50,000 Coins</p>
            <input type="number" id="buyAmount" placeholder="Enter Amount" min="1000" max="50000">
            <button class="btn-primary" onclick="confirmPurchase()" style="background:linear-gradient(135deg,#00E676,#00C853);">
                DEPOSIT NOW
            </button>
            <p onclick="closeModals()" style="text-align:center;color:#555;margin-top:12px;cursor:pointer;">Cancel</p>
        </div>
    </div>

    <!-- Verify Modal -->
    <div class="modal" id="verifyModal">
        <div class="modal-content">
            <button class="modal-close" onclick="closeModals()">✕</button>
            <h3 style="color:var(--gold);">🔐 KYC Verification</h3>
            <input type="text" id="kycInput" placeholder="Enter Email or Govt ID">
            <button class="btn-primary" onclick="completeKYC()">SUBMIT FOR VERIFICATION</button>
        </div>
    </div>

    <!-- History Modal -->
    <div class="modal" id="historyModal">
        <div class="modal-content" style="max-width:420px;">
            <button class="modal-close" onclick="closeModals()">✕</button>
            <h3>📋 Bet History</h3>
            <div class="history-list" id="historyList">
                <p style="color:#555;text-align:center;">No bets placed yet.</p>
            </div>
            <button class="btn-secondary" onclick="closeModals()">Close</button>
        </div>
    </div>

    <!-- Bottom Navigation -->
    <nav>
        <div class="nav-item active" data-tab="game" onclick="switchTab('game')">
            <span class="nav-icon">🏠</span> Home
        </div>
        <div class="nav-item" data-tab="profile" onclick="switchTab('profile')">
            <span class="nav-icon">👤</span> Profile
        </div>
        <div class="nav-item" data-tab="history" onclick="openHistoryModal()">
            <span class="nav-icon">📋</span> History
        </div>
    </nav>

    <script>
        // ==================== STATE ====================
        const STATE = {
            balance: parseInt(localStorage.getItem('mx_bal')) || 1000,
            isVerified: localStorage.getItem('mx_v') === 'true',
            totalPlays: parseInt(localStorage.getItem('mx_plays')) || 0,
            totalWins: parseInt(localStorage.getItem('mx_wins')) || 0,
            totalLosses: parseInt(localStorage.getItem('mx_losses')) || 0,
            totalWagered: parseInt(localStorage.getItem('mx_wagered')) || 0,
            totalWon: parseInt(localStorage.getItem('mx_won')) || 0,
            history: JSON.parse(localStorage.getItem('mx_history') || '[]'),
            isPlaying: false,
            currentGameType: 'ank',
        };

        function saveState() {
            localStorage.setItem('mx_bal', STATE.balance);
            localStorage.setItem('mx_v', STATE.isVerified);
            localStorage.setItem('mx_plays', STATE.totalPlays);
            localStorage.setItem('mx_wins', STATE.totalWins);
            localStorage.setItem('mx_losses', STATE.totalLosses);
            localStorage.setItem('mx_wagered', STATE.totalWagered);
            localStorage.setItem('mx_won', STATE.totalWon);
            localStorage.setItem('mx_history', JSON.stringify(STATE.history.slice(-100)));
        }

        // ==================== TOAST SYSTEM ====================
        function showToast(msg, type = 'info', duration = 2800) {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            toast.className = `toast ${type}`;
            toast.textContent = msg;
            toast.style.animationDuration = `${duration}ms`;
            container.appendChild(toast);
            setTimeout(() => { if (toast.parentNode) toast.remove(); }, duration);
        }

        // ==================== SOUND ====================
        function playSound(type) {
            try {
                const ctx = new(window.AudioContext || window.webkitAudioContext)();
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.connect(gain);
                gain.connect(ctx.destination);
                gain.gain.value = 0.08;
                if (type === 'win') {
                    osc.frequency.setValueAtTime(600, ctx.currentTime);
                    osc.frequency.linearRampToValueAtTime(1200, ctx.currentTime + 0.2);
                    osc.type = 'triangle';
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.35);
                } else if (type === 'loss') {
                    osc.frequency.setValueAtTime(200, ctx.currentTime);
                    osc.frequency.linearRampToValueAtTime(80, ctx.currentTime + 0.3);
                    osc.type = 'sawtooth';
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.35);
                } else if (type === 'click') {
                    osc.frequency.setValueAtTime(800, ctx.currentTime);
                    osc.type = 'sine';
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.08);
                } else if (type === 'shuffle') {
                    osc.frequency.setValueAtTime(300, ctx.currentTime);
                    osc.frequency.linearRampToValueAtTime(900, ctx.currentTime + 0.15);
                    osc.type = 'square';
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.18);
                }
                osc.start(ctx.currentTime);
                osc.stop(ctx.currentTime + 0.4);
            } catch (e) { /* silent */ }
        }

        // ==================== CONFETTI ====================
        function spawnConfetti(count = 80) {
            const colors = ['#F0C850', '#FFE082', '#FF5252', '#00E676', '#448AFF', '#FF6D00', '#E040FB',
            '#00BCD4'];
            for (let i = 0; i < count; i++) {
                setTimeout(() => {
                    const el = document.createElement('div');
                    el.className = 'confetti-piece';
                    el.style.left = Math.random() * 100 + '%';
                    el.style.top = -(Math.random() * 30 + 10) + 'px';
                    el.style.width = (Math.random() * 8 + 4) + 'px';
                    el.style.height = (Math.random() * 8 + 4) + 'px';
                    el.style.background = colors[Math.floor(Math.random() * colors.length)];
                    el.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
                    el.style.animationDuration = (Math.random() * 2 + 2) + 's';
                    el.style.animationDelay = '0s';
                    document.body.appendChild(el);
                    setTimeout(() => { if (el.parentNode) el.remove(); }, 3500);
                }, i * 20);
            }
        }

        // ==================== PARTICLES ====================
        function initParticles() {
            const canvas = document.getElementById('particleCanvas');
            const ctx = canvas.getContext('2d');
            let particles = [];
            const maxP = 40;

            function resize() {
                canvas.width = window.innerWidth;
                canvas.height = window.innerHeight;
            }
            resize();
            window.addEventListener('resize', resize);

            class Particle {
                constructor() {
                    this.reset();
                }
                reset() {
                    this.x = Math.random() * canvas.width;
                    this.y = Math.random() * canvas.height;
                    this.r = Math.random() * 1.5 + 0.4;
                    this.vx = (Math.random() - 0.5) * 0.3;
                    this.vy = (Math.random() - 0.5) * 0.3;
                    this.alpha = Math.random() * 0.35 + 0.1;
                }
                update() {
                    this.x += this.vx;
                    this.y += this.vy;
                    if (this.x < 0 || this.x > canvas.width || this.y < 0 || this.y > canvas.height) this
                        .reset();
                }
                draw() {
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, this.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(240,200,80,${this.alpha})`;
                    ctx.fill();
                }
            }

            for (let i = 0; i < maxP; i++) particles.push(new Particle());

            function animate() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                particles.forEach(p => { p.update();
                    p.draw(); });
                requestAnimationFrame(animate);
            }
            animate();
        }

        // ==================== UI UPDATE ====================
        function updateUI() {
            document.getElementById('coinBal').innerText = STATE.balance.toLocaleString();
            document.getElementById('usdtBal').innerText = '$' + (STATE.balance * 0.01).toFixed(2);
            document.getElementById('totalPlays').innerText = STATE.totalPlays;
            document.getElementById('statWins').innerText = STATE.totalWins;
            document.getElementById('statLosses').innerText = STATE.totalLosses;
            document.getElementById('profWins').innerText = STATE.totalWins;
            document.getElementById('profLosses').innerText = STATE.totalLosses;
            document.getElementById('profWagered').innerText = STATE.totalWagered.toLocaleString();
            document.getElementById('profWon').innerText = STATE.totalWon.toLocaleString();

            const badge = document.getElementById('verifyBadge');
            if (STATE.isVerified) {
                badge.textContent = '✅ VERIFIED';
                badge.className = 'badge verified';
            } else {
                badge.textContent = '⚠ UNVERIFIED';
                badge.className = 'badge unverified';
            }

            const lastClaim = localStorage.getItem('mx_daily');
            const dailyBtn = document.getElementById('dailyBtn');
            if (lastClaim === new Date().toDateString()) {
                dailyBtn.classList.add('disabled');
                dailyBtn.querySelector('.icon').textContent = '✅';
                dailyBtn.style.opacity = '0.5';
            } else {
                dailyBtn.classList.remove('disabled');
                dailyBtn.querySelector('.icon').textContent = '🎁';
                dailyBtn.style.opacity = '1';
            }

            saveState();
        }

        // ==================== GAME TYPE CHANGE ====================
        function onGameTypeChange() {
            const gt = document.getElementById('gameType').value;
            STATE.currentGameType = gt;
            const hint = document.getElementById('gameHint');
            const betNum = document.getElementById('betNum');
            betNum.value = '';
            if (gt === 'ank') {
                hint.textContent = 'Guess the sum digit (0-9)';
                betNum.placeholder = 'Enter 0-9';
                betNum.maxLength = 1;
            } else if (gt === 'jodi') {
                hint.textContent = 'Guess the first 2 cards as a pair (00-99)';
                betNum.placeholder = 'Enter 00-99';
                betNum.maxLength = 2;
            } else {
                hint.textContent = 'Guess the exact 3-card sequence (000-999)';
                betNum.placeholder = 'Enter 000-999';
                betNum.maxLength = 3;
            }
        }

        // ==================== PLAY GAME ====================
        async function playGame() {
            if (STATE.isPlaying) return;
            const amt = parseInt(document.getElementById('betAmt').value);
            const userNumRaw = document.getElementById('betNum').value.trim();
            const gt = STATE.currentGameType;

            if (!amt || amt < 10) { showToast('Minimum bet is 10 coins', 'error'); return; }
            if (amt > STATE.balance) { showToast('Insufficient balance!', 'error'); return; }
            if (!userNumRaw) { showToast('Please enter your number', 'error'); return; }

            let userNum, expectedLen;
            if (gt === 'ank') { expectedLen = 1;
                userNum = parseInt(userNumRaw); if (isNaN(userNum) || userNum < 0 || userNum > 9) { showToast(
                        'ANK: Enter a single digit 0-9', 'error'); return; } } else if (gt === 'jodi') { expectedLen = 2;
                userNum = userNumRaw.padStart(2, '0'); if (!/^\d{2}$/.test(userNum) || parseInt(userNum) > 99) { showToast(
                        'JODI: Enter 2 digits 00-99', 'error'); return; }
                userNum = parseInt(userNum); } else { expectedLen = 3;
                userNum = userNumRaw.padStart(3, '0'); if (!/^\d{3}$/.test(userNum) || parseInt(userNum) > 999) { showToast(
                        'PANA: Enter 3 digits 000-999', 'error'); return; }
                userNum = parseInt(userNum); }

            STATE.isPlaying = true;
            STATE.balance -= amt;
            STATE.totalPlays++;
            STATE.totalWagered += amt;
            updateUI();
            document.getElementById('playBtn').disabled = true;

            const cards = [document.getElementById('c1'), document.getElementById('c2'), document.getElementById('c3'),
                document.getElementById('cSum')
            ];
            cards.forEach(c => { c.textContent = '?';
                c.classList.remove('revealed'); });
            document.getElementById('cSum').textContent = 'SUM';

            // Shuffle animation
            const shuffleDuration = 1800;
            const shuffleInterval = 60;
            let shuffleCount = 0;
            const maxShuffles = Math.floor(shuffleDuration / shuffleInterval);

            const shufflePromise = new Promise(resolve => {
                const interval = setInterval(() => {
                    for (let i = 0; i < 3; i++) cards[i].textContent = Math.floor(Math.random() * 10);
                    cards[3].textContent = Math.floor(Math.random() * 10);
                    shuffleCount++;
                    if (shuffleCount % 4 === 0) playSound('shuffle');
                    if (shuffleCount >= maxShuffles) { clearInterval(interval);
                        resolve(); }
                }, shuffleInterval);
            });

            await shufflePromise;

            // Draw results
            const r = [Math.floor(Math.random() * 10), Math.floor(Math.random() * 10), Math.floor(Math.random() * 10)];
            const sumDigit = (r[0] + r[1] + r[2]) % 10;
            const jodiResult = parseInt(`${r[0]}${r[1]}`);
            const panaResult = parseInt(`${r[0]}${r[1]}${r[2]}`);

            // Reveal one by one
            for (let i = 0; i < 3; i++) {
                await new Promise(res => setTimeout(res, 700));
                cards[i].textContent = r[i];
                cards[i].classList.add('revealed');
                playSound('click');
            }
            await new Promise(res => setTimeout(res, 600));
            cards[3].textContent = sumDigit;
            cards[3].classList.add('revealed');

            // Determine win
            let won = false;
            let payout = 0;
            if (gt === 'ank' && userNum === sumDigit) { won = true;
                payout = amt * 9; } else if (gt === 'jodi' && userNum === jodiResult) { won = true;
                payout = amt * 90; } else if (gt === 'pana' && userNum === panaResult) { won = true;
                payout = amt * 800; }

            // Record history
            const historyEntry = {
                time: new Date().toISOString(),
                type: gt.toUpperCase(),
                bet: amt,
                userNum: gt === 'ank' ? userNum : (gt === 'jodi' ? String(userNum).padStart(2, '0') : String(userNum)
                    .padStart(3, '0')),
                result: gt === 'ank' ? sumDigit : (gt === 'jodi' ? String(jodiResult).padStart(2, '0') : String(
                    panaResult).padStart(3, '0')),
                cards: `${r[0]}${r[1]}${r[2]}`,
                won,
                payout,
            };
            STATE.history.push(historyEntry);
            if (STATE.history.length > 100) STATE.history = STATE.history.slice(-100);

            if (won) {
                STATE.balance += payout;
                STATE.totalWins++;
                STATE.totalWon += payout;
                playSound('win');
                spawnConfetti(100);
                showToast(`🎉 WINNER! +${payout.toLocaleString()} Coins (${gt.toUpperCase()} ${payout/amt}x)`,
                    'success', 4000);
            } else {
                STATE.totalLosses++;
                playSound('loss');
                showToast(`😔 Better luck next time! Result: ${r[0]}${r[1]}${r[2]} | Sum: ${sumDigit}`, 'error', 3500);
            }

            updateUI();
            STATE.isPlaying = false;
            document.getElementById('playBtn').disabled = false;
            document.getElementById('betAmt').value = '';
            document.getElementById('betNum').value = '';
        }

        // ==================== DAILY & ADS ====================
        function claimDaily() {
            const today = new Date().toDateString();
            if (localStorage.getItem('mx_daily') === today) { showToast('Daily reward already claimed!', 'info'); return; }
            STATE.balance += 100;
            localStorage.setItem('mx_daily', today);
            updateUI();
            playSound('click');
            showToast('🎁 Daily reward: +100 Coins!', 'success');
        }

        function watchAd() {
            showToast('📺 Playing ad...', 'info', 1800);
            playSound('click');
            setTimeout(() => {
                STATE.balance += 50;
                updateUI();
                showToast('✅ Ad complete: +50 Coins!', 'success');
                playSound('click');
            }, 1800);
        }

        // ==================== PURCHASE ====================
        function openBuyModal() { document.getElementById('buyModal').classList.add('show');
            playSound('click'); }

        function confirmPurchase() {
            const val = parseInt(document.getElementById('buyAmount').value);
            if (val >= 1000 && val <= 50000) {
                STATE.balance += val;
                updateUI();
                closeModals();
                showToast(`💎 Deposited ${val.toLocaleString()} Coins!`, 'success');
                playSound('win');
                spawnConfetti(40);
            } else { showToast('Amount must be between 1,000 and 50,000', 'error'); }
        }

        // ==================== KYC ====================
        function openVerifyModal() { document.getElementById('verifyModal').classList.add('show');
            playSound('click'); }

        function completeKYC() {
            const val = document.getElementById('kycInput').value.trim();
            if (val.length > 4) {
                STATE.isVerified = true;
                updateUI();
                closeModals();
                showToast('✅ KYC Verification Submitted!', 'success');
                playSound('win');
            } else { showToast('Please enter a valid ID or email', 'error'); }
        }

        // ==================== HISTORY ====================
        function openHistoryModal() {
            const list = document.getElementById('historyList');
            if (STATE.history.length === 0) {
                list.innerHTML = '<p style="color:#555;text-align:center;">No bets placed yet.</p>';
            } else {
                list.innerHTML = STATE.history.slice().reverse().map(h => {
                    const cls = h.won ? 'win' : 'loss';
                    const icon = h.won ? '✅' : '❌';
                    const timeStr = new Date(h.time).toLocaleString('en-US', { month: 'short',
                        day: 'numeric', hour: '2-digit', minute: '2-digit' });
                    return `<div class="history-item ${cls}">
                <span><b>${h.type}</b> • Bet ${h.userNum} → ${h.result} <small>(${h.cards})</small></span>
                <span style="font-weight:700;">${icon} ${h.won ? '+' + h.payout : '-' + h.bet}</span>
                <small style="color:#555;font-size:0.65rem;">${timeStr}</small>
              </div>`;
                }).join('');
            }
            document.getElementById('historyModal').classList.add('show');
            playSound('click');
        }

        function closeModals() {
            document.querySelectorAll('.modal').forEach(m => m.classList.remove('show'));
        }

        // ==================== RESET ====================
        function resetAllData() {
            if (confirm('⚠️ This will erase ALL data including balance. Are you sure?')) {
                Object.keys(localStorage).forEach(k => { if (k.startsWith('mx_')) localStorage.removeItem(k); });
                STATE.balance = 1000;
                STATE.isVerified = false;
                STATE.totalPlays = 0;
                STATE.totalWins = 0;
                STATE.totalLosses = 0;
                STATE.totalWagered = 0;
                STATE.totalWon = 0;
                STATE.history = [];
                updateUI();
                showToast('🗑 All data has been reset.', 'info');
                location.reload();
            }
        }

        // ==================== NAVIGATION ====================
        function switchTab(tab) {
            document.getElementById('gameView').classList.toggle('hidden', tab !== 'game');
            document.getElementById('profileView').classList.toggle('show', tab === 'profile');
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            const activeNav = document.querySelector(`.nav-item[data-tab="${tab}"]`);
            if (activeNav) activeNav.classList.add('active');
            playSound('click');
        }

        // ==================== RULES & SPLASH ====================
        function closeRules() {
            document.getElementById('rulesOverlay').classList.remove('show');
            playSound('click');
            updateUI();
        }

        // ==================== INIT ====================
        function init() {
            initParticles();
            updateUI();
            onGameTypeChange();

            // Splash sequence
            setTimeout(() => {
                document.getElementById('splash').classList.add('hidden');
                setTimeout(() => {
                    document.getElementById('rulesOverlay').classList.add('show');
                }, 400);
            }, 2800);

            // Close modals on backdrop click
            document.querySelectorAll('.modal').forEach(m => {
                m.addEventListener('click', function(e) { if (e.target === this) closeModals(); });
            });

            // Keyboard shortcut to close modals
            document.addEventListener('keydown', function(e) { if (e.key === 'Escape') closeModals(); });
        }

        init();
        console.log('%c🎰 Matka X Pro %cReady %c| %cBuilt with precision',
            'color:#F0C850;font-size:1.2rem;font-weight:bold;',
            'color:#00E676;',
            'color:#888;',
            'color:#aaa;');
        console.log('%cBalance: %c' + STATE.balance.toLocaleString() + ' coins %c| Plays: %c' + STATE.totalPlays,
            'color:#888;', 'color:#F0C850;', 'color:#888;', 'color:#ccc;');
    </script>
</body>
</html>
