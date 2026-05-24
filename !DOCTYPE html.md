<!DOCTYPE html>  
<html lang="it">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>BTS World Tour Bruxelles 2026</title>  
  
<style>  
body{  
    margin:0;  
    height:100vh;  
    overflow:hidden;  
    font-family:Arial, sans-serif;  
    background:url('background.jpg') center center/cover no-repeat;  
    display:flex;  
    justify-content:center;  
    align-items:center;  
}  
  
.overlay{  
    background:rgba(0,0,0,0.45);  
    padding:30px;  
    border-radius:25px;  
    text-align:center;  
    color:white;  
    backdrop-filter: blur(6px);  
    box-shadow:0 0 25px rgba(180,0,255,0.5);  
}  
  
h1{  
    font-size:3rem;  
    margin-bottom:10px;  
    color:#d9a7ff;  
    text-shadow:0 0 15px #b300ff;  
}  
  
h2{  
    margin-bottom:25px;  
    font-weight:normal;  
}  
  
.countdown{  
    display:flex;  
    gap:20px;  
    justify-content:center;  
    flex-wrap:wrap;  
}  
  
.time-box{  
    background:rgba(255,255,255,0.08);  
    padding:20px;  
    border-radius:20px;  
    min-width:120px;  
    box-shadow:0 0 15px rgba(255,255,255,0.1);  
}  
  
.number{  
    font-size:3rem;  
    font-weight:bold;  
    color:#fff;  
}  
  
.label{  
    font-size:1rem;  
    color:#d8b4ff;  
    margin-top:5px;  
}  
  
.footer{  
    margin-top:20px;  
    font-size:1.2rem;  
    color:#f1cfff;  
}  
</style>  
</head>  
  
<body>  
  
<div class="overlay">  
    <h1>BTS WORLD TOUR</h1>  
    <h2>Bruxelles • 1 Luglio 2026</h2>  
  
    <div class="countdown">  
        <div class="time-box">  
            <div id="days" class="number">0</div>  
            <div class="label">Giorni</div>  
        </div>  
  
        <div class="time-box">  
            <div id="hours" class="number">0</div>  
            <div class="label">Ore</div>  
        </div>  
  
        <div class="time-box">  
            <div id="minutes" class="number">0</div>  
            <div class="label">Minuti</div>  
        </div>  
  
        <div class="time-box">  
            <div id="seconds" class="number">0</div>  
            <div class="label">Secondi</div>  
        </div>  
    </div>  
  
    <div class="footer">  
        💜 See you in Brussels, ARMY 💜  
    </div>  
</div>  
  
<script>  
const countdownDate = new Date("July 1, 2026 19:00:00").getTime();  
  
const timer = setInterval(function(){  
  
    const now = new Date().getTime();  
    const distance = countdownDate - now;  
  
    const days = Math.floor(distance / (1000 * 60 * 60 * 24));  
    const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));  
    const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));  
    const seconds = Math.floor((distance % (1000 * 60)) / 1000);  
  
    document.getElementById("days").innerHTML = days;  
    document.getElementById("hours").innerHTML = hours;  
    document.getElementById("minutes").innerHTML = minutes;  
    document.getElementById("seconds").innerHTML = seconds;  
  
    if(distance < 0){  
        clearInterval(timer);  
        document.querySelector(".countdown").innerHTML = "💜 IT'S BTS TIME 💜";  
    }  
  
},1000);  
</script>  
  
</body>  
</html>  
