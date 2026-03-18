
<!DOCTYPE html>
<html lang="en" oncontextmenu="return false;" ondragstart="return false;" onselectstart="return false;">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Login</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        /* =========================================
           🌐 GLOBAL DYNAMIC THEME SYSTEM 
        ========================================= */
        :root {
            --bg-dark: #09090b;
            --bg-card: #18181b;
            --border-line: #1e293b;
            
            --orange: #eab308;
            --orange-hover: #eab308;
            
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --btn-text: ;
            
            --success: #10b981;
            --danger: #ef4444;
        }

        /* 🚫 ANTI-COPY, ANTI-SELECT, ANTI-LONG PRESS 🚫 */
        * {
            box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', sans-serif;
            -webkit-tap-highlight-color: transparent;
            -webkit-touch-callout: none; 
            -webkit-user-select: none;   
            -khtml-user-select: none;    
            -moz-user-select: none;      
            -ms-user-select: none;       
            user-select: none;           
        }

        /* Allow typing in inputs */
        input {
            -webkit-user-select: text;
            -khtml-user-select: text;
            -moz-user-select: text;
            -ms-user-select: text;
            user-select: text;
        }

        /* Prevent image drag and save */
        img {
            pointer-events: none;
            -webkit-user-drag: none;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            display: flex; justify-content: center; align-items: center;
            min-height: 100vh; position: relative;
        }

        /* -----------------------------------------
           FLAT & CLEAN AUTH CONTAINER
        ----------------------------------------- */
        .auth-container {
            width: 100%;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .auth-card {
            background-color: var(--bg-dark); /* Match background for clean flat look */
            width: 100%;
            max-width: 400px;
            padding: 20px 15px;
        }

        .header-text { margin-bottom: 35px; text-align: center; }
        .header-text h1 { font-size: 28px; font-weight: 800; color: var(--text-main); margin-bottom: 8px; letter-spacing: -0.5px; }
        .header-text p { font-size: 14px; color: var(--text-muted); font-weight: 500; }

        /* -----------------------------------------
           SEGMENTED TABS
        ----------------------------------------- */
        .tab-wrapper { display: flex; background-color: var(--bg-card); border: 1px solid var(--border-line); border-radius: 12px; padding: 4px; margin-bottom: 25px; }
        .tab-btn {
            flex: 1; text-align: center; padding: 12px 0; font-size: 14px; font-weight: 700;
            color: var(--text-muted); cursor: pointer; border-radius: 8px; transition: all 0.3s ease;
        }
        .tab-btn.active { color: var(--btn-text); background-color: var(--orange); }

        /* -----------------------------------------
           CLEAN SOLID INPUT FIELDS
        ----------------------------------------- */
        .input-box { position: relative; margin-bottom: 20px; }
        
        /* SVG Styling */
        .main-icon { 
            position: absolute; left: 18px; top: 50%; transform: translateY(-50%); 
            width: 20px; height: 20px; transition: 0.3s; 
            opacity: 0.5; /* Muted Look initially */
        }
        
        .input-box input {
            width: 100%; background: var(--bg-card); border: 1.5px solid var(--border-line); 
            padding: 16px 20px 16px 50px; border-radius: 14px; color: var(--text-main); 
            font-size: 15px; font-weight: 500; outline: none; transition: all 0.2s ease;
        }
        .input-box input::placeholder { color: var(--text-muted); }
        .input-box input:focus { border-color: var(--orange); background: var(--bg-card); }
        
        /* Active Filter for SVG on Focus (Makes it Orange via CSS Filter) */
        .input-box input:focus + .main-icon { 
            opacity: 1; 
            filter: brightness(0) saturate(100%) invert(55%) sepia(86%) saturate(3015%) hue-rotate(349deg) brightness(101%) contrast(97%); 
        }

        .eye-btn { 
            position: absolute; right: 18px; top: 50%; transform: translateY(-50%); 
            width: 22px; height: 22px; cursor: pointer; padding: 2px; transition: 0.3s; opacity: 0.5;
            pointer-events: auto; /* Required to click eye button */
        }
        .eye-btn:hover { opacity: 1; }

        /* Forgot Password Link */
        .forgot-link {
            display: block; text-align: right; margin-top: -5px; margin-bottom: 25px;
            font-size: 14px; color: var(--orange); text-decoration: none; font-weight: 600; transition: color 0.2s;
        }
        .forgot-link:hover { color: var(--orange-hover); text-decoration: underline; }

        /* -----------------------------------------
           PRIMARY ACTION BUTTON
        ----------------------------------------- */
        .submit-btn {
            width: 100%; background: var(--orange); color: var(--btn-text); border: none; padding: 18px;
            border-radius: 14px; font-size: 16px; font-weight: 800; letter-spacing: 0.5px; cursor: pointer; text-transform: uppercase; transition: all 0.2s ease;
        }
        .submit-btn:hover { background: var(--orange-hover); transform: translateY(-2px); }
        .submit-btn:active { transform: translateY(0); }
        .submit-btn:disabled { background: var(--border-line); cursor: not-allowed; color: var(--text-muted); transform: none; }

        /* Bottom Link */
        .bottom-link { text-align: center; margin-top: 30px; font-size: 14px; color: var(--text-muted); font-weight: 500; }
        .bottom-link a { color: var(--orange); text-decoration: none; font-weight: 700; margin-left: 5px; transition: color 0.2s; }
        .bottom-link a:hover { color: var(--orange-hover); text-decoration: underline; }

        /* =========================================
           💎 CUSTOM CENTER NOTIFICATION POPUP 💎
        ========================================= */
        .custom-toast-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.6); backdrop-filter: blur(3px); -webkit-backdrop-filter: blur(3px);
            z-index: 9998; opacity: 0; visibility: hidden; transition: 0.3s ease;
        }
        .custom-toast-overlay.show { opacity: 1; visibility: visible; }

        .custom-toast {
            position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%) scale(0.8);
            background: var(--bg-card); border: 1px solid var(--border-line); color: var(--text-main);
            padding: 25px 30px; border-radius: 20px; z-index: 9999;
            display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 15px;
            opacity: 0; visibility: hidden; transition: all 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
            box-shadow: 0 25px 50px rgba(0,0,0,0.8); text-align: center; min-width: 280px; max-width: 90%;
        }
        
        .custom-toast.show { opacity: 1; visibility: visible; transform: translate(-50%, -50%) scale(1); }
        
        /* Popup SVG Image styling */
        .toast-icon-img { width: 55px; height: 55px; }
        
        .custom-toast.success { border-top: 4px solid var(--success); }
        .custom-toast.error { border-top: 4px solid var(--danger); }
        
        .toast-msg { font-size: 16px; font-weight: 600; color: var(--text-main); line-height: 1.4; }
    </style>
</head>
<body>

    <div id="toastOverlay" class="custom-toast-overlay"></div>
    <div id="customToast" class="custom-toast">
        <img src="images/success.svg" id="toastIcon" class="toast-icon-img" alt="Icon">
        <div id="toastMessage" class="toast-msg">Message goes here</div>
    </div>

    <div class="auth-container">
        <div class="auth-card">
            
            <div class="header-text">
                <h1>Welcome Back</h1>
                <p>Log in to your account to continue</p>
            </div>

            <div class="tab-wrapper">
                <div class="tab-btn active" onclick="switchTab('phone')">Phone</div>
                <div class="tab-btn" onclick="switchTab('email')">Email</div>
            </div>

            <form id="loginForm" onsubmit="handleLogin(event)">
                
                <div id="methodPhone" style="display:block;">
                    <div class="input-box">
                        <input type="tel" name="mobile" id="inpMobile" placeholder="Mobile Number" maxlength="10" required 
                               oninput="this.value = this.value.replace(/[^0-9]/g, '').slice(0, 10);">
                        <img src="images/phone.svg" class="main-icon" alt="Phone">
                    </div>
                </div>

                <div id="methodEmail" style="display:none;">
                    <div class="input-box">
                        <input type="email" name="email" id="inpEmail" placeholder="Email Address">
                        <img src="images/email.svg" class="main-icon" alt="Email">
                    </div>
                </div>

                <div class="input-box">
                    <input type="password" name="password" id="inpPass" placeholder="Password" required>
                    <img src="images/lock.svg" class="main-icon" alt="Lock">
                    <img src="images/eye.svg" class="eye-btn" id="eyeIcon" onclick="togglePassword()" alt="Show">
                </div>

                <a href="forgot-password.php" class="forgot-link">Forgot Password?</a>

                <input type="hidden" name="method" id="loginMethod" value="phone">

                <button type="submit" class="submit-btn" id="btnSubmit">Log In</button>

                <div class="bottom-link">
                    Don't have an account? <a href="register.php">Sign Up</a>
                </div>
            </form>
        </div>
    </div>

    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script>
        // Custom Center Notification System with SVG update
        function showNotify(msg, type) {
            const overlay = document.getElementById('toastOverlay');
            const toast = document.getElementById('customToast');
            const iconImg = document.getElementById('toastIcon');
            const text = document.getElementById('toastMessage');

            text.innerText = msg;
            toast.className = 'custom-toast show ' + type;
            overlay.className = 'custom-toast-overlay show';

            if (type === 'success') {
                iconImg.src = 'images/success.svg';
            } else {
                iconImg.src = 'images/error.svg';
            }

            setTimeout(() => {
                toast.classList.remove('show');
                overlay.classList.remove('show');
            }, 2500); 
        }

        // Toggle Password with SVG update
        function togglePassword() {
            const field = document.getElementById("inpPass");
            const iconImg = document.getElementById("eyeIcon");
            if (field.type === "password") {
                field.type = "text";
                iconImg.src = "images/eye-slash.svg"; // Make sure to have this SVG in your images folder
            } else {
                field.type = "password";
                iconImg.src = "images/eye.svg";
            }
        }

        // Tab Switcher
        function switchTab(method) {
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            
            if(method === 'phone') {
                document.querySelector('.tab-btn:first-child').classList.add('active');
                document.getElementById('methodPhone').style.display = 'block';
                document.getElementById('methodEmail').style.display = 'none';
                document.getElementById('loginMethod').value = 'phone';
                document.getElementById('inpMobile').required = true;
                document.getElementById('inpEmail').required = false;
            } else {
                document.querySelector('.tab-btn:last-child').classList.add('active');
                document.getElementById('methodPhone').style.display = 'none';
                document.getElementById('methodEmail').style.display = 'block';
                document.getElementById('loginMethod').value = 'email';
                document.getElementById('inpMobile').required = false;
                document.getElementById('inpEmail').required = true;
            }
        }

        // Form Submission via AJAX
        function handleLogin(e) {
            e.preventDefault();
            
            let btn = $('#btnSubmit');
            let originalText = btn.text();
            
            btn.text('Checking...').prop('disabled', true);

            $.ajax({
                url: 'api/auth_login.php',
                type: 'POST',
                data: $('#loginForm').serialize(),
                success: function(res) {
                    try {
                        let data = typeof res === 'object' ? res : JSON.parse(res);
                        if(data.status === 'success') {
                            showNotify(data.message, "success");
                            setTimeout(() => window.location.href = 'index.php', 1500);
                        } else {
                            showNotify(data.message, "error");
                            btn.text(originalText).prop('disabled', false);
                        }
                    } catch(err) {
                        showNotify("System Error!", "error");
                        btn.text(originalText).prop('disabled', false);
                    }
                },
                error: function() {
                    showNotify("Network Connection Failed!", "error");
                    btn.text(originalText).prop('disabled', false);
                }
            });
        }
    </script>
<script defer src="https://static.cloudflareinsights.com/beacon.min.js/v8c78df7c7c0f484497ecbca7046644da1771523124516" integrity="sha512-8DS7rgIrAmghBFwoOTujcf6D9rXvH8xm8JQ1Ja01h9QX8EzXldiszufYa4IFfKdLUKTTrnSFXLDkUEOTrZQ8Qg==" data-cf-beacon='{"version":"2024.11.0","token":"7bf1ba823b594f048bd651558a35002e","r":1,"server_timing":{"name":{"cfCacheStatus":true,"cfEdge":true,"cfExtPri":true,"cfL4":true,"cfOrigin":true,"cfSpeedBrain":true},"location_startswith":null}}' crossorigin="anonymous"></script>
</body>
</html>
