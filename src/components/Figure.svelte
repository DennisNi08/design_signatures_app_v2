<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts" module>
  
  export const CDN_PREFIX = "https://cdn.design-awareness.com/app-assets/";
</script>

<script lang="ts">
  interface Props {
    // FIXME: move this to a build-time variable?
    path: string;
    alt: string;
    children?: import('svelte').Snippet;
  }

  let { path, alt, children }: Props = $props();
</script>

<figure>
  <img src="{CDN_PREFIX}{path}" {alt} />
  <figcaption>
    {@render children?.()}
  </figcaption>
</figure>

<style lang="scss">
  @use "sass:math";
  @import "src/styles/tokens";
  @import "src/styles/type";

  figure {
    margin: $block-vertical-spacing auto;
    gap: math.div($block-vertical-spacing, 2);
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  img {
    max-width: 100%;
  }

  figcaption {
    @include type-style($type-caption);
    color: $text-secondary-color;
    font-style: italic;
  }
</style>
