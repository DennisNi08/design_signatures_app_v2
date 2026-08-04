<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import BackButton from "../../components/BackButton.svelte";
  import ContentFrame from "../../components/layout/ContentFrame.svelte";
  import Link from "../../components/Link.svelte";
  import Header from "../../components/type/Header.svelte";
  import ActivityToggleDemo from "./ComponentLibrary/ActivityToggleDemo.svelte";
  import CanvasDemo from "./ComponentLibrary/CanvasDemo.svelte";
  import CheckboxDemo from "./ComponentLibrary/CheckboxDemo.svelte";
  import ModalDemo from "./ComponentLibrary/ModalDemo.svelte";
  import PopupMenuDemo from "./ComponentLibrary/PopupMenuDemo.svelte";
  import SegmentedSelectorDemo from "./ComponentLibrary/SegmentedSelectorDemo.svelte";

  interface Props {
    params: { wild: string };
  }

  let { params }: Props = $props();

  let components: Record<string, any> = {
    "activity-toggle": ActivityToggleDemo,
    canvas: CanvasDemo,
    checkbox: CheckboxDemo,
    modal: ModalDemo,
    "popup-menu": PopupMenuDemo,
    "segmented-selector": SegmentedSelectorDemo,
  };
</script>

{#if !params.wild}
  <ContentFrame>
    <BackButton href="/dev/" />
    <Header>Component Library</Header>
    <ul>
      {#each Object.entries(components) as [slug, component]}
        <li>
          <Link href="/dev/component-library/{slug}">
            {component.name.replace("Demo", "")} ({slug})
          </Link>
        </li>
      {/each}
    </ul>
  </ContentFrame>
{:else}
  {@const SvelteComponent = components[params.wild.replace("/", "")]}
  <SvelteComponent />
{/if}
