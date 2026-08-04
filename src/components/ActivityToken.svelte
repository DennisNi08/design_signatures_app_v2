<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import ActivityToken from './ActivityToken.svelte';
  import type { DesignModel } from "../data/schema";

  // FIXME: this probably shouldn't be a function of ActivityToken.
  // I think it's only in the design model previewer, so since that's
  
  let designModel: DesignModel = $derived(forEach as DesignModel);
  

  interface Props {
    // getting redone we should be able to take this away.
    forEach?: DesignModel | null;
    align?: "left" | "right" | "center";
    fixWidth?: boolean;
    space?: boolean;
    mini?: boolean;
    color?: readonly [string, string] | null;
    code?: string | null;
  }

  let {
    forEach = null,
    align = "left",
    fixWidth = false,
    space = false,
    mini = false,
    color = null,
    code = null
  }: Props = $props();

  const NBSP = " ";
</script>

{#if forEach}
  <ul style="text-align: {align}">
    {#each designModel.activities as { color, code }}
      <li>
        <ActivityToken space {color} {code} />
      </li>
    {/each}
  </ul>
{:else}
  <i
    class:fixWidth
    class:space
    class:mini
    style="--color-light: #{color?.[0]}; --color-dark: #{color?.[1]}"
    >{code || NBSP}</i
  >
{/if}

<style lang="scss">
  @use "sass:math";
  @import "src/styles/tokens";
  @import "src/styles/type";
  ul {
    margin: math.div($input-spacing-inner, 2) 0 0 0;
    padding: 0;
  }
  li {
    display: inline-block;
    list-style-type: none;
    margin: 0;
    padding: 0;
  }
  i {
    @include type-style($type-token);
    display: inline-block;
    text-transform: uppercase;
    color: $text-opposing-color;
    font-style: normal;
    padding: $token-vertical-spacing $token-horizontal-spacing;
    border-radius: $token-border-radius;
    text-align: center;

    background-color: getvar(color-light);
    @media (prefers-color-scheme: dark) {
      background-color: getvar(color-dark);
    }

    &.space {
      margin: 0 0.25rem 0.25rem 0;
    }
    &.fixWidth {
      width: $token-fixed-width;
    }
    &.mini {
      @include type-style($type-token-mini);
      width: $token-mini-width;
      padding: $token-vertical-spacing 0.5rem;
    }
  }
</style>
