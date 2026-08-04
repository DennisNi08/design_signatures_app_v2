<script lang="ts">
  import { onMount } from "svelte"
  let wrapperEL: HTMLDivElement
  interface Props{
    children: import('svelte').Snippet
    visibleItem?: number;
    count: number;
    controls:import('svelte').Snippet<[{
      next: () => void;
      previous: () => void;
      nextAvailable: boolean;
      previousAvailable: boolean;
      count: number;
      position: number;
    }]>
    }
   let {children, visibleItem = $bindable(0),count,controls }: Props = $props();

   onMount(() => {
      wrapperEL.addEventListener("scroll", () => {
        visibleItem = Math.round(wrapperEL.scrollLeft/wrapperEL.clientWidth)
      })
    })

   function next(){
    visibleItem = Math.min(count-1,visibleItem+1)
    wrapperEL.scrollBy({left:wrapperEL.clientWidth , behavior: "smooth"})
   }
   function previous(){
    visibleItem = Math.max(0, visibleItem-1)
    wrapperEL.scrollBy({left:-wrapperEL.clientWidth , behavior: "smooth"})
   }
</script>
<div class="carousel-wrapper" bind:this={wrapperEL}>
<div class = "carousel-track">
  {@render children?.()}
</div>
</div>
{@render controls?.({
    next,
    previous,
    nextAvailable: visibleItem < count -1,
    previousAvailable: visibleItem > 0,
    count,
    position:visibleItem})}
<style lang="scss">
.carousel-track{
  display: flex;
  transition: transform 0.3s ease;
}
.carousel-wrapper{
  overflow-x: auto;
  scroll-snap-type: x mandatory;
}
</style>