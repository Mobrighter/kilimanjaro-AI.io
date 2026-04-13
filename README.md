[index.php](https://github.com/user-attachments/files/26680734/index.php)
<?php
session_start();

// ═══════════════════════════════════════════
// CHANGE THIS PASSWORD TO YOUR OWN
define('ACCESS_PASSWORD', 'PipFlow2025!');
// ═══════════════════════════════════════════

$error = '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $entered = trim($_POST['password'] ?? '');
    if ($entered === ACCESS_PASSWORD) {
        $_SESSION['auth'] = true;
        $_SESSION['auth_time'] = time();
        header('Location: platform.php');
        exit;
    } else {
        $error = 'Incorrect password. Please try again.';
        // Log failed attempts
        file_put_contents('login_attempts.log',
            date('Y-m-d H:i:s') . ' | FAILED | IP: ' . $_SERVER['REMOTE_ADDR'] . "\n",
            FILE_APPEND
        );
    }
}

// Auto-logout after 8 hours
if (isset($_SESSION['auth_time']) && (time() - $_SESSION['auth_time']) > 28800) {
    session_destroy();
    $error = 'Session expired. Please log in again.';
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>PipFlow AI — Secure Access</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=Space+Grotesk:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet"/>
<style>
*{box-sizing:border-box;margin:0;padding:0;}
html,body{height:100%;background:#03080d;font-family:'Space Grotesk',sans-serif;}
body{display:flex;align-items:center;justify-content:center;min-height:100vh;
  background:radial-gradient(ellipse 80% 60% at 50% 0%,rgba(0,180,110,0.08) 0%,transparent 60%),#03080d;}
.box{width:100%;max-width:400px;padding:20px;}
.logo{text-align:center;margin-bottom:36px;}
.logo-mark{font-family:'Syne',sans-serif;font-size:28px;font-weight:800;
  background:linear-gradient(130deg,#00dc96,#f5c842);-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.logo-sub{font-size:10px;color:#3d7060;letter-spacing:3px;text-transform:uppercase;margin-top:4px;font-family:'JetBrains Mono',monospace;}
.card{background:#0b1825;border:1px solid rgba(0,220,150,0.12);border-radius:14px;padding:32px;
  box-shadow:0 20px 60px rgba(0,0,0,0.5);}
.card::before{content:'';display:block;height:1px;background:linear-gradient(90deg,transparent,rgba(0,220,150,0.4),transparent);margin:-32px -32px 28px;}
.card-title{font-family:'Syne',sans-serif;font-size:17px;font-weight:700;color:#dff2ec;margin-bottom:6px;}
.card-sub{font-size:12px;color:#3d7060;margin-bottom:24px;}
.field{margin-bottom:16px;}
.field label{display:block;font-size:10px;color:#3d7060;letter-spacing:1.5px;text-transform:uppercase;
  margin-bottom:6px;font-family:'JetBrains Mono',monospace;}
.field input{width:100%;background:#071018;border:1px solid rgba(0,220,150,0.12);border-radius:8px;
  padding:12px 14px;color:#dff2ec;font-family:'Space Grotesk',sans-serif;font-size:14px;outline:none;transition:border-color .2s;}
.field input:focus{border-color:rgba(0,220,150,0.4);}
.field input::placeholder{color:#3d7060;}
.btn{width:100%;padding:13px;background:#00dc96;border:none;border-radius:8px;color:#000;
  font-family:'Syne',sans-serif;font-size:15px;font-weight:700;cursor:pointer;transition:all .2s;letter-spacing:0.5px;}
.btn:hover{background:#00b87a;transform:translateY(-1px);}
.error{background:rgba(255,61,107,0.1);border:1px solid rgba(255,61,107,0.25);border-radius:8px;
  padding:10px 14px;font-size:12.5px;color:#ff3d6b;margin-bottom:16px;text-align:center;}
.footer{text-align:center;margin-top:20px;font-size:11px;color:#3d7060;font-family:'JetBrains Mono',monospace;}
.lock{font-size:32px;margin-bottom:8px;}
</style>
</head>
<body>
<div class="box">
  <div class="logo">
    <div class="logo-mark">⬡ PipFlow AI</div>
    <div class="logo-sub">Professional Trading Platform</div>
  </div>
  <div class="card">
    <div style="text-align:center;margin-bottom:20px;">
      <div class="lock">🔐</div>
      <div class="card-title">Secure Access</div>
      <div class="card-sub">Enter your platform password to continue</div>
    </div>
    <?php if($error): ?>
      <div class="error"><?= htmlspecialchars($error) ?></div>
    <?php endif; ?>
    <form method="POST">
      <div class="field">
        <label>Platform Password</label>
        <input type="password" name="password" placeholder="Enter password..." autofocus required/>
      </div>
      <button type="submit" class="btn">Enter Platform →</button>
    </form>
  </div>
  <div class="footer">PipFlow AI v3.0 · XAU/USD Specialist · 10 Strategies</div>
</div>
</body>
</html>
