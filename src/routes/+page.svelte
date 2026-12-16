<script>
  import Caja from '#lib/components/Caja.svelte';

  const tecnologias = [
    { grupo: 'Lenguajes', items: ['HTML', 'CSS', 'JavaScript', 'Java', 'Python'] },
    { grupo: 'Frameworks y librerías', items: ['React', 'Vue', 'Svelte', 'Tailwind CSS'] },
    { grupo: 'Bases de datos', items: ['PostgreSQL', 'MySQL', 'SQLite'] },
    { grupo: 'Herramientas', items: ['Git y GitHub', 'Visual Studio Code'] }
  ];

  const proyectos = [
    {
      nombre: 'Mi portafolio',
      descripcion: 'Este sitio, hecho con SvelteKit y Tailwind CSS y publicado en Vercel.',
      enlace: 'https://github.com/Khaelgz/khael-portfolio'
    }
  ];

  const mensajes = [
    'Bienvenido a mi página',
    'Estudiante de comercio electrónico',
    'Desde Panamá',
    'Aprendiendo algo nuevo cada día'
  ];
  // Se duplica para que el bucle no tenga saltos
  const cinta = [...mensajes, ...mensajes];
</script>

<svelte:head>
  <title>Khael | Portafolio</title>
  <meta
    name="description"
    content="Khael, estudiante de comercio electrónico en Panamá que construye proyectos web con Svelte, React, Vue y Python."
  />
</svelte:head>

<!-- Cinta que se desplaza -->
<div class="overflow-hidden border-b-4 border-azul-oscuro bg-amarillo py-3" aria-hidden="true">
  <ul class="cinta flex w-max font-pixel text-xs">
    {#each cinta as mensaje}
      <li class="whitespace-nowrap px-6">★ {mensaje}</li>
    {/each}
  </ul>
</div>

<main class="mx-auto max-w-5xl space-y-12 px-6 pb-20">
  <!-- INICIO -->
  <section class="py-16">
    <h1 class="nombre font-pixel text-[3rem] leading-none text-amarillo sm:text-[8rem]">
      KHAEL
    </h1>
    <p class="mt-10 max-w-xl text-3xl text-white">
      19 años, de Panamá. Estudio comercio electrónico y construyo cosas para la web.
    </p>
    <a href="#proyectos" class="boton-brillo mt-8">Ver mis proyectos</a>
  </section>

  <!-- SOBRE MÍ -->
  <Caja titulo="Sobre mí" id="sobre-mi">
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

  <!-- PROYECTOS -->
  <Caja titulo="Proyectos" id="proyectos">
    <ul>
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

  <!-- CONTACTO -->
  <Caja titulo="Contacto" id="contacto">
    <p>¿Tienes una idea o quieres colaborar? Escríbeme.</p>
    <a
      href="mailto:khaelgonzalez07@gmail.com"
      class="mt-4 inline-block break-all font-pixel text-xs underline sm:text-sm"
    >
      khaelgonzalez07@gmail.com
    </a>
  </Caja>
</main>