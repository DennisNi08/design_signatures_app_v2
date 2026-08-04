<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  interface Props {
    text: string;
  }

  let { text }: Props = $props();
</script>

{text}
