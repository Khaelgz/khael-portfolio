<script>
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
</script>
<svelte:head>
  <title>Khael | Portafolio</title>
  <meta
    name="description"
    content="Khael, estudiante de comercio electrónico en Panamá que construye proyectos web con Svelte, React, Vue y Python."
  />
</svelte:head>

<main class="mx-auto max-w-4xl px-6">
  <section class="py-20">
    <h1 class="text-7xl font-bold text-blue-600 sm:text-8xl">Khael</h1>
    <p class="mt-6 max-w-xl text-xl text-gray-700">
      Tengo 19 años, vivo en Panamá y estudio comercio electrónico. Me gusta
      construir cosas para la web y probar tecnologías nuevas.
    </p>
    <a
      href="#proyectos"
      class="mt-8 inline-block rounded bg-gray-900 px-5 py-3 font-medium text-white hover:bg-blue-600"
    >
      Ver mis proyectos
    </a>
  </section>

  <section id="sobre-mi" class="py-12">
    <h2 class="border-t-2 border-gray-900 pt-4 text-3xl font-bold">Sobre mí</h2>
    <div class="mt-6 grid gap-10 sm:grid-cols-2">
      <div class="space-y-4 text-gray-700">
        <p>
          Estudio la licenciatura en comercio electrónico, y eso me da una mirada
          que une negocio y tecnología: no solo cómo se construye un sitio, sino
          para qué sirve y a quién le habla.
        </p>
        <p>
          Aprendo probando. He trabajado con distintos lenguajes, frameworks y
          bases de datos, y sigo sumando herramientas a medida que avanzo.
        </p>
      </div>

      <div class="space-y-5">
        {#each tecnologias as bloque}
          <div>
            <h3 class="font-medium">{bloque.grupo}</h3>
            <ul class="mt-2 flex flex-wrap gap-2">
              {#each bloque.items as item}
                <li class="rounded-full border border-gray-900 px-3 py-1 text-sm">{item}</li>
              {/each}
            </ul>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <section id="proyectos" class="py-12">
    <h2 class="border-t-2 border-gray-900 pt-4 text-3xl font-bold">Proyectos</h2>
    <ul class="mt-6">
      {#each proyectos as proyecto}
        <li class="flex justify-between gap-6 border-b border-gray-300 py-5">
          <div>
            <h3 class="text-xl font-medium">{proyecto.nombre}</h3>
            <p class="mt-1 text-gray-600">{proyecto.descripcion}</p>
          </div>
          <a href={proyecto.enlace} class="text-blue-600 hover:underline">Código</a>
        </li>
      {/each}
    </ul>
  </section>

  <section id="contacto" class="py-12 pb-24">
    <h2 class="border-t-2 border-gray-900 pt-4 text-3xl font-bold">Contacto</h2>
    <p class="mt-6 text-gray-700">¿Tienes una idea o quieres colaborar? Escríbeme.</p>
    <p class="mt-3">
      <a href="mailto:khaelgonzalez07@gmail.com" class="font-medium text-blue-600 hover:underline">
        khaelgonzalez07@gmail.com
      </a>
    </p>
  </section>
</main>