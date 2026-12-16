<div class="crt" aria-hidden="true">
  <div class="lineas"></div>
  <div class="barrido"></div>
  <div class="banda"></div>
  <div class="ruido"></div>
  <div class="brillo"></div>
  <div class="vineta"></div>
</div>

<style>
  .crt {
    position: fixed;
    inset: 0;
    z-index: 100;
    pointer-events: none;
    overflow: hidden;
  }

  .crt > div {
    position: absolute;
    inset: 0;
  }

  /* Líneas finas horizontales, como los píxeles de un tubo */
  .lineas {
    background: repeating-linear-gradient(
      to bottom,
      rgba(0, 0, 0, 0.2) 0 1px,
      transparent 1px 3px
    );
  }

  /* Barra de luz que baja despacio */
  .barrido {
    inset: 0 0 auto 0;
    height: 140px;
    background: linear-gradient(
      to bottom,
      transparent,
      rgba(255, 255, 255, 0.12) 50%,
      transparent
    );
    animation: barrido 5s linear infinite;
  }

  /* Estática */
  .ruido {
    opacity: 0.09;
    background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='200' height='200'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/></filter><rect width='100%25' height='100%25' filter='url(%23n)'/></svg>");
    animation: ruido 0.5s steps(5) infinite;
  }

  /* Parpadeo leve de brillo */
  .brillo {
    background: rgba(255, 255, 255, 0.04);
    animation: parpadeo 0.18s steps(2) infinite;
  }

  /* Bordes oscuros y pantalla combada */
  .vineta {
    background: radial-gradient(ellipse at center, transparent 55%, rgba(0, 0, 0, 0.55) 100%);
    box-shadow: inset 0 0 120px rgba(0, 0, 0, 0.6);
  }

  @keyframes barrido {
    from {
      transform: translateY(-160px);
    }
    to {
      transform: translateY(100vh);
    }
  }

  @keyframes ruido {
    0% {
      background-position: 0 0;
    }
    25% {
      background-position: -60px 40px;
    }
    50% {
      background-position: 80px -30px;
    }
    75% {
      background-position: -40px -70px;
    }
    100% {
      background-position: 20px 60px;
    }
  }

  @keyframes parpadeo {
    0% {
      opacity: 0.2;
    }
    100% {
      opacity: 1;
    }
  }

    /* Línea de interferencia que salta de lugar */
  .banda {
    inset: auto 0 auto 0;
    height: 6px;
    background: rgba(255, 255, 255, 0.18);
    box-shadow:
      0 0 10px rgba(37, 232, 255, 0.5),
      0 0 10px rgba(255, 79, 216, 0.5);
    animation: banda 3s steps(1) infinite;
  }

  @keyframes banda {
    0% {
      top: 10%;
    }
    20% {
      top: 70%;
    }
    40% {
      top: 35%;
    }
    60% {
      top: 90%;
    }
    80% {
      top: 20%;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .barrido,
    .banda,
    .ruido,
    .brillo {
      animation: none;
    }
    .barrido,
    .banda {
      display: none;
    }
  }
</style>