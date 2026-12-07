# Shelter-
 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SHELTER - Women Empowerment</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- LOGIN PAGE -->
    <section id="loginPage" class="login-container">
        <div class="glass login-box">
            <h1>💜 SHELTER</h1>
            <p>Women Safety & Empowerment</p>

            <form id="loginForm">
                <input type="text" id="username"
                       placeholder="Enter your name" required>

                <input type="password" id="password"
                       placeholder="Enter password" required>

                <button type="submit">Login</button>
            </form>
            <p class="small">Your Safety. Your Future. Your Strength.</p>
        </div>
    </section>

    <!-- MAIN DASHBOARD -->
    <main id="dashboard" class="dashboard hidden">

        <header class="navbar">
            <h2>💜 SHELTER</h2>
            <button class="logout" onclick="logout()">Logout</button>
        </header>

        <section class="welcome">
            <h1>Welcome, <span id="userName">Friend</span>!</h1>
            <p>Empowering Women for a Safer Tomorrow.</p>
        </section>

        <!-- SOS SECTION -->
        <section class="sos-section glass">
            <h2>Emergency Assistance</h2>
            <p>Need help? Access emergency services.</p>

            <button class="sos-button" onclick="sendSOS()">
                🆘 SOS EMERGENCY
            </button>

            <p id="sosStatus">Stay Safe. We are here for you.</p>

            <button class="secondary-btn" onclick="getLocation()">
                📍 Get My Live Location
            </button>

            <p id="locationStatus">Location not shared yet.</p>

            <div class="location-links">
                <a id="hospitalLink" target="_blank" rel="noopener">
                    Nearby Hospitals
                </a>

                <a id="policeLink" target="_blank" rel="noopener">
                    Nearby Police Stations
                </a>
            </div>
        </section>

        <!-- FIVE MAIN FEATURES -->
        <section class="features">

            <div class="feature-card glass">
                <div class="feature-icon">📚</div>
                <h3>Education & Career Hub</h3>
                <ul>
                    <li>Free Learning Resources</li>
                    <li>Job Opportunities</li>
                    <li>Skill Development Courses</li>
                    <li>Career Guidance</li>
                </ul>
                <button onclick="showInfo('education')">
                    Explore
                </button>
            </div>

            <div class="feature-card glass">
                <div class="feature-icon">⚖️</div>
                <h3>Women's Legal Support</h3>
                <ul>
                    <li>Women's Legal Rights</li>
                    <li>Government Schemes</li>
                </ul>
                <button onclick="showInfo('legal')">
                    Explore
                </button>
            </div>

            <div class="feature-card glass">
                <div class="feature-icon">💰</div>
                <h3>Financial Support</h3>
                <ul>
                    <li>Business Guidance</li>
                    <li>Entrepreneurship Resources</li>
                    <li>Financial Independence</li>
                </ul>
                <button onclick="showInfo('finance')">
                    Explore
                </button>
            </div>

            <div class="feature-card glass">
                <div class="feature-icon">👩‍👩‍👧</div>
                <h3>Community Support</h3>
                <ul>
                    <li>Connect With Women</li>
                    <li>Share Experiences</li>
                    <li>Guidance & Support</li>
                </ul>
                <button onclick="showInfo('community')">
                    Explore
                </button>
            </div>

            <div class="feature-card glass">
                <div class="feature-icon">🛡️</div>
                <h3>Safety & Emergency</h3>
                <ul>
                    <li>One-Tap SOS</li>
                    <li>GPS Location</li>
                    <li>Nearby Hospitals</li>
                    <li>Nearby Police Stations</li>
                </ul>
                <button onclick="getLocation()">
                    Find Nearby Help
                </button>
            </div>

        </section>

        <section id="infoPanel" class="glass info-panel hidden">
            <h2 id="infoTitle"></h2>
            <p id="infoText"></p>
            <button onclick="closeInfo()">Close</button>
        </section>

        <footer>
            <p>© 2026 SHELTER | Women Empowerment Platform 💜</p>
        </footer>

    </main>

    <script src="script.js"></script>
</body>
</html>
