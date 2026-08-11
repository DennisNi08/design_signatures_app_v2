<!-- @migration-task Error while migrating Svelte code: Unexpected token
https://svelte.dev/e/js_parse_error -->
<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import Button from "./Button.svelte";

  interface Props {
    disabled?: boolean;
    label: string;
    onclick?: (e:MouseEvent) =>void
  }
  let {disabled = false, label, onclick}: Props = $props();
</script>

<div class="spacer" role="presentation" ></div>
<div class="bar" class:disabled>
  <Button {disabled} {onclick}>{label}</Button>
</div>

<style type="scss">
  @import "src/styles/tokens";
  .bar {
    position: fixed;
    z-index: 10;
    left: 0;
    bottom: 0;
    height: $action-bar-height;
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: $action-bar-shadow;
    background-color: $action-bar-background-color;
    &.disabled {
      background-color: $action-bar-background-color_disabled;
    }
  }
  .spacer {
    height: $action-bar-height;
  }
</style>
