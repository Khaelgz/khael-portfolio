<script>
  import Caja from '#lib/components/Caja.svelte';

  const proyectos = [
    {
      nombre: 'Mi portafolio',
      descripcion: 'Este sitio, hecho con SvelteKit y Tailwind CSS y publicado en Vercel.',
      enlace: 'https://github.com/Khaelgz/khael-portfolio'
    }
  ];
</script>

<svelte:head>
  <title>Proyectos | Khael</title>
</svelte:head>

<main class="mx-auto max-w-5xl space-y-8 px-6 py-12 pb-20">
  <a href="/" class="boton-brillo boton-chico">◀ Inicio</a>

  <Caja titulo="Proyectos">
    <ul class="space-y-6">
      {#each proyectos as proyecto}
        <li class="flex flex-wrap items-center justify-between gap-4">
          <div>
            <h3 class="font-pixel text-sm">{proyecto.nombre}</h3>
            <p class="mt-2 max-w-lg">{proyecto.descripcion}</p>
          </div>
          <a href={proyecto.enlace} class="boton-brillo boton-chico">Ver código</a>
        </li>
      {/each}
    </ul>
  </Caja>
</main>