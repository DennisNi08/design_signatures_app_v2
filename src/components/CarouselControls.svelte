<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import { run } from 'svelte/legacy';

  import arrowLeft from "@iconify/icons-ic/outline-arrow-circle-left.js";
  import arrowRight from "@iconify/icons-ic/outline-arrow-circle-right.js";
  import Icon from "@iconify/svelte/dist/Icon.svelte";

  interface Props {
    next: () => void;
    previous: () => void;
    nextAvailable: boolean;
    previousAvailable: boolean;
    position: number;
    count: number;
  }

  let {
    next,
    previous,
    nextAvailable,
    previousAvailable,
    position,
    count
  }: Props = $props();

  let _count = -1;
  let countArr: number[] = $state();
  run(() => {
    if (_count !== count) {
      countArr = new Array<number>(count).fill(0).map((_, i) => i);
    }
  });
</script>

<div class="controls">
  <button
    onclick={previous}
    disabled={!previousAvailable}
    aria-label="previous"
  >
    <Icon icon={arrowLeft} />
  </button>
  <div class="indicators" aria-label="On screen {position + 1} of {count}">
    {#each countArr as _, i}
      <div
        class="indicator"
        class:active={i === position}
        role="presentation"
></div>
    {/each}
  </div>
  <button onclick={next} disabled={!nextAvailable} aria-label="next">
    <Icon icon={arrowRight} />
  </button>
</div>

<style lang="scss">
  @import "src/styles/tokens";

  .controls {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  button {
    border: 0;
    margin: 0;
    padding: 0.25rem;
    background: none;
    display: flex;
    border-radius: 100%;
    color: var(--carousel-controls--button-active, $text-primary-color);
    transition: color 200ms ease;
    font-size: 2rem;
    &:disabled {
      color: var(--carousel-controls--button-inactive, $text-ghost-color);
    }
  }
  .indicators {
    display: flex;
    gap: 0.25rem;
  }
  .indicator {
    width: 0.5rem;
    height: 0.5rem;
    border-radius: 100%;
    transition: background-color 200ms ease;
    background-color: var(
      --carousel-controls--indicator-inactive,
      $text-ghost-color
    );
    &.active {
      background-color: var(
        --carousel-controls--indicator-active,
        $text-actionable-color
      );
    }
  }
</style>
