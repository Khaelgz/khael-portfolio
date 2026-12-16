<script>
  let { titulo, id = undefined, children } = $props();
</script>

<section {id} class="caja scroll-mt-6">
  <h2 class="barra">{titulo}</h2>
  <div class="p-6">
    {@render children()}
  </div>
</section>