index.html
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Live</title>
<style>
body{font-family:Arial;background:#f0f2f5;margin:0}
header{background:#1877f2;color:#fff;padding:15px;text-align:center}
.container{max-width:600px;margin:20px auto;background:#fff;padding:15px;border-radius:8px}
input,textarea,button{width:100%;padding:10px;margin:5px 0}
button{background:#1877f2;color:#fff;border:0}
.post{background:#f9f9f9;padding:10px;margin:10px 0;border-radius:5px}
</style>
</head>
<body>

<header>Live</header>

<div class="container" id="login">
<input id="user" placeholder="اسمك">
<button onclick="login()">دخول</button>
</div>

<div class="container" id="main" style="display:none">
<textarea id="text" placeholder="اكتب منشور"></textarea>
<button onclick="post()">نشر</button>
<div id="posts"></div>
</div>

<script>
let u=localStorage.getItem("u");
if(u)show();
function login(){u=document.getElementById("user").value;localStorage.setItem("u",u);show();}
function show(){document.getElementById("login").style.display="none";document.getElementById("main").style.display="block";load();}
function post(){let p=JSON.parse(localStorage.getItem("p")||"[]");p.unshift({u,text:document.getElementById("text").value});localStorage.setItem("p",JSON.stringify(p));load();}
function load(){let p=JSON.parse(localStorage.getItem("p")||"[]");posts.innerHTML="";p.forEach(x=>posts.innerHTML+=`<div class=post><b>${x.u}</b><br>${x.text}</div>`);}
</script>

</body>
</html>
