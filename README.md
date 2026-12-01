<!DOCTYPE html>
<html lang="en">
<head>
  <!-- Google tag (gtag.js) -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=GTM-PSJBFR4C"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'GTM-PSJBFR4C');
  </script>

  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Urban City Living – Contact Form</title>
  <meta name="author" content="Gavin Kruegel">

  <style>
    /* Top Navigation Boxes Bar */
    .top-nav-boxes {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin: 0 auto 28px;
      padding: 12px;
      max-width: 1024px;
      background-color: #111827;
      border: 2px solid #E033FF;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
      font-family: Arial, Helvetica, sans-serif;
    }

    .nav-box {
      display: inline-block;
      padding: 8px 14px;
      background-color: #1f2937;
      color: #ffffff;
      text-decoration: none;
      font-size: 13px;
      font-weight: bold;
      border: 2px solid rgba(224, 51, 255, 0.6);
      box-shadow: 3px 3px 0px #000000;
      transition: all 0.18s ease;
    }

    .nav-box:hover,
    .nav-box.active {
      background-color: #E033FF;
      color: #ffffff;
      border-color: #ffffff;
      transform: translate(-1px, -1px);
      box-shadow: 4px 4px 0px #000000;
    }

    body {
      max-width: 1024px;
      margin: 0 auto;
      padding: 36px 20px 50px;
      background-color: #f4f4f4;
      font-family: Arial, Helvetica, sans-serif;
    }

    /* Title */
    h1 {
      font-size: 56pt;
      color: #000000;
      text-align: center;
      text-shadow:
        0 0 6px #E033FF,
        0 0 12px #E033FF,
        0 0 24px #E033FF;
      margin-top: 0;
      margin-bottom: 10px;
      line-height: 0.8;
      font-family: Constantia, "Lucida Bright", "DejaVu Serif", Georgia, serif;
    }

    .intro-text {
      text-align: center;
      font-size: 14pt;
      color: #222222;
      margin-top: 18px;
      margin-bottom: 24px;
      font-family: Constantia, "Lucida Bright", "DejaVu Serif", Georgia, serif;
    }

    form {
      width: 100%;
      max-width: 480px;
      margin: 0 auto;
      background-color: #d9f7d9;
      padding: 22px;
      border: 1px solid #696969;
      box-shadow: 2px 3px 8px rgba(0, 0, 0, 0.25);
      box-sizing: border-box;
    }

    fieldset {
      margin-bottom: 16px;
      border: 1px solid #696969;
      padding: 12px 14px;
      background-color: rgba(255, 255, 255, 0.75);
    }

    legend {
      font-weight: bold;
      padding: 0 6px;
      color: #111827;
    }

    label {
      display: block;
      margin-top: 8px;
      font-size: 14px;
      color: #111827;
    }

    .option-block {
      display: flex;
      align-items: center;
      margin-bottom: 6px;
    }

    label.vertical {
      display: inline-block;
      margin-top: 0;
      margin-left: 8px;
      cursor: pointer;
    }

    input[type="text"],
    input[type="email"],
    textarea,
    select {
      width: 100%;
      box-sizing: border-box;
      padding: 8px;
      margin-top: 4px;
      border: 1px solid #888888;
      font-size: 14px;
      font-family: Arial, Helvetica, sans-serif;
    }

    textarea {
      height: 110px;
      resize: vertical;
    }

    input[type="submit"] {
      width: 100%;
      margin-top: 10px;
      padding: 12px 20px;
      background-color: #E033FF;
      color: #ffffff;
      border: 1px solid #111827;
      box-shadow: 2px 3px 6px rgba(0, 0, 0, 0.25);
      cursor: pointer;
      font-size: 18px;
      font-weight: bold;
    }

    input[type="submit"]:hover {
      background-color: #c01ee0;
    }

    #status-msg {
      display: none;
      margin-top: 14px;
      padding: 10px 12px;
      background-color: #ffffff;
      border-left: 4px solid #E033FF;
      font-weight: bold;
      color: #111827;
    }

    @media screen and (max-width: 760px) {
      h1 {
        font-size: 36pt;
        line-height: 1.05;
      }
    }

    .site-footer {
      max-width: 1024px;
      margin: 32px auto 0;
      padding: 16px 20px;
      background: #111827;
      color: #e5e7eb;
      text-align: center;
      border: 2px solid #E033FF;
      font-family: Arial, Helvetica, sans-serif;
      font-size: 13px;
    }
  </style>
</head>

<body>
  <nav class="top-nav-boxes" aria-label="Page Navigation">
    <a href="index.html" class="nav-box">Homepage</a>
    <a href="basic.html" class="nav-box">Basic Info</a>
    <a href="video.html" class="nav-box">Intro Video</a>
    <a href="form.html" class="nav-box active">Form Fillout</a>
    <a href="responsive.html" class="nav-box">Responsive</a>
    <a href="grid.html" class="nav-box">Grid Layout</a>
    <a href="animation.html" class="nav-box">Animation</a>
  </nav>

  <h1>Contact Me</h1>
  <p class="intro-text">Send a message about Urban City Living or web and design work.</p>

  <form id="contactForm" onsubmit="submitForm(event)">
    <fieldset>
      <legend>Contact Information</legend>
      <label for="fname">First name:</label>
      <input type="text" id="fname" name="fname" required>
      <label for="lname">Last name:</label>
      <input type="text" id="lname" name="lname" required>
      <label for="email">Email:</label>
      <input type="email" id="email" name="email" required>
    </fieldset>
    <fieldset>
      <legend>Operating System (choose one)</legend>
      <div class="option-block">
        <input name="os" type="radio" id="mac" value="Mac OS">
        <label for="mac" class="vertical">Mac OS</label>
      </div>
      <div class="option-block">
        <input name="os" type="radio" id="windows" value="Windows">
        <label for="windows" class="vertical">Windows</label>
      </div>
      <div class="option-block">
        <input name="os" type="radio" id="unix" value="UNIX">
        <label for="unix" class="vertical">UNIX</label>
      </div>
    </fieldset>
    <fieldset>
      <legend>Services Desired (check all that apply)</legend>
      <div class="option-block">
        <input type="checkbox" id="checkall" onclick="toggleAll(this)">
        <label for="checkall" class="vertical">Assistant (Select All)</label>
      </div>
      <div class="option-block">
        <input type="checkbox" class="service" id="design" value="Design">
        <label for="design" class="vertical">Design</label>
      </div>
      <div class="option-block">
        <input type="checkbox" class="service" id="uxui" value="UX/UI">
        <label for="uxui" class="vertical">UX/UI</label>
      </div>
      <div class="option-block">
        <input type="checkbox" class="service" id="consulting" value="Consulting">
        <label for="consulting" class="vertical">Consulting</label>
      </div>
    </fieldset>
    <fieldset>
      <legend>Timeframe</legend>
      <select id="timeframe" name="timeframe">
        <option>ASAP</option>
        <option>1–2 weeks</option>
        <option>1 month</option>
        <option>Flexible</option>
      </select>
    </fieldset>
    <fieldset>
      <legend>Comments</legend>
      <textarea id="comments" name="comments" placeholder="Write your message here..."></textarea>
    </fieldset>
    <input type="submit" value="Send Message">
    <div id="status-msg">Thank you! Your message has been submitted.</div>
  </form>

  <footer class="site-footer">
    &copy; 2026 Gavin Kruegel | Urban City Living
  </footer>

  <script>
    function toggleAll(source) {
      const boxes = document.querySelectorAll('.service');
      boxes.forEach(box => box.checked = source.checked);
    }

    function submitForm(e) {
      e.preventDefault();
      document.getElementById('status-msg').style.display = 'block';
    }
  </script>
</body>
</html>
