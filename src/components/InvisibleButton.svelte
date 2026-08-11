<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  interface Props {
    onclick?: (e: MouseEvent) => void;
    children?: import('svelte').Snippet;
  }

  let {onclick, children }: Props = $props();
  let disabled = false;
</script>

<button {onclick}>
  {@render children?.()}
</button>

<style lang="scss">
  button {
    border: 0;
    margin: 0;
    padding: 0;
    background: none;
    display: block;
    width: 100%;
    text-align: inherit;
    font: inherit;
    border-radius: 0.001px;
    color: inherit;
  }
</style>
