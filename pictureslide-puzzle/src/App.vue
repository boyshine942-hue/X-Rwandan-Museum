<template>
  <div class="container">
    <h1>Rwandan Heroes Puzzle</h1>

    <div class="top-bar">
      <h2>Score: {{ score }}</h2>
      <button @click="shuffleBoard">Try Again</button>
    </div>

    <div class="board">
      <div
        v-for="(tile, index) in tiles"
        :key="index"
        class="tile"
        :class="{ empty: tile === 0 }"
        :style="getTileStyle(tile)"
        @click="moveTile(index)"
      >
        <span v-if="tile !== 0">{{ tile }}</span>
      </div>
    </div>

    <div v-if="isSolved" class="win-box">
      <h2>🎉 Congratulations!</h2>

      <p><strong>Score Earned:</strong> 100</p>

      <p>
        <strong>Historical Figure:</strong>
        King Kigeli IV Rwabugiri
      </p>

      <p>
        Rwabugiri expanded the Kingdom of Rwanda and strengthened
        administration across the country.
      </p>

      <p>
        <strong>Fun Fact:</strong>
        He introduced important military reforms.
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import musinga from './assets/image/musinga.jpeg'

const score = ref(0)

const solvedTiles = [1, 2, 3, 4, 5, 6, 7, 8, 0]

const tiles = ref([])

function shuffleBoard() {
  tiles.value = [...solvedTiles]

  for (let i = tiles.value.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))

    ;[tiles.value[i], tiles.value[j]] = [
      tiles.value[j],
      tiles.value[i]
    ]
  }
}

function moveTile(index) {
  const emptyIndex = tiles.value.indexOf(0)

  const sameRow =
    Math.floor(index / 3) ===
    Math.floor(emptyIndex / 3)

  const canMove =
    (sameRow && Math.abs(index - emptyIndex) === 1) ||
    Math.abs(index - emptyIndex) === 3

  if (canMove) {
    ;[tiles.value[index], tiles.value[emptyIndex]] = [
      tiles.value[emptyIndex],
      tiles.value[index]
    ]
  }

  if (isSolved.value) {
    score.value = 100
  }
}

const isSolved = computed(() => {
  return JSON.stringify(tiles.value) === JSON.stringify(solvedTiles)
})

function getTileStyle(tile) {
  if (tile === 0) {
    return {}
  }

  const row = Math.floor((tile - 1) / 3)
  const col = (tile - 1) % 3

  return {
    backgroundImage: `url(${musinga})`,
    // match the math in backgroundPosition: 3x3 tiles of 100px each (300px total)
    backgroundSize: '300px 300px',
    backgroundPosition: `-${col * 100}px -${row * 100}px`
  }
}

onMounted(() => {
  shuffleBoard()
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #360cce;
  font-family: Arial, sans-serif;
  margin: 0;
}

/* Center the puzzle on the page */
#app {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}


.container {
  text-align: center;
  padding: 20px;
}

h1 {
  margin-bottom: 20px;
}

.top-bar {
  margin-bottom: 20px;
}

button {
  padding: 10px 20px;
  margin-top: 10px;
  cursor: pointer;
}

.board {
  /* keep puzzle small like before */
  width: 300px;
  height: 300px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 1fr);
  gap: 2px;
}


.tile {
  /* each tile size follows board size */
  border: 1px solid #333;
  cursor: pointer;
  position: relative;
  background-repeat: no-repeat;
  background-size: cover;
}

.tile span {
  position: absolute;
  top: 5px;
  left: 5px;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 2px 6px;
  border-radius: 4px;
  font-weight: bold;
}

.empty {
  background: white;
  border: 1px dashed #ccc;
}

.win-box {
  margin-top: 20px;
  background: white;
  padding: 20px;
  border-radius: 10px;
  width: 500px;
  max-width: 90%;
  margin-left: auto;
  margin-right: auto;
}
</style>

