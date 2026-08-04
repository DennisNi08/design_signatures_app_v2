<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import type { IconifyIcon } from "../types/IconifyIcon";
  import type SessionTracker from "../util/track";
  import InputNumberField from "./InputNumberField.svelte";
  import Modal from "./Modal.svelte";

  interface Props {
    visible: boolean;
    closeModal: () => void;
    undoIcon: IconifyIcon;
    time: number;
    tracker: SessionTracker;
  }

  let {
    visible = $bindable(),
    closeModal,
    undoIcon,
    time = $bindable(),
    tracker
  }: Props = $props();

  let max = Math.floor(time / 1000);
  let rewindSeconds: number = $state(Math.min(30, max));

  function commitUndo() {
    rewindSeconds = Math.min(max, Math.max(1, rewindSeconds));
    time -= rewindSeconds * 1000;
    tracker.rewindTo(time);
    closeModal();
  }

  function format(seconds: number): string {
    if (seconds < 60) {
      return `Undo ${seconds} sec`;
    } else {
      return `Undo ${Math.floor(seconds / 60)}:${("0" + (seconds % 60)).substr(
        -2
      )}`;
    }
  }
</script>

<Modal
  bind:visible
  status="Tracking is paused"
  title="Undo Tracking"
  buttons={[
    { label: "Cancel", onClick: closeModal },
    {
      label: format(rewindSeconds),
      onClick: commitUndo,
      icon: undoIcon,
      disabled: rewindSeconds < 1,
    },
  ]}
>
  <InputNumberField
    bind:value={rewindSeconds}
    {max}
    min={1}
    label="Seconds to undo"
  />
</Modal>

<style lang="scss">
</style>
