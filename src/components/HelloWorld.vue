<template>
	<div id="puzzle-app">
		<h1>Photo Puzzle</h1>

		<section class="controls">
			<div class="photos">
				<label v-for="(src, i) in samplePhotos" :key="i" class="thumb">
					<input type="radio" name="photo" :value="src" v-model="selectedPhoto" />
					<img :src="src" :alt="`photo-${i}`" />
				</label>
				<label class="upload">
					<input type="file" accept="image/*" @change="onUpload" />
					<span>Upload your own photo</span>
				</label>
			</div>

			<div class="difficulty">
				<label>
					<input type="radio" value="3" v-model.number="gridSize" /> Easy 3×3
				</label>
				<label>
					<input type="radio" value="4" v-model.number="gridSize" /> Medium 4×4
				</label>
				<label>
					<input type="radio" value="5" v-model.number="gridSize" /> Hard 5×5
				</label>
			</div>

			<div class="actions">
				<button @click="startPuzzle">Start Puzzle</button>
				<button @click="shufflePuzzle">Shuffle</button>
				<button @click="resetPuzzle">Reset</button>
			</div>

			<div class="status">
				<div>Moves: <span class="counter">{{ moves }}</span></div>
				<div>Time: <span class="counter">{{ formattedTime }}</span></div>
				<div v-if="won" class="won">You solved it! 🎉</div>
			</div>
		</section>

		<section class="board-wrap">
			<div class="board" :style="boardStyle" ref="boardRef">
				<template v-for="(tile, idx) in tiles">
					<div
						v-if="!(tile.isEmpty && !showEmpty)"
						:key="tile.id"
						class="tile"
						:class="{ empty: tile.isEmpty }"
						:style="tileStyle(tile)"
						@click="onTileClick(idx)">
						<div v-if="!tile.isEmpty" class="tile-img" :style="tileImgStyle(tile)"></div>
					</div>
				</template>
			</div>
		</section>
	</div>
</template>

<script setup>
import { ref, reactive, computed, watch, onMounted, onBeforeUnmount } from 'vue'

const samplePhotos = [
	'https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=1200&q=80',
	'https://images.unsplash.com/photo-1477959858617-67f85cf4f1df?w=1200&q=80',
	'https://images.unsplash.com/photo-1448375240586-882707db888b?w=1200&q=80',
	'https://images.unsplash.com/photo-1505118380757-91f5f5632de0?w=1200&q=80',
	'https://images.unsplash.com/photo-1522383225653-ed111181a951?w=1200&q=80',
]

const boardRef = ref(null)
const selectedPhoto = ref(samplePhotos[0])
const uploadedPhoto = ref(null)
const gridSize = ref(3)
const tiles = ref([])
const moves = ref(0)
const timer = ref(0)
const intervalId = ref(null)
const started = ref(false)
const won = ref(false)
const showEmpty = ref(true)

const total = computed(() => gridSize.value * gridSize.value)

function makeTiles(size) {
	const count = size * size
	const arr = []
	for (let i = 0; i < count; i++) {
		arr.push({ id: i, originalIndex: i, isEmpty: i === count - 1 })
	}
	return arr
}

function setTiles(size) {
	tiles.value = makeTiles(size)
}

function startTimer() {
	stopTimer()
	timer.value = 0
	intervalId.value = setInterval(() => (timer.value += 1), 1000)
}

function stopTimer() {
	if (intervalId.value) {
		clearInterval(intervalId.value)
		intervalId.value = null
	}
}

function formatted(n) {
	const mm = String(Math.floor(n / 60)).padStart(2, '0')
	const ss = String(n % 60).padStart(2, '0')
	return `${mm}:${ss}`
}

const formattedTime = computed(() => formatted(timer.value))

function startPuzzle() {
	setTiles(gridSize.value)
	moves.value = 0
	started.value = true
	won.value = false
	startTimer()
	// Shuffle using valid moves to ensure solvable
	shuffleByMoves(200)
}

function resetPuzzle() {
	setTiles(gridSize.value)
	moves.value = 0
	timer.value = 0
	started.value = false
	won.value = false
	stopTimer()
}

function shuffleByMoves(n) {
	let lastMove = -1
	for (let i = 0; i < n; i++) {
		const emptyIndex = tiles.value.findIndex(t => t.isEmpty)
		const neighbors = getNeighborIndices(emptyIndex)
			.filter(x => x !== lastMove)
		const choice = neighbors[Math.floor(Math.random() * neighbors.length)]
		swapIndices(emptyIndex, choice)
		lastMove = emptyIndex
	}
}

function shufflePuzzle() {
	if (!started.value) startPuzzle()
	else shuffleByMoves(200)
}

function indexToRC(index) {
	const r = Math.floor(index / gridSize.value)
	const c = index % gridSize.value
	return { r, c }
}

function rcToIndex(r, c) {
	return r * gridSize.value + c
}

function getNeighborIndices(index) {
	const { r, c } = indexToRC(index)
	const arr = []
	if (r > 0) arr.push(rcToIndex(r - 1, c))
	if (r < gridSize.value - 1) arr.push(rcToIndex(r + 1, c))
	if (c > 0) arr.push(rcToIndex(r, c - 1))
	if (c < gridSize.value - 1) arr.push(rcToIndex(r, c + 1))
	return arr
}

function swapIndices(i1, i2) {
	const tmp = tiles.value[i1]
	tiles.value[i1] = tiles.value[i2]
	tiles.value[i2] = tmp
}

function onTileClick(index) {
	if (won.value) return
	const emptyIndex = tiles.value.findIndex(t => t.isEmpty)
	const neighbors = getNeighborIndices(emptyIndex)
	if (neighbors.includes(index)) {
		swapIndices(emptyIndex, index)
		moves.value += 1
		checkWin()
	}
}

function checkWin() {
	// win when every tile's originalIndex matches its current position index
	const ok = tiles.value.every((t, i) => t.originalIndex === i)
	if (ok) {
		won.value = true
		stopTimer()
	}
}

function onUpload(e) {
	const f = e.target.files && e.target.files[0]
	if (!f) return
	const reader = new FileReader()
	reader.onload = () => {
		uploadedPhoto.value = reader.result
		selectedPhoto.value = reader.result
	}
	reader.readAsDataURL(f)
}

watch(gridSize, () => {
	setTiles(gridSize.value)
})

onMounted(() => setTiles(gridSize.value))
onBeforeUnmount(() => stopTimer())

// Styles and computed helpers for layout
const boardStyle = computed(() => ({
	gridTemplateColumns: `repeat(${gridSize.value}, 1fr)`,
	gridTemplateRows: `repeat(${gridSize.value}, 1fr)`,
}))

function tileStyle(tile) {
	const idx = tiles.value.indexOf(tile)
	return {
		order: idx,
	}
}

function tileImgStyle(tile) {
	// compute background position based on tile.originalIndex
	const size = gridSize.value
	const orig = tile.originalIndex
	const or = Math.floor(orig / size)
	const oc = orig % size
	const px = (oc / (size - 1)) * 100 || 0
	const py = (or / (size - 1)) * 100 || 0

	const url = selectedPhoto.value
	return {
		backgroundImage: `url(${url})`,
		backgroundSize: `${size * 100}% ${size * 100}%`,
		backgroundPosition: `${(oc / (size - 1)) * 100}% ${(or / (size - 1)) * 100}%`,
	}
}

</script>

<style scoped>
#puzzle-app {
	padding: 24px;
	max-width: 1100px;
	margin: 0 auto;
	text-align: center;
}

.controls {
	display: grid;
	grid-template-columns: 1fr auto;
	gap: 12px;
	align-items: center;
}

.photos {
	display: flex;
	gap: 8px;
	align-items: center;
}
.thumb {
	display: inline-flex;
	flex-direction: column;
	align-items: center;
}
.thumb input { display: none }
.thumb img { width: 80px; height: 60px; object-fit: cover; border-radius: 6px; cursor: pointer; border: 2px solid transparent }
.thumb input:checked + img { border-color: var(--accent, #aa3bff) }
.upload input { display: block }

.difficulty { display:flex; gap:12px; align-items:center }
.actions { display:flex; gap:8px; }
.actions button { padding:8px 12px }
.status { display:flex; gap:12px; align-items:center }

.board-wrap { margin-top: 20px; display:flex; justify-content:center }
.board {
	display: grid;
	gap: 4px;
	width: min(720px, 90vw);
	aspect-ratio: 1 / 1;
	background: #2222;
	padding: 4px;
	box-sizing: border-box;
}
.tile {
	position: relative;
	background: #eee;
	min-width: 0;
	min-height: 0;
	display:flex;
	align-items:stretch;
	justify-content:stretch;
	cursor: pointer;
	user-select:none;
	overflow:hidden;
}
.tile.empty { background: #1112; cursor: default }
.tile-img {
	width:100%;
	height:100%;
	background-repeat: no-repeat;
	background-position: center;
	background-size: cover;
}

.won { color: green; font-weight: 600 }

</style>
