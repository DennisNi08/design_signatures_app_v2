<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  interface Props {
    label: string;
    children?: import('svelte').Snippet;
  }

  let { label, children }: Props = $props();
</script>

<div class="label">
  <span>{label}</span>
  {@render children?.()}
</div>

<style lang="scss">
  @import "src/styles/tokens";
  @import "src/styles/type";
  .label {
    @include type-style($type-input-label);
    margin: $block-vertical-spacing 0 $input-spacing-inner 0;
    display: flex;
    span {
      flex-grow: 1;
    }
  }
</style>
