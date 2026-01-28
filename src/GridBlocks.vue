<script setup>

</script>

<template>

<div class="fullPage">

    <div class="fullGrid">

      <div class="segment1">
        <slot name="1"></slot>
      </div>
      
      <div class="segment2">
        <slot name="2"></slot>
      </div>

      <div class="segment3">
        <slot name="3"></slot>
      </div>

      <div class="segment4">
        <slot name="4"></slot>
      </div>

      <div class="segment5">
        <slot name="5"></slot>
      </div>

      <div class="segment6">
        <slot name="6"></slot>
      </div>

      <div class="segment7">
        <slot name="7"></slot>
      </div>

    </div>

</div>

</template>

<style scoped>

  .fullGrid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    grid-template-rows: repeat(7, 1fr);
    width: 100%;
    height: 90vh;
    border: 2px solid black;
    gap: 0;
    overflow: hidden;
  }

  .segment1, .segment2, .segment3, .segment4, .segment5, .segment6, .segment7 {
    display: flex;
    flex-wrap: wrap;
    align-content: stretch;
    justify-content: stretch;
    overflow: hidden;
    gap: 0;
    padding: 0;
    margin: 0;
  }

  .segment-img {
    display: block;
    height: calc(90vh / 7);
    object-fit: fill;
    margin: 0;
    padding: 0;
    border: none;
    min-height: 0;
  }

  .segment1 {
    grid-column: 1/3;
    grid-row: 1/2;
  }
  .segment2 {
    grid-column: 3/4;
    grid-row: 1/6;
  }
  .segment3 {
    grid-column: 4/8;
    grid-row: 1/3;
  }
  .segment4 {
    grid-column: 1/3;
    grid-row: 2/6;
  }
  .segment5 {
    grid-column: 4/6;
    grid-row: 3/6;
  }
  .segment6 {
    grid-column: 6/8;
    grid-row: 3/8;
  }
  .segment7 {
    grid-column: 1/6;
    grid-row: 6/8;
  }
    
</style>