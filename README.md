<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#a91634">
  <title>Digital Wellness &amp; Healthy Technology Habits</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      padding: 32px 20px;
      display: grid;
      place-items: center;
      color: #38252a;
      background:
        radial-gradient(ellipse at 12% 18%, #d93d58 0, transparent 30%),
        radial-gradient(ellipse at 92% 84%, #780e2a 0, transparent 34%),
        #a91634;
      font-family: Arial, Helvetica, sans-serif;
    }

    main {
      position: relative;
      width: min(100%, 760px);
      padding: clamp(32px, 7vw, 64px);
      overflow: hidden;
      border: 1px solid rgb(255 255 255 / 55%);
      border-radius: 28px;
      background: #fffaf5;
      box-shadow: 0 24px 70px rgb(65 4 22 / 32%);
    }

    .rose {
      position: absolute;
      top: 24px;
      right: 30px;
      font-size: 38px;
      opacity: 0.75;
    }

    .eyebrow {
      margin: 0 0 18px;
      color: #a91634;
      font-size: 0.76rem;
      font-weight: 700;
      letter-spacing: 0.16em;
      text-transform: uppercase;
    }

    h1 {
      max-width: 580px;
      margin: 0;
      color: #4a202d;
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(2.4rem, 7vw, 4.4rem);
      font-weight: 500;
      letter-spacing: -0.045em;
      line-height: 1.06;
    }

    h1 span {
      color: #b31f40;
    }

    .intro {
      max-width: 510px;
      margin: 20px 0 30px;
      color: #725b60;
      font-size: 1.05rem;
      line-height: 1.7;
    }

    .tips {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    .tip {
      padding: 17px 15px;
      border: 1px solid #f0dfe0;
      border-radius: 16px;
      background: #fff;
    }

    .tip strong {
      display: block;
      margin-bottom: 7px;
      color: #98213b;
      font-family: Georgia, "Times New Roman", serif;
      font-size: 1.08rem;
    }

    .tip p {
      margin: 0;
      color: #725b60;
      font-size: 0.88rem;
      line-height: 1.5;
    }

    .reminder {
      margin: 24px 0 0;
      color: #8d3347;
      font-size: 0.92rem;
      font-style: italic;
    }

    @media (max-width: 580px) {
      .rose {
        top: 18px;
        right: 20px;
        font-size: 30px;
      }

      .tips {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <main>
    <span class="rose" aria-hidden="true">🌹</span>
    <p class="eyebrow">A little more balance, every day</p>
    <h1>Digital wellness &amp; <span>healthy technology habits</span></h1>
    <p class="intro">
      Make room for the things that matter offline, too. Small, mindful
      choices can help technology work better for you.
    </p>

    <section class="tips" aria-label="Healthy technology habits">
      <article class="tip">
        <strong>Pause &amp; breathe</strong>
        <p>Take a screen break and give your eyes a moment to rest.</p>
      </article>
      <article class="tip">
        <strong>Be present</strong>
        <p>Put your phone aside during meals and meaningful moments.</p>
      </article>
      <article class="tip">
        <strong>Rest well</strong>
        <p>Try a calm, screen-free wind-down before bedtime.</p>
      </article>
    </section>

    <p class="reminder">You deserve a life that feels good on and off screen. ✿</p>
  </main>
</body>
</html>
