<script lang="ts">
  interface Props {
    children?: import('svelte').Snippet;
  }

  let { children }: Props = $props();
</script>

<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->

<div class="outer">
  <div class="inner">
    {@render children?.()}
  </div>
</div>

<style lang="scss">
  .outer {
    margin: 0 -1rem;
    overflow-y: auto;
  }

  .inner {
    padding: 1rem;
    width: max-content;
  }
</style>
