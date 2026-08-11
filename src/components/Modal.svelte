<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import Button from "./Button.svelte";
  import ButtonGroup from "./ButtonGroup.svelte";
  import Header from "./type/Header.svelte";


  interface Props {
    visible?: boolean;
    status?: string | null;
    title?: string | null;
    closeWithScrim?: boolean;
    maxWidth?: boolean;
    buttons?: {
    label: string;
    onClick: (arg0: Event) => void;
    icon?: {
      body: string;
    };
    disabled?: boolean;
  }[];
    children?: import('svelte').Snippet;
    onclose?: () => void
  }

  let {
    visible = $bindable(true),
    status = null,
    title = null,
    closeWithScrim = true,
    maxWidth = false,
    buttons = [],
    children,
    onclose
  }: Props = $props();

  function inject(node: HTMLElement) {
    document.body.appendChild(node);

    return {
      destroy() {
        node.remove();
      },
    };
  }

  function clickScrim() {
    onclose?.();
    if (closeWithScrim) {
      visible = false;
    }
  }
</script>

{#if visible}
  <div role="dialog" aria-labelledby="dialog__Title" use:inject>
    <div class="scrim" onclick={clickScrim} role = "button" tabindex = "0" onkeydown={(e) => e.key == 'Enter' &&clickScrim()}></div>
    <div class="modal" class:maxWidth>
      {#if status}
        <div class="status">{status}</div>
      {/if}
      <div class="content-container">
        {#if title}
          <div id="dialog__Title">
            <Header>{title}</Header>
          </div>
        {/if}
        {@render children?.()}
        {#if buttons.length}
          <ButtonGroup>
            {#each buttons as { label, onClick, icon, disabled }}
              <Button small onclick={onClick} {disabled} {icon}>{label}</Button
              >
            {/each}
          </ButtonGroup>
        {/if}
      </div>
    </div>
  </div>
{/if}

<style lang="scss">
  @import "src/styles/tokens.scss";
  @import "src/styles/type.scss";

  .scrim {
    position: fixed;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(black, $modal-scrim-opacity);
    z-index: 1000;
  }

  .modal {
    position: fixed;
    left: 50%;
    top: 50%;
    width: max-content;
    min-width: #{m}in(
        $modal-min-width,
        calc(100% - #{$modal-min-gap-horizontal * 2})
      );
    $max-width: calc(100% - #{$modal-min-gap-horizontal * 2});
    max-width: $max-width;
    max-height: calc(100% - #{$modal-min-gap-vertical * 2});
    transform: translate(-50%, -50%);
    z-index: 1001;
    background-color: $modal-background-color;
    border-radius: $modal-border-radius;
    overflow-y: auto;
    box-shadow: $modal-shadow;
    &.maxWidth {
      width: $max-width;
    }
  }
  .content-container {
    padding: $modal-padding-vertical $modal-padding-horizontal;
  }

  .status {
    background: $modal-status-background;
    color: $modal-status-text;
    @include type-style($type-modal-status);
    text-align: center;
  }
</style>
