<script lang="ts">
  interface Props {
    children: import('svelte').Snippet
  }
  let {children}: Props = $props();
</script>

<div class = "carousel-item">
  {@render children?.()}
</div>
<style>
  .carousel-item{
    flex: 0 0 100%;
    scroll-snap-align: start;
  }
</style>