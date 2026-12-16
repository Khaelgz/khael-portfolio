<script>
  import { onMount } from 'svelte';
  import { fade } from 'svelte/transition';

  let visible = $state(true);
  let progreso = $state(0);

  const lineas = [
    { desde: 0, texto: '> iniciando portafolio...' },
    { desde: 25, texto: '> cargando svelte + tailwind...' },
    { desde: 55, texto: '> conectando con panamá...' },
    { desde: 85, texto: '> listo.' }
  ];

  let lineasVisibles = $derived(lineas.filter((l) => progreso >= l.desde));

  onMount(() => {
    const menosMovimiento = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    let cierre;

    const intervalo = setInterval(() => {
      progreso = Math.min(100, progreso + Math.floor(Math.random() * 6) + 2);

      if (progreso >= 100) {
        clearInterval(intervalo);
        cierre = setTimeout(() => (visible = false), 500);
      }
    }, menosMovimiento ? 10 : 70);

    return () => {
      clearInterval(intervalo);
      clearTimeout(cierre);
    };
  });

  // Mientras se ve el opener, la página de atrás no se puede desplazar
  $effect(() => {
    document.body.style.overflow = visible ? 'hidden' : '';
  });
</script>

{#if visible}
  <div
    out:fade={{ duration: 600 }}
    class="fixed inset-0 z-50 grid place-items-center bg-noche p-6 font-pixel text-verde"
    role="status"
    aria-live="polite"
  >
    <div class="w-full max-w-xl">
      <ul class="min-h-36 space-y-4 text-[0.7rem] leading-relaxed">
        {#each lineasVisibles as linea}
          <li>{linea.texto}</li>
        {/each}
      </ul>

      <p class="mt-8 text-sm">
        LOADING... {progreso}%<span class="cursor">_</span>
      </p>

      <div class="mt-3 border-2 border-verde p-1">
        <div class="barra-carga h-6" style:width="{progreso}%"></div>
      </div>
    </div>
  </div>
{/if}