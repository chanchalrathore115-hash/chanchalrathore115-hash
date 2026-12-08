
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chanchal Rathore | Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', sans-serif;
            background: #0b0f19;
            color: #ffffff;
            line-height: 1.7;
            padding: 30px 15px;
        }

        .container {
            max-width: 900px;
            margin: auto;
        }

        header {
            text-align: center;
            padding: 55px 20px;
            background: linear-gradient(135deg, #151b2e, #202b45);
            border-radius: 18px;
            border: 1px solid #303b55;
            margin-bottom: 25px;
        }

        header h1 {
            font-size: 38px;
            color: #60a5fa;
            margin-bottom: 10px;
        }

        header h3 {
            color: #cbd5e1;
            font-weight: 500;
        }

        header p {
            color: #94a3b8;
            margin-top: 15px;
        }

        section {
            background: #121a2a;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border: 1px solid #26344d;
        }

        h2 {
            color: #60a5fa;
            margin-bottom: 15px;
            font-size: 23px;
        }

        ul {
            list-style: none;
        }

        li {
            padding: 7px 0;
            color: #d1d5db;
        }

        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        }

        .skill {
            background: #1e293b;
            color: #93c5fd;
            padding: 9px 17px;
            border-radius: 8px;
            border: 1px solid #334155;
            transition: 0.3s;
        }

        .skill:hover {
            background: #2563eb;
            color: white;
            transform: translateY(-4px);
        }

        .project {
            background: #1a263a;
            padding: 18px;
            border-radius: 10px;
            margin-bottom: 12px;
            border-left: 4px solid #60a5fa;
        }

        .project h3 {
            color: #e2e8f0;
            margin-bottom: 5px;
        }

        .project p {
            color: #94a3b8;
        }

        footer {
            text-align: center;
            color: #64748b;
            padding: 25px;
        }

        @media (max-width: 600px) {
            header h1 {
                font-size: 29px;
            }

            section {
                padding: 20px;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <!-- Header -->
    <header>
        <h1>Hi, I'm Chanchal Rathore 👋</h1>
        <h3>Aspiring Software Developer | BCA Student 💻</h3>
        <p>Welcome to my personal portfolio!</p>
    </header>

    <!-- About Me -->
    <section>
        <h2>👩‍💻 About Me</h2>
        <p>
            🎓 Pursuing Bachelor of Computer Applications (BCA).
        </p>
        <ul>
            <li>🌱 Currently learning Python and Pandas.</li>
            <li>💻 Exploring C, C++ and Web Development.</li>
            <li>📊 Interested in Data Science.</li>
            <li>🚀 Building projects and improving my coding skills.</li>
        </ul>
    </section>

    <!-- Technical Skills -->
    <section>
        <h2>🛠️ Technical Skills</h2>
        <div class="skills">
            <span class="skill">Python</span>
            <span class="skill">C</span>
            <span class="skill">C++</span>
            <span class="skill">Pandas</span>
            <span class="skill">NumPy</span>
            <span class="skill">HTML</span>
            <span class="skill">CSS (Basic)</span>
        </div>
    </section>

    <!-- Projects -->
    <section>
        <h2>📂 Projects</h2>

        <div class="project">
            <h3>🐍 Python Quiz Application</h3>
            <p>A Python-based quiz application to practice programming concepts. (In Progress)</p>
        </div>

        <div class="project">
            <h3>🧮 Simple Calculator</h3>
            <p>A basic calculator project built to practice programming fundamentals.</p>
        </div>
    </section>

    <!-- Goals -->
    <section>
        <h2>🎯 Goals</h2>
        <ul>
            <li>🚀 Build real-world projects.</li>
            <li>🧠 Improve problem-solving skills.</li>
            <li>💻 Become a skilled software developer.</li>
        </ul>
    </section>

    <!-- Footer -->
    <footer>
        <p>Thanks for visiting my profile! ⭐</p>
        <p>© 2026 Chanchal Rathore</p>
    </footer>

</div>

</body>
</html>
