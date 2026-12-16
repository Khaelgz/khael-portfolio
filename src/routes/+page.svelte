<script>
  import { redes } from '#lib/config.js';
  import Icono from '#lib/components/Icono.svelte';

  const mensajes = [
    'Bienvenido a mi página',
    'Estudiante de comercio electrónico',
    'Desde Panamá',
    'Aprendiendo algo nuevo cada día'
  ];
  // Se duplica para que el bucle no tenga saltos
  const cinta = [...mensajes, ...mensajes];

  const paginas = [
    {
      titulo: 'Sobre mí',
      texto: 'Quién soy, qué estudio y qué tecnologías uso.',
      enlace: '/sobre-mi'
    },
    {
      titulo: 'Proyectos',
      texto: 'Lo que he construido y el código de cada cosa.',
      enlace: '/proyectos'
    },
    {
      titulo: 'Contacto',
      texto: '¿Una idea o una colaboración? Escríbeme.',
      enlace: '/contacto'
    }
  ];

  const bloques = [
    ...paginas,
    ...redes.map((r) => ({
      titulo: r.nombre,
      texto: r.texto,
      enlace: r.url,
      externo: r.externo,
      icono: r.id
    }))
  ];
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

<main class="mx-auto max-w-5xl px-6 pb-20">
  <section class="py-16">
    <h1 class="nombre font-pixel text-[3rem] leading-none text-amarillo sm:text-[8rem]">
      KHAEL
    </h1>
    <p class="mt-10 max-w-xl text-3xl text-white [text-shadow:2px_2px_0_#0b1f6b]">
      19 años, de Panamá. Estudio comercio electrónico y construyo cosas para la web.
    </p>
  </section>

  <section class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3" aria-label="Secciones">
    {#each bloques as bloque}
      <a
        href={bloque.enlace}
        target={bloque.externo ? '_blank' : undefined}
        rel={bloque.externo ? 'noopener noreferrer' : undefined}
        class="caja bloque"
      >
        <h2 class="barra flex items-center gap-3">
          {#if bloque.icono}
            <Icono nombre={bloque.icono} clase="size-5 shrink-0" />
          {/if}
          {bloque.titulo}
        </h2>
        <div class="p-6">
          <p>{bloque.texto}</p>
          <span class="boton-brillo boton-chico mt-6">
            {bloque.externo ? 'Abrir' : 'Entrar'}
          </span>
        </div>
      </a>
    {/each}
  </section>
</main>