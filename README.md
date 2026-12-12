<ARABIAN TRADING>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="theme-color" content="#080b10">

<title>ARABIAN FOREX BOT PREDICTOR</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
}

html{
width:100%;
overflow-x:hidden;
}

body{
width:100%;
min-height:100vh;
overflow-x:hidden;
background:#080b10;
color:white;
font-family:Arial,sans-serif;
}

header{
width:100%;
padding:20px 12px;
text-align:center;
background:#111820;
border-bottom:2px solid #c9a544;
}

.logo{
color:#e5c15a;
font-size:clamp(17px,5vw,25px);
font-weight:bold;
}

.subtitle{
color:#aaa;
font-size:10px;
margin-top:8px;
letter-spacing:1.5px;
}

.container{
width:100%;
max-width:650px;
margin:auto;
padding:14px;
}

.card{
width:100%;
background:#111820;
border:1px solid #29333e;
border-radius:13px;
padding:17px;
margin-bottom:15px;
overflow:hidden;
}

h2{
color:#e5c15a;
font-size:19px;
margin-bottom:16px;
}

input,select{
display:block;
width:100%;
min-width:0;
padding:14px;
margin:9px 0;
background:#080d13;
border:1px solid #34414d;
border-radius:8px;
color:white;
font-size:14px;
outline:none;
}

button{
display:block;
width:100%;
min-height:46px;
padding:12px;
border:none;
border-radius:8px;
background:#d5ad45;
color:#111;
font-size:14px;
font-weight:bold;
cursor:pointer;
margin-top:10px;
}

a{
color:#e5c15a;
text-decoration:none;
}

.hidden{
display:none!important;
}

.small{
color:#aaa;
font-size:12px;
text-align:center;
margin-top:15px;
line-height:1.6;
}

.badge{
display:inline-block;
padding:7px 12px;
background:#263c2e;
color:#69e69b;
border-radius:20px;
font-size:11px;
margin:10px 0;
}

.stats{
display:grid;
grid-template-columns:repeat(2,minmax(0,1fr));
gap:10px;
}

.stat{
min-width:0;
background:#18212a;
padding:14px 10px;
border-radius:9px;
}

.stat p{
color:#aaa;
font-size:11px;
margin-bottom:8px;
}

.stat h3{
color:#e5c15a;
font-size:15px;
overflow-wrap:anywhere;
}

.menu{
display:grid;
grid-template-columns:repeat(2,minmax(0,1fr));
gap:8px;
margin-bottom:15px;
}

.menu button{
margin:0;
font-size:13px;
}

.package{
width:100%;
background:#151a20;
border:1px solid #66552c;
border-radius:11px;
padding:16px;
margin:12px 0;
}

.package h3{
color:#e5c15a;
font-size:16px;
margin-bottom:10px;
}

.price{
font-size:clamp(21px,6vw,26px);
font-weight:bold;
margin-bottom:8px;
overflow-wrap:anywhere;
}

.package p{
color:#aaa;
font-size:12px;
}

.currency{
display:flex;
justify-content:space-between;
align-items:center;
gap:10px;
padding:13px;
background:#18212a;
border-radius:8px;
margin:8px 0;
font-size:13px;
}

.signal{
width:100%;
text-align:center;
padding:20px 10px;
background:#18212a;
border-radius:10px;
margin-top:15px;
}

.signal h1{
color:#e5c15a;
font-size:30px;
margin:15px 0;
}

footer{
width:100%;
text-align:center;
padding:25px 12px;
color:#888;
border-top:1px solid #333;
font-size:12px;
overflow-wrap:anywhere;
}

footer h3{
color:#e5c15a;
font-size:17px;
margin-bottom:12px;
}

.whatsapp{
display:block;
width:100%;
max-width:280px;
margin:15px auto;
padding:14px 10px;
background:#1ca75b;
color:white;
border-radius:8px;
font-weight:bold;
}

@media(max-width:360px){

.container{
padding:10px;
}

.card{
padding:13px;
}

h2{
font-size:17px;
}

.menu button{
font-size:12px;
padding:11px 5px;
}

}

</style>
</head>

<body>

<header>
<div class="logo">👑 ARABIAN FOREX</div>
<div class="subtitle">
BOT PREDICTOR • PREMIUM PLATFORM
</div>
</header>

<div class="container">

<!-- REGISTER -->

<div id="register" class="card">

<h2>CREATE ACCOUNT</h2>

<input id="name" placeholder="Full Name">

<input id="email" type="email" placeholder="Email Address">

<input id="phone" type="tel" placeholder="Phone Number">

<input id="password" type="password" placeholder="Create Password">

<button onclick="registerUser()">CREATE ACCOUNT</button>

<p class="small">
Already have an account?
<a href="#" onclick="showLogin()">Login Here</a>
</p>

</div>

<!-- LOGIN -->

<div id="login" class="card hidden">

<h2>WELCOME BACK</h2>

<input id="loginEmail" placeholder="Email or Phone">

<input id="loginPassword" type="password" placeholder="Password">

<button onclick="loginUser()">LOGIN NOW</button>

<p class="small">
Don't have an account?
<a href="#" onclick="showRegister()">Register Here</a>
</p>

</div>

<!-- DASHBOARD -->

<div id="dashboard" class="hidden">

<div class="card">

<h2>WELCOME TO ARABIAN 👑</h2>

<div class="badge">PREMIUM PLATFORM</div>

<p id="welcome"></p>

</div>

<div class="menu">

<button onclick="section('home')">🏠 Dashboard</button>

<button onclick="section('signals')">📊 Signals</button>

<button onclick="section('packages')">👑 Packages</button>

<button onclick="section('profile')">👤 Profile</button>

<button onclick="logout()">🚪 Logout</button>

</div>

<!-- HOME -->

<div id="home">

<div class="card">

<h2>ACCOUNT OVERVIEW</h2>

<div class="stats">

<div class="stat">
<p>ACCOUNT STATUS</p>
<h3>ACTIVE</h3>
</div>

<div class="stat">
<p>MEMBERSHIP</p>
<h3 id="membership">FREE</h3>
</div>

</div>

</div>

<div class="card">

<h2>AVAILABLE CURRENCY PAIRS</h2>

<div class="currency">
<span>EUR/USD</span>
<span>FOREX</span>
</div>

<div class="currency">
<span>GBP/USD</span>
<span>FOREX</span>
</div>

<div class="currency">
<span>USD/JPY</span>
<span>FOREX</span>
</div>

<div class="currency">
<span>XAU/USD</span>
<span>GOLD</span>
</div>

<div class="currency">
<span>GBP/JPY</span>
<span>FOREX</span>
</div>

</div>

<div class="card">

<h2>ABOUT ARABIAN</h2>

<p style="color:#aaa;line-height:1.8;font-size:13px">
Welcome to ARABIAN FOREX BOT PREDICTOR.
Explore the dashboard, view demo signals and
choose your preferred subscription package.
</p>

</div>

</div>

<!-- SIGNALS -->

<div id="signals" class="hidden">

<div class="card">

<h2>FOREX SIGNAL CENTER</h2>

<select id="pair">
<option>EUR/USD</option>
<option>GBP/USD</option>
<option>USD/JPY</option>
<option>XAU/USD</option>
<option>GBP/JPY</option>
</select>

<button onclick="generateSignal()">
GENERATE DEMO SIGNAL
</button>

<div class="signal">

<p>DEMO SIGNAL</p>

<h1 id="signalResult">---</h1>

<p id="signalPair">Select Currency Pair</p>

<p id="signalNote" style="color:#aaa;font-size:12px;margin-top:12px">
Demo interface only.
</p>

</div>

</div>

<div class="card">

<h2>IMPORTANT NOTICE</h2>

<p style="color:#aaa;line-height:1.8;font-size:13px">
Signals are for demonstration only.
They are not live market predictions.
Forex trading involves financial risk.
</p>

</div>

</div>

<!-- PACKAGES -->

<div id="packages" class="hidden">

<div class="card">

<h2>👑 PREMIUM PACKAGES</h2>

<div class="package">

<h3>MONTHLY SUBSCRIPTION</h3>

<div class="price">TSh 39,999</div>

<p>30 Days Membership</p>

<button onclick="choosePackage('Monthly','39,999')">
SELECT PACKAGE
</button>

</div>

<div class="package">

<h3>3 MONTHS SUBSCRIPTION</h3>

<div class="price">TSh 99,999</div>

<p>90 Days Membership</p>

<button onclick="choosePackage('3 Months','99,999')">
SELECT PACKAGE
</button>

</div>

<div class="package">

<h3>1 YEAR SUBSCRIPTION</h3>

<div class="price">TSh 999,999</div>

<p>365 Days Membership</p>

<button onclick="choosePackage('1 Year','999,999')">
SELECT PACKAGE
</button>

</div>

<div class="package">

<h3>💎 LIFETIME MEMBERSHIP</h3>

<div class="price">TSh 4,999,999</div>

<p>Lifetime Access</p>

<button onclick="choosePackage('Lifetime','4,999,999')">
SELECT PACKAGE
</button>

</div>

</div>

</div>

<!-- PROFILE -->

<div id="profile" class="hidden">

<div class="card">

<h2>MY PROFILE</h2>

<p id="profileName"></p>
<br>

<p id="profileEmail"></p>
<br>

<p id="profilePhone"></p>
<br>

<p id="profilePackage"></p>

</div>

</div>

</div>

</div>

<footer>

<h3>👑 ARABIAN FOREX BOT PREDICTOR</h3>

<p>Premium Trading Experience</p>

<a class="whatsapp"
href="https://wa.me/255708699720"
target="_blank">
📲 SUPPORT FOR WHATSAPP
</a>

<p>© 2026 ARABIAN FOREX. All Rights Reserved.</p>

</footer>

<script>

let currentUser=null;

function showLogin(){

document.getElementById("register").classList.add("hidden");
document.getElementById("login").classList.remove("hidden");

}

function showRegister(){

document.getElementById("login").classList.add("hidden");
document.getElementById("register").classList.remove("hidden");

}

function registerUser(){

let name=document.getElementById("name").value.trim();
let email=document.getElementById("email").value.trim();
let phone=document.getElementById("phone").value.trim();
let password=document.getElementById("password").value;

if(!name||!email||!phone||!password){

alert("Please complete all fields!");
return;

}

if(!email.includes("@")){

alert("Enter a valid email!");
return;

}

if(password.length<6){

alert("Password must have at least 6 characters!");
return;

}

let users=JSON.parse(localStorage.getItem("arabianUsers")||"[]");

if(users.some(u=>u.email===email||u.phone===phone)){

alert("Account already exists!");
return;

}

let user={
name,
email,
phone,
password,
package:"FREE"
};

users.push(user);

localStorage.setItem("arabianUsers",JSON.stringify(users));

alert("Registration Successful!");

showLogin();

}

function loginUser(){

let identity=document.getElementById("loginEmail").value.trim();
let password=document.getElementById("loginPassword").value;

let users=JSON.parse(localStorage.getItem("arabianUsers")||"[]");

let user=users.find(u=>
(u.email===identity||u.phone===identity)&&u.password===password
);

if(!user){

alert("Invalid Login Details!");
return;

}

currentUser=user;

document.getElementById("login").classList.add("hidden");
document.getElementById("register").classList.add("hidden");
document.getElementById("dashboard").classList.remove("hidden");

updateDashboard();
section("home");

}

function updateDashboard(){

document.getElementById("welcome").innerText=
"Welcome, "+currentUser.name;

document.getElementById("membership").innerText=
currentUser.package;

document.getElementById("profileName").innerText=
"Name: "+currentUser.name;

document.getElementById("profileEmail").innerText=
"Email: "+currentUser.email;

document.getElementById("profilePhone").innerText=
"Phone: "+currentUser.phone;

document.getElementById("profilePackage").innerText=
"Membership: "+currentUser.package;

}

function section(id){

["home","signals","packages","profile"].forEach(s=>{

document.getElementById(s).classList.add("hidden");

});

document.getElementById(id).classList.remove("hidden");

window.scrollTo({top:0,behavior:"smooth"});

}

function generateSignal(){

let pair=document.getElementById("pair").value;

document.getElementById("signalResult").innerText="DEMO";

document.getElementById("signalPair").innerText=pair;

document.getElementById("signalNote").innerText=
"Demo only. No live market prediction.";

}

function choosePackage(name,price){

if(!currentUser)return;

let message=
"Hello ARABIAN FOREX SUPPORT. I want to purchase "+
name+" Subscription for TSh "+price+
". My account: "+currentUser.email;

window.open(
"https://wa.me/255XXXXXXXXX?text="+encodeURIComponent(message),
"_blank"
);

}

function logout(){

currentUser=null;

document.getElementById("dashboard").classList.add("hidden");
document.getElementById("login").classList.remove("hidden");

}

</script>

</body>
</html>
