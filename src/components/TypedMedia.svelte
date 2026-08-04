<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts" module>
  import type { Schemable } from "../util/colorScheme";

  export type TypedMediaDef = StrictTypedMedia | Schemable<string>;

  type StrictTypedMedia =
    | {
        type: "image";
        url: Schemable<string>;
      }
    | {
        type: "video";
        url: Schemable<string>;
      };
</script>

<script lang="ts">
  import { run } from 'svelte/legacy';

  import { hasOwnProperty } from "../types/utility";

  import { colorScheme, fromSchemable } from "../util/colorScheme";
  import { onMount } from "svelte";
  interface Props {
    media: TypedMediaDef;
    isVisible?: boolean;
  }

  let { media, isVisible = true }: Props = $props();

  let derivedMedia: StrictTypedMedia = $state();

  let wasVisible = $state(isVisible);
  let videoElement: HTMLVideoElement = $state();
  onMount(() => {
    if (videoElement && isVisible) {
      attemptPlay();
    }
  });

  function attemptPlay() {
    if (videoElement) {
      let promise = videoElement.play();
      promise &&
        promise.catch((e) => {
          videoElement.addEventListener("click", attemptPlay, { once: true });
          console.error("failed to autoplay video:", e);
        });
    }
  }
  run(() => {
    if (!hasOwnProperty(media, "type")) {
      derivedMedia = {
        type: "image",
        url: media,
      };
    } else {
      derivedMedia = media;
    }
  });
  run(() => {
    if (videoElement && wasVisible !== isVisible) {
      wasVisible = isVisible;
      if (isVisible) {
        attemptPlay();
      } else {
        videoElement.pause();
      }
    }
  });
</script>

{#if derivedMedia.type === "image"}
  <!-- svelte-ignore a11y_missing_attribute -->
  <img src={fromSchemable(derivedMedia.url, $colorScheme)} loading="lazy" />
{:else}
  <!-- svelte-ignore a11y_media_has_caption -->
  <video
    bind:this={videoElement}
    src={fromSchemable(derivedMedia.url, $colorScheme)}
    loop
    muted
    preload="metadata"
    playsinline
></video>
{/if}

<style lang="scss">
  video {
    -webkit-transform-style: preserve-3d;
    transform-style: preserve-3d;
    border-radius: 16px; // 24 - 8, from deviceoutline
    overflow: hidden;
  }
</style>
