<script>
  const proyectos = [
    {
      nombre: 'Mi portafolio',
      descripcion: 'Esta misma página, hecha con SvelteKit y Tailwind.',
      enlace: 'https://github.com/tu-usuario/mi-portafolio'
    },
    {
      nombre: 'Próximo proyecto',
      descripcion: 'Aquí irá tu siguiente proyecto.',
      enlace: 'https://github.com/tu-usuario'
    }
  ];
</script>

<main class="mx-auto max-w-4xl px-6">
  <section class="py-20">
    <h1 class="text-6xl font-bold text-blue-600">Tu Nombre</h1>
    <p class="mt-6 max-w-xl text-xl text-gray-700">
      Estoy aprendiendo desarrollo web. Este es mi portafolio hecho con SvelteKit.
    </p>
  </section>

  <section id="sobre-mi" class="py-12">
    <h2 class="border-t-2 border-gray-900 pt-4 text-3xl font-bold">Sobre mí</h2>
    <p class="mt-6 max-w-xl text-gray-700">
      Cuéntale aquí a quien te visite quién eres y qué quieres hacer.
    </p>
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
          <a href={proyecto.enlace} class="text-blue-600">Código</a>
        </li>
      {/each}
    </ul>
  </section>

  <section id="contacto" class="py-12">
    <h2 class="border-t-2 border-gray-900 pt-4 text-3xl font-bold">Contacto</h2>
    <p class="mt-6 text-gray-700">tu-correo@ejemplo.com</p>
  </section>
</main>