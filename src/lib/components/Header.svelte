<script>
  import { redes } from '#lib/config.js';
  import Icono from '#lib/components/Icono.svelte';
</script>

<header class="border-b-4 border-amarillo bg-azul-oscuro">
  <div class="mx-auto flex max-w-5xl items-center justify-between gap-4 px-6 py-4">
    <a href="/" class="flex items-center gap-3">
      <span
        class="grid size-12 place-items-center border-2 border-white bg-amarillo font-pixel text-2xl text-azul-oscuro"
      >
        K
      </span>
      <span class="font-pixel text-2xl text-amarillo sm:text-4xl">KHAEL</span>
    </a>

    <nav aria-label="Redes" class="flex gap-2 sm:gap-3">
      {#each redes as red}
        <a
          href={red.url}
          target={red.externo ? '_blank' : undefined}
          rel={red.externo ? 'noopener noreferrer' : undefined}
          aria-label={red.nombre}
          title={red.nombre}
          class="grid size-10 place-items-center border-2 border-azul-oscuro bg-amarillo text-azul-oscuro shadow-[3px_3px_0_#fff] hover:brightness-110 sm:size-12"
        >
          <Icono nombre={red.id} />
        </a>
      {/each}
    </nav>
  </div>
</header>