<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import SegmentedComponentSelector from "./SegmentedComponentSelector.svelte";
  import TextRenderer from "./TextRenderer.svelte";

  type Options = string | number;

  interface Props {
    direction?: "horizontal" | "vertical";
    options: [Options, string][];
    value: Options | null;
    label?: string | undefined;
    inlabel?: boolean | undefined;
    fullWidth?: boolean | undefined;
  }

  let {
    direction = "horizontal",
    options,
    value = $bindable(),
    label = undefined,
    inlabel = undefined,
    fullWidth = undefined
  }: Props = $props();
</script>

<SegmentedComponentSelector
  component={TextRenderer}
  bind:value
  options={options.map(([option, text]) => [option, { text }])}
  {direction}
  {label}
  {inlabel}
  {fullWidth}
/>
