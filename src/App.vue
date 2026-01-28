<script setup>
import fullGrid from './GridBlocks.vue';
import { ref } from 'vue';



const getPath = (row, column) => `/app3-photos/${row}-${column}.jpg`;

 const correctOrder = {
  1: [getPath(1, 1), getPath(1, 2)],
  2: [getPath(1, 3), getPath(2, 3), getPath(3, 3), getPath(4, 3), getPath(5, 3)],
  3: [getPath(1, 4), getPath(1, 5), getPath(1, 6), getPath(1, 7), getPath(2, 4), getPath(2, 5), getPath(2, 6), getPath(2, 7)],
  4: [getPath(2, 1), getPath(2, 2), getPath(3, 1), getPath(3, 2), getPath(4, 1), getPath(4, 2), getPath(5, 1), getPath(5, 2)],
  5: [getPath(3, 4), getPath(3, 5), getPath(4, 4), getPath(4, 5), getPath(5, 4), getPath(5, 5)],
  6: [getPath(3, 6), getPath(3, 7), getPath(4, 6), getPath(4, 7), getPath(5, 6), getPath(5, 7), getPath(6, 6), getPath(6, 7), getPath(7, 6), getPath(7, 7)],
  7: [getPath(6, 1), getPath(6, 2), getPath(6, 3), getPath(6, 4), getPath(6, 5), getPath(7, 1), getPath(7, 2), getPath(7, 3), getPath(7, 4), getPath(7, 5)],
 }

const segments = ref({
  1: [...correctOrder[1]],
  2: [...correctOrder[2]],
  3: [...correctOrder[3]],
  4: [...correctOrder[4]],
  5: [...correctOrder[5]],
  6: [...correctOrder[6]],
  7: [...correctOrder[7]]
});




const identifyImage = () => {
  for (const key in segments.value) {
    segments.value[key] = [...correctOrder[key]];
  }
}



const scrambleImage = () => {
  for (const key in segments.value) {
    segments.value[key].sort(() => Math.random() - 0.5);
  }
}
  
const segmentWidth = {
  1: 2,
  2: 1,
  3: 4,
  4: 2,
  5: 2,
  6: 2,
  7: 5
}

const segmentHeight = {
  1: 1,
  2: 5,
  3: 2,
  4: 4,
  5: 3,
  6: 5,
  7: 2
}

scrambleImage();

</script>

<template>


  <div class="fullPage">

    <fullGrid>
        <template v-for="(images, slotName) in segments" :key="slotName" #[slotName]>
          <img v-for="(path, index) in images" :key="index" :src="path" class="segment-image" 
          :style="{ width: (100 / segmentWidth[slotName]) + '%', height: (100 / segmentHeight[slotName]) + '%'}"/>
        </template>
    </fullGrid>

    <div class="buttons">
      <button @click="scrambleImage">Scramble</button>
      <button @click="identifyImage">Identify</button>
    </div>

  </div>

</template>

<style scoped>

  .buttons {
    height: 10vh;
    display: flex;
    justify-content: center;
    padding: 20px;
    gap: 50px;
    
}

  button {
    background: light-gray;
    width: 50%;
    height: 60%;
    color: black;
    font-size: 3vh;
    font-family: Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif;
  }

</style>
