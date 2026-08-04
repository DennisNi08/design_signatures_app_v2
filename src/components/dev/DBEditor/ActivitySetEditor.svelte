<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import { run } from 'svelte/legacy';

  import { onTrigger } from "../../../util/trigger";
  import type { ITriggerPassable, TriggerInvoker } from "../../../util/trigger";
  import { getDesignModel, newDesignModel } from "../../../data/database";
  import type { DesignModel, EntityName } from "../../../data/schema";
  import EditorField from "./EditorField.svelte";
  

  interface Props {
    // import EditorFieldGroup from "./EditorFieldGroup.svelte";
    setView: TriggerInvoker<[EntityName, string | null]>;
    save: ITriggerPassable<void>;
    remove: ITriggerPassable<void>;
    id: string;
  }

  let {
    setView,
    save,
    remove,
    id
  }: Props = $props();

  let dbObj: DesignModel = $state();
  let loadedId: string | null = null;
  let loading = $state(true);

  async function loadObj() {
    loading = true;
    if (id === null) {
      dbObj = newDesignModel();
    } else {
      dbObj = await getDesignModel(id);
    }
    loading = false;
  }
  run(() => {
    if (id !== loadedId) loadObj();
  });

  onTrigger(save, async () => {
    await dbObj.save();
    setView(["DesignModel", dbObj.id]);
  });
  onTrigger(remove, async () => {
    await dbObj.remove();
    setView(["DesignModel", null]);
  });
</script>

<p class="detail">{(dbObj && dbObj.id) || "New DesignModel"}</p>
<div class="editor">
  {#if !loading && dbObj}
    <EditorField name="name" type="string" bind:value={dbObj.name} />
    <!-- <EditorField
      name="description"
      type="string"
      bind:value={dbObj.description}
    />
    <EditorFieldGroup
      name="activityNames"
      type={{ primitive: "string" }}
      bind:value={dbObj.activityNames}
    />
    <EditorFieldGroup
      name="activityCodes"
      type={{ primitive: "string" }}
      bind:value={dbObj.activityCodes}
    />
    <EditorFieldGroup
      name="activityDescriptions"
      type={{ primitive: "string" }}
      bind:value={dbObj.activityDescriptions}
    />
    <EditorFieldGroup
      name="colors"
      type={{ primitive: "string" }}
      bind:value={dbObj.colors}
      isSpecialColor={true}
    /> -->
    <EditorField
      name="wellKnown"
      type="boolean"
      bind:value={dbObj.wellKnown}
      disabled
    />
  {/if}
</div>

<style lang="scss">
  .editor {
    display: table;
  }
  p {
    font-weight: 600;
    line-height: 2;
  }
</style>
