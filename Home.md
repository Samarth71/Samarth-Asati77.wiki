<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Autonomous System</title>
  <style>
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f9fafc;
      color: #333;
      line-height: 1.6;
    }
    header {
      background: linear-gradient(135deg, #88d498, #1e3d59);
      color: #fff;
      padding: 50px 20px;
      text-align: center;
      animation: fadeIn 2s ease-in;
    }
    header h1 {
      margin: 0;
      font-size: 2.8em;
    }
    nav {
      background: #16324f;
      padding: 12px;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 1000;
    }
    nav a {
      color: #fff;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
    }
    nav a:hover {
      color: #88d498;
    }
    .container {
      max-width: 1100px;
      margin: auto;
      padding: 20px;
    }
    section {
      margin-bottom: 50px;
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    h2 {
      color: #1e3d59;
      border-bottom: 2px solid #88d498;
      padding-bottom: 5px;
    }
    .image-box {
      text-align: center;
      margin: 20px 0;
    }
    .image-box img {
      max-width: 100%;
      border-radius: 8px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
      transition: transform 0.3s;
    }
    .image-box img:hover {
      transform: scale(1.03);
    }
    footer {
      background: #1e3d59;
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }
    .btn {
      display: inline-block;
      padding: 10px 20px;
      background: #ff6e40;
      color: #fff;
      border-radius: 5px;
      cursor: pointer;
      transition: 0.3s;
      margin-top: 10px;
    }
    .btn:hover {
      background: #ff3d00;
    }
    .timeline {
      display: flex;
      overflow-x: auto;
      padding: 10px;
      background: #eee;
      border-radius: 8px;
    }
    .timeline div {
      min-width: 220px;
      margin: 10px;
      padding: 15px;
      background: #fff;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
      text-align: center;
    }
    .cite {
      font-size: 0.9em;
      color: #555;
      margin-top: 10px;
      font-style: italic;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
  <header>
    <h1>Hello Guys 👋</h1>
    <p>This is your <strong>Samarth 🌿</strong></p>
    <p style="font-style:italic; color:#c2f970;">
      Calmly exploring <strong>technology</strong> with a natural vibe
    </p>
  </header>

  <nav>
    <a href="#intro">Introduction</a>
    <a href="#components">Components</a>
    <a href="#applications">Applications</a>
    <a href="#history">History</a>
    <a href="#cases">Case Studies</a>
    <a href="#ethics">Ethics & Regulation</a>
    <a href="#timeline">Timeline</a>
    <a href="#future">Future</a>
  </nav>

  <div class="container">
    <section id="intro">
      <h2>Introduction</h2>
      <p>
        An <strong>autonomous system</strong> is a <em>self-governing entity</em> that can make decisions 
        and perform tasks without human intervention. Examples include <strong>autonomous vehicles</strong>, 
        drones, and robotic systems.
      </p>
      <div class="image-box">
        <img src="https://images.unsplash.com/photo-1502877338535-766e1452684a?auto=format&fit=crop&w=1000&q=80" alt="Autonomous Car">
      </div>
      <p class="cite">Source: Unsplash</p>
    </section>

    <section id="components">
      <h2>Key Components</h2>
      <ul>
        <li><strong>Sensors:</strong> Cameras, LiDAR, radar for environment perception.</li>
        <li><strong>Processing Unit:</strong> AI algorithms for decision-making.</li>
        <li><strong>Actuators:</strong> Motors and mechanical parts to execute actions.</li>
        <li><strong>Communication:</strong> Systems to interact with other devices/networks.</li>
      </ul>
      <p class="cite">Source: IEEE Robotics Overview</p>
    </section>

    <section id="applications">
      <h2>Applications</h2>
      <p><em>Autonomous systems</em> are used in various fields:</p>
      <ol>
        <li><strong>Self-driving cars 🚗</strong></li>
        <li><strong>Drones ✈️</strong> for delivery and surveillance</li>
        <li><strong>Industrial robots 🤖</strong></li>
        <li><strong>Healthcare assistance 🏥</strong></li>
      </ol>
      <p class="cite">Source: World Economic Forum</p>
    </section>

    <section id="history">
      <h2>History</h2>
      <p>
        The concept of <strong>autonomy</strong> in machines dates back to early robotics in the 20th century. 
        In the <em>1980s</em>, universities began experimenting with autonomous vehicles. 
        Today, <strong>AI-driven systems</strong> are widely researched and deployed.
      </p>
      <p class="cite">Source: IEEE Robotics History</p>
    </section>

    <section id="cases">
      <h2>Case Studies</h2>
      <ul>
        <li><strong>Tesla Autopilot:</strong> Semi-autonomous driving system in consumer cars.</li>
        <li><strong>Amazon Prime Air:</strong> Drone delivery service under testing.</li>
        <li><strong>NASA Mars Rovers:</strong> Autonomous exploration on another planet.</li>
      </ul>
      <p class="cite">Sources: Tesla, Amazon, NASA</p>
    </section>

    <section id="ethics">
      <h2>Ethics & Regulation</h2>
      <p>
        <strong>Autonomous systems</strong> raise questions about <em>accountability</em>, <em>safety</em>, and <em>privacy</em>. 
        Governments worldwide are drafting regulations to ensure safe deployment. 
        Ethical debates include responsibility in accidents and data usage.
      </p>
      <p class="cite">Source: World Economic Forum</p>
    </section>

    <section id="timeline">
      <h2>Timeline of Milestones</h2>
      <div class="timeline">
        <div><strong>1980s</strong><br>First autonomous car experiments</div>
        <div><strong>1997</strong><br>NASA’s Sojourner rover on Mars</div>
        <div><strong>2010s</strong><br>Rise of self-driving car prototypes</div>
        <div><strong>2020s</strong><br>Commercial drone deliveries begin</div>
      </div>
      <p class="cite">Source: NASA, IEEE</p>
    </section>

    <section id="future">
      <h2>The Future</h2>
      <p>
        The future of <strong>autonomous systems</strong> promises smarter cities, safer transportation, 

