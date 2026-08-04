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

<div class="device-outline">
  {@render children?.()}
</div>

<style lang="scss">
  .device-outline {
    border: 8px solid black;
    border-radius: 24px;
    overflow: hidden;
    width: fit-content;
    display: flex;
  }
</style>
