<script>
  import Caja from '#lib/components/Caja.svelte';

  const tecnologias = [
    { grupo: 'Lenguajes', items: ['HTML', 'CSS', 'JavaScript', 'Java', 'Python'] },
    { grupo: 'Frameworks y librerías', items: ['React', 'Vue', 'Svelte', 'Tailwind CSS'] },
    { grupo: 'Bases de datos', items: ['PostgreSQL', 'MySQL', 'SQLite'] },
    { grupo: 'Herramientas', items: ['Git y GitHub', 'Visual Studio Code'] }
  ];
</script>

<svelte:head>
  <title>Sobre mí | Khael</title>
</svelte:head>

<main class="mx-auto max-w-5xl space-y-8 px-6 py-12 pb-20">
  <a href="/" class="boton-brillo boton-chico">◀ Inicio</a>

  <Caja titulo="Sobre mí">
    <div class="grid gap-10 sm:grid-cols-2">
      <div class="space-y-4">
        <p>
          Estudio la licenciatura en comercio electrónico, y eso me da una mirada que
          une negocio y tecnología: no solo cómo se construye un sitio, sino para qué
          sirve y a quién le habla.
        </p>
        <p>
          Aprendo probando. He trabajado con distintos lenguajes, frameworks y bases de
          datos, y sigo sumando herramientas a medida que avanzo.
        </p>
      </div>

      <div class="space-y-5">
        {#each tecnologias as bloque}
          <div>
            <h3 class="font-pixel text-[0.7rem]">{bloque.grupo}</h3>
            <ul class="mt-3 flex flex-wrap gap-3">
              {#each bloque.items as item}
                <li class="etiqueta">{item}</li>
              {/each}
            </ul>
          </div>
        {/each}
      </div>
    </div>
  </Caja>
</main>