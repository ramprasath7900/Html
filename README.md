# Html
User authentication system 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IBM-NJ User Authentication System</title>
    <link rel="stylesheet" href="style.css"> 
</head>
<body>

    <div class="container">
        <header>
            <h1>IBM-NJ Authentication</h1>
            <p>Access your services securely.</p>
        </header>

        <section id="login-section">
            <form id="loginForm">
                <h2>Log In</h2>
                
                <div class="input-group">
                    <label for="loginUsername">Username / Email</label>
                    <input type="text" id="loginUsername" placeholder="Enter your username or email" required>
                </div>
                
                <div class="input-group">
                    <label for="loginPassword">Password</label>
                    <input type="password" id="loginPassword" placeholder="Enter your password" required>
                </div>
                
                <div class="input-group">
                    <label class="checkbox-label">
                        <input type="checkbox" id="rememberMe">Remember Me
                    </label>
                </div>
                
                <button type="submit">Log In</button>
                
                <p>Don't have an account? <a href="#" id="showRegister">Register</a></p>
            </form>
        </section>

        <section id="register-section">
            <form id="registerForm" class="hidden"> <h2>Register</h2>
                <p>Create a new account to access IBM-NJ services.</p>
                
                <div class="input-group">
                    <label for="registerUsername">Username</label>
                    <input type="text" id="registerUsername" placeholder="Enter your username" required>
                </div>
                
                <div class="input-group">
                    <label for="registerEmail">Email</label>
                    <input type="email" id="registerEmail" placeholder="Enter your email" required>
                </div>

                <div class="input-group">
                    <label for="registerPhone">Phone Number</label>
                    <input type="tel" id="registerPhone" placeholder="Enter your phone number">
                </div>
                
                <div class="input-group">
                    <label for="registerPassword">Password</label>
                    <input type="password" id="registerPassword" placeholder="Enter your password" required>
                </div>
                
                <div class="input-group">
                    <label for="confirmPassword">Confirm Password</label>
                    <input type="password" id="confirmPassword" placeholder="Confirm your password" required>
                </div>
                
                <div class="input-group">
                    <label class="checkbox-label">
                        <input type="checkbox" id="terms" required>I agree to the <a href="#">terms and conditions</a>
                    </label>
                </div>
                
                <button type="submit">Register</button>

                <p>Already have an account? <a href="#" id="showLogin">Log In</a></p>
            </form>
        </section>

    </div>

    <script src="app.js"></script> 
</body>
</html>
