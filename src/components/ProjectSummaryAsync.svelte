<!--
  Copyright (c) 2021, Design Awareness Contributors.
  SPDX-License-Identifier: BSD-3-Clause
-->
<script lang="ts">
  import type { AsyncProject } from "../data/schema";
  import { sumActivityTimes } from "../util/asyncEntry";
  import { fromDate, MONTH_SHORT_NAME } from "../util/date";
  import ProjectSummary from "./ProjectSummary.svelte";


  let activityTotals: number[] = $state();
  function updateActivityTotals() {
    activityTotals = sumActivityTimes(
      project.entries,
      project.designModel.activities.length
    ).map(({ value }) => value);
  }

  let firstLast: [string, string] = $state();
  function updateFirstLast() {
    if (project.entries.length === 0) {
      firstLast = ["—", "—"];
      return;
    }
    let first = project.entries[0].period;
    let last = first;
    project.entries.forEach((entry) => {
      let date = entry.period;
      if (date < first) {
        first = date;
      }
      if (date > last) {
        last = date;
      }
    });
    firstLast = [shortDateStr(first), shortDateStr(last)];
  }

  interface Props {
    project: AsyncProject;
    update: any;
  }

  let { project, update = $bindable() }: Props = $props();
  update = function () {
    updateActivityTotals();
    updateFirstLast();
  };
  update();

  function shortDateStr(date: Date): string {
    let { month, day } = fromDate(date);
    return `${MONTH_SHORT_NAME[month]} ${day}`;
  }
</script>

<ProjectSummary
  {project}
  chartData={activityTotals}
  count={project.entries.length}
  countLabel="Total entries"
  {firstLast}
  firstLastType="entry"
/>
