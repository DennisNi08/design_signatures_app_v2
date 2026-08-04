<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import { createEventDispatcher } from "svelte";
  import type { EntityName } from "../../../data/schema";
  import * as db from "../../../data/database";
  import type { TriggerInvoker } from "../../../util/trigger";
  import { randomID } from "../../../util/id";
  const dispatch = createEventDispatcher();

  interface Props {
    name: string;
    type: EntityName;
    value?: any;
    hasRemove?: boolean;
    setView: TriggerInvoker<[EntityName, string]>;
  }

  let {
    name,
    type,
    value = $bindable(null),
    hasRemove = false,
    setView
  }: Props = $props();

  const id = randomID();

  let refid = $derived(value ? value.id : "(no reference!)");
  async function validate(this: HTMLInputElement | { value: any }) {
    const givenId = this.value;
    // @ts-expect-error
    value = await db["get" + type](givenId);
    if (value === null) {
      this.value = "(no reference!)";
    }
    dispatch("set", value);
  }

  function remove() {
    dispatch("remove");
  }

  function clickInput(this: HTMLInputElement) {
    this.select();
  }

  async function go() {
    if (value && value.id) {
      await validate.call({ value: value.id });
    }
    setView([type, value ? value.id : null]);
  }
</script>

<div class="field">
  {#if name}<label for={id}>{name}</label>{/if}
  <div class="label-btn-group">
    <input type="text" value={refid} onblur={validate} onclick={clickInput} />
    {#if value && value.id}<button onclick={go}>go</button>{/if}
  </div>
  {#if hasRemove}<button onclick={remove}>-</button>{/if}
</div>

<style lang="scss">
  .field {
    display: table-row;
    height: 2rem;
  }
  label,
  .label-btn-group {
    display: table-cell;
  }
</style>
