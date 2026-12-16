<div class="fondo" aria-hidden="true">
  <div class="cielo"></div>
  <div class="sol"></div>
  <div class="suelo">
    <div class="rejilla"></div>
  </div>
</div>

<style>
  .fondo {
    position: fixed;
    inset: 0;
    z-index: -10;
    overflow: hidden;
    pointer-events: none;
    background: #12063a;
  }

  /* Cielo: ocupa el 60% de arriba */
  .cielo {
    position: absolute;
    inset: 0 0 40% 0;
    background: linear-gradient(#050d2e 0%, #1f2fa8 45%, #8a2be2 75%, #ff4fd8 100%);
  }

  /* Sol con rayas, medio escondido tras el horizonte */
  .sol {
    position: absolute;
    left: 50%;
    bottom: 40%;
    width: min(60vw, 420px);
    aspect-ratio: 1;
    border-radius: 50%;
    background: linear-gradient(#ffd21f 20%, #ff9a3c 55%, #ff4fd8 100%);
    transform: translate(-50%, 30%);
    box-shadow: 0 0 80px rgba(255, 79, 216, 0.6);
    /* mitad de arriba sólida, mitad de abajo con rayas */
    -webkit-mask-image: linear-gradient(#000, #000),
      repeating-linear-gradient(to bottom, #000 0 10px, transparent 10px 18px);
    mask-image: linear-gradient(#000, #000),
      repeating-linear-gradient(to bottom, #000 0 10px, transparent 10px 18px);
    -webkit-mask-size: 100% 50%, 100% 50%;
    mask-size: 100% 50%, 100% 50%;
    -webkit-mask-position: top, bottom;
    mask-position: top, bottom;
    -webkit-mask-repeat: no-repeat;
    mask-repeat: no-repeat;
    animation: latido 6s ease-in-out infinite;
  }

  /* Piso: ocupa el 40% de abajo */
  .suelo {
    position: absolute;
    inset: 60% 0 0 0;
    overflow: hidden;
    perspective: 300px;
    perspective-origin: 50% 0;
    background: linear-gradient(#2a0a6b, #12063a);
    border-top: 2px solid #25e8ff;
    box-shadow: 0 -6px 30px rgba(255, 79, 216, 0.7);
  }

  /* Neblina rosa en el horizonte */
  .suelo::after {
    content: '';
    position: absolute;
    inset: 0 0 auto 0;
    height: 35%;
    background: linear-gradient(rgba(255, 79, 216, 0.55), transparent);
  }

  .rejilla {
    position: absolute;
    left: -50%;
    bottom: 0;
    width: 200%;
    height: 400%;
    transform-origin: center bottom;
    transform: rotateX(60deg);
    background-image: linear-gradient(#25e8ff 2px, transparent 2px),
      linear-gradient(90deg, #25e8ff 2px, transparent 2px);
    background-size: 100px 100px;
    animation: avanzar 1.8s linear infinite;
  }

  @keyframes avanzar {
    to {
      background-position: 0 100px;
    }
  }

  @keyframes latido {
    50% {
      transform: translate(-50%, 30%) scale(1.04);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .rejilla,
    .sol {
      animation: none;
    }
  }
</style>