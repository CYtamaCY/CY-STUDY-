# CY-STUDY-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CY-STUDY</title>

<style>
body{
    font-family: Arial;
    background:#f2f4f8;
    margin:0;
    padding:20px;
    text-align:center;
}

header{
    background:#007BFF;
    color:white;
    padding:20px;
    border-radius:15px;
}

.container{
    max-width:900px;
    margin:auto;
}

.card{
    background:white;
    padding:20px;
    margin:15px 0;
    border-radius:15px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

input{
    width:100%;
    padding:10px;
    margin:6px 0;
    border-radius:8px;
    border:1px solid #ccc;
}

button{
    width:100%;
    padding:12px;
    border:none;
    border-radius:10px;
    background:#007BFF;
    color:white;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    background:#0056b3;
}

.subjects p{
    padding:5px;
    border-bottom:1px solid #eee;
}
</style>

</head>

<body>

<div class="container">

<header>
<h1>📚 CY-STUDY</h1>
<p>Study Together Platform</p>
</header>

<!-- Login -->
<div class="card">
<h2>Student Login</h2>
<input placeholder="Username">
<input type="password" placeholder="Password">
<button>Login</button>
</div>

<!-- Subjects -->
<div class="card subjects">
<h2>Subjects (Grades 10-12)</h2>
<p>📐 Mathematics</p>
<p>⚡ Physics</p>
<p>🧪 Chemistry</p>
<p>➕ Additional Mathematics</p>
<p>📖 Religious Education 2044</p>
<p>🗣️ English</p>
</div>

<!-- Study Tools -->
<div class="card">
<h2>📝 Study Tools</h2>
<p>Upload notes</p>
<p>Share past papers</p>
<p>Revision planner</p>
<p>Formula & definition bank</p>
<button>Upload Study Material</button>
</div>

<!-- AI Assistant -->
<div class="card">
<h2>🤖 AI Study Assistant</h2>
<p>Ask study questions below</p>

<input placeholder="Type your question">

<button>Ask AI</button>
</div>

<!-- Test Generator -->
<div class="card">
<h2>🧪 Exam Test Generator</h2>

<input placeholder="Grade (10,11,12)">
<input placeholder="Subject">
<input placeholder="Topic">

<button>Generate Practice Test</button>

<p style="font-size:12px;color:gray">
Practice questions only — not real exam papers.
</p>
</div>

</div>

</body>
</html>
