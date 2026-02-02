<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentine Surprise 💌</title>
<style>
  body {
    margin: 0;
    padding: 0;
    font-family: 'Arial', sans-serif;
    background-color: #a3c4f3; /* dark pastel blue */
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: 100vh;
    transition: background-color 0.5s;
    text-align: center;
  }

  h1 {
    color: #555; /* gray font */
    font-size: 2rem;
    margin-bottom: 50px;
  }

  .buttons {
    display: flex;
    gap: 20px;
  }

  button {
    padding: 15px 30px;
    border: none;
    border-radius: 10px;
    font-size: 1.2rem;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
  }

  #yesBtn {
    background-color: #2e8b57; /* darker green */
    color: white;
  }

  #noBtn {
    background-color: #800000; /* maroon */
    color: white;
  }

  .grow {
    animation: growAnim 0.3s forwards;
  }

  @keyframes growAnim {
    0% { transform: scale(1); }
    50% { transform: scale(1.2); }
    100% { transform: scale(1.2); }
  }

  /* Final letter without texture */
  #letter {
    display: none;
    max-width: 600px;
    background: #f7e1b5; /* old paper yellowish-brown */
    padding: 25px 30px;
    border-radius: 15px;
    box-shadow: 0 0 20px rgba(0,0,0,0.3);
    margin-top: 30px;
    line-height: 1.6;
    text-align: left;
    font-size: 1rem;
    font-family: 'Georgia', serif;
    color: #4b3621;
    position: relative;
    white-space: pre-line;
  }

  #envelope {
    width: 120px;
    height: 70px;
    margin-top: 30px;
    cursor: pointer;
    background: #f5e6c4;
    border: 2px solid #d3c1a1;
    border-radius: 5px;
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Georgia', serif;
    font-weight: bold;
    color: #4b3621;
    font-size: 0.9rem;
    text-align: center;
    overflow: hidden; /* ensures text doesn't get cut */
  }

  #envelope::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 0; 
    height: 0; 
    border-left: 60px solid transparent;
    border-right: 60px solid transparent;
    border-bottom: 35px solid #f5e6c4;
  }

  #envelope span {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    pointer-events: none;
  }

</style>
</head>
<body>

<h1>will you pwease be my valentine's? 🥺🥺🥺</h1>

<div class="buttons">
  <button id="yesBtn">yes🩵</button>
  <button id="noBtn">no💔</button>
</div>

<div id="letter">
yayyy, you agreed to be my valentine!! (definitely not forced 😌)

you really do bring something special wherever you go. the way you talk, the way you think, and even the smallest things you do have a way of standing out in the best way. conversations with you, whether they’re silly, deep, or completely random, always feel easy and genuine, and that’s something not everyone can give.

you have this quiet ability to make moments feel lighter and more comfortable just by being yourself. there’s something about your presence that feels natural and rare, and it’s hard not to appreciate that. the way you express yourself, your humor, and your perspective all come together in a way that makes you uniquely you.

i know there are moments when you pull back a little, when things get overwhelming or when closeness feels like too much—and i want you to know that i see that, and i understand it more than you think. there’s no pressure, no rushing, no expectations you have to meet. i’m not here just for the easy moments; i’m here even when you need space, silence, or time to breathe.

no matter what, i’m not giving up on you. i choose you in the quiet moments, the confusing ones, and everything in between. i’m staying—patiently, willingly, and genuinely.

you truly are extraordinary, athena. yesterday, today, tomorrow, always, and in all ways. 

happy valentine’s day!! 😂😂
</div>

<div id="envelope" title="Open letter"><span>press ts bro</span></div>

<script>
  const yesBtn = document.getElementById('yesBtn');
  const noBtn = document.getElementById('noBtn');
  const h1 = document.querySelector('h1');
  const envelope = document.getElementById('envelope');
  const letter = document.getElementById('letter');

  let noPressCount = 0;
  const noMessages = [
    "pretty please? 🥺",
    "you sure? 💔",
    "one more chance please? 🥹",
    "no no break my heart😟",
    "what about a maybe? 😁",
    "pweaseeee just say yes🥹"
  ];

  yesBtn.addEventListener('click', () => {
    h1.textContent = "yayyyy!!!! 😁😁🩵🩵🥳";
    document.querySelector('.buttons').style.display = 'none';
    envelope.style.display = 'flex';
  });

  noBtn.addEventListener('click', () => {
    if (noPressCount < noMessages.length) {
      noBtn.textContent = noMessages[noPressCount];

      yesBtn.style.transition = "transform 0.3s ease";
      let newScale = 1 + 0.2 * (noPressCount + 1);
      yesBtn.style.transform = `scale(${newScale})`;

      noBtn.style.transform = `scale(${1 - 0.1*(noPressCount+1)})`;

      if (noPressCount === noMessages.length - 1) {
        noBtn.style.transition = "opacity 0.5s, transform 0.5s";
        noBtn.style.opacity = 0;
        setTimeout(() => noBtn.style.display = 'none', 500);
      }

      noPressCount++;
    }
  });

  envelope.addEventListener('click', () => {
    letter.style.display = 'block';
    envelope.style.display = 'none';
  });

  envelope.style.display = 'none';
</script>

</body>
</html>
