<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Birthday Book</title>
<style>
  body {
    font-family: 'Arial', sans-serif;
    background: #ffe6f2;
    margin: 0;
    padding: 0;
    overflow-x: hidden;
  }

  .page {
    display: none;
    height: 100vh;
    width: 100vw;
    text-align: center;
    padding-top: 20vh;
    transition: all 0.5s ease;
  }

  .page.active {
    display: block;
  }

  h1 {
    font-size: 3em;
    color: #ff0066;
    margin-bottom: 20px;
  }

  p {
    font-size: 1.5em;
    color: #333;
  }

  button {
    margin-top: 30px;
    padding: 10px 20px;
    font-size: 1em;
    cursor: pointer;
    border: none;
    border-radius: 10px;
    background-color: #ff3399;
    color: white;
  }

  /* Floating hearts animation */
  .heart {
    position: absolute;
    width: 30px;
    height: 30px;
    background: red;
    transform: rotate(-45deg);
    animation: floatUp 4s linear infinite;
  }
  .heart::before,
  .heart::after {
    content: "";
    position: absolute;
    width: 30px;
    height: 30px;
    background: red;
    border-radius: 50%;
  }
  .heart::before { top: -15px; left: 0; }
  .heart::after { left: 15px; top: 0; }

  @keyframes floatUp {
    0% { transform: translateY(0) rotate(-45deg); opacity: 1; }
    100% { transform: translateY(-500px) rotate(-45deg); opacity: 0; }
  }
</style>
</head>
<body>

<!-- Cover Page -->
<div class="page active" id="page1">
  <h1>Happy Birthday, [Name]!</h1>
  <p>Click below to open your special birthday book</p>
  <button onclick="nextPage()">Open Book</button>
</div>

<!-- Memory/Fun Page -->
<div class="page" id="page2">
  <h1>Remember this?</h1>
  <p>All the fun times we shared! 🎉</p>
  <button onclick="nextPage()">Next</button>
</div>

<!-- Final Birthday Page -->
<div class="page" id="page3">
  <h1>Happy Birthday!! 🎈🎉</h1>
  <p>Wishing you an amazing day filled with love and joy!</p>
  <button onclick="revealSecret()">Click Heart for Surprise</button>
</div>

<script>
let currentPage = 1;

function nextPage() {
  document.getElementById(`page${currentPage}`).classList.remove('active');
  currentPage++;
  if(currentPage > 3) currentPage = 3;
  document.getElementById(`page${currentPage}`).classList.add('active');
}

// Function to add floating hearts
function revealSecret() {
  for(let i=0;i<30;i++){
    const heart = document.createElement('div');
    heart.classList.add('heart');
    heart.style.left = Math.random() * window.innerWidth + 'px';
    heart.style.animationDuration = (2 + Math.random() * 3) + 's';
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 4000);
  }
  alert("You're amazing! 💖");
}
</script>

</body>
</html>
