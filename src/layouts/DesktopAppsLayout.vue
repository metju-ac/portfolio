<script setup>
import { computed, ref, reactive, watchEffect, onBeforeUnmount } from 'vue'
import { useLocaleStore } from '@/stores/localeStore'

const emit = defineEmits()

const props = defineProps({
  entities: {
    type: Array,
    required: true
  }
})

const localEntities = ref([])

watchEffect(() => {
  localEntities.value = [...props.entities]
})

const desktopEntities = computed(() => {
  return localEntities.value.filter((entity) => entity.onDesktop)
})

// --- Grid configuration ---
// Icons are placed on a virtual grid. Each cell is cellWidth x cellHeight pixels.
// The grid origin (col=1, row=1) is offset from the top-left by GRID_OFFSET_X / GRID_OFFSET_Y.
// Cells are MAX_CELL_SIZE on large screens and shrink (down to MIN_CELL_*) so the whole
// layout fits on smaller viewports (e.g. 13" laptops). Anything that still doesn't fit
// is clamped to the visible desktop area.
const MAX_CELL_SIZE = 100 // px per grid cell on large screens
const MIN_CELL_WIDTH = 80 // never narrower than an icon
const MIN_CELL_HEIGHT = 75 // never shorter than a single-line icon
const GRID_OFFSET_X = 20 // px from left edge to col-1
const GRID_OFFSET_Y = 20 // px from top edge to row-1
const TASKBAR_HEIGHT = 32
const ICON_WIDTH = 80
const ICON_HEIGHT = 75

// --- Static desktop image (non-interactive, spans 2x2 grid cells) ---
const DESKTOP_IMAGE = {
  src: '/img/fuck-putin.webp',
  col: 17,
  row: 2,
  spanCols: 2,
  spanRows: 2
}

// --- Viewport tracking ---
const viewportWidth = ref(window.innerWidth)
const viewportHeight = ref(window.innerHeight)
const desktopHeight = computed(() => viewportHeight.value - TASKBAR_HEIGHT)

const onResize = () => {
  viewportWidth.value = window.innerWidth
  viewportHeight.value = window.innerHeight
}
window.addEventListener('resize', onResize)

// Largest cell size (<= MAX_CELL_SIZE) such that an item whose last cell starts at
// `cellsBefore` cells from the origin and extends `extraPx` beyond that still fits.
const fitCellSize = (available, offset, cellsBefore, extraPx, minSize) => {
  if (cellsBefore <= 0) return MAX_CELL_SIZE
  const size = Math.floor((available - offset - extraPx) / cellsBefore)
  return Math.max(minSize, Math.min(MAX_CELL_SIZE, size))
}

const cellWidth = computed(() => {
  const maxIconCol = Math.max(1, ...Object.values(iconGridPos).map((p) => p.col))
  return Math.min(
    fitCellSize(viewportWidth.value, GRID_OFFSET_X, maxIconCol - 1, ICON_WIDTH, MIN_CELL_WIDTH),
    fitCellSize(viewportWidth.value, GRID_OFFSET_X, DESKTOP_IMAGE.col - 1 + DESKTOP_IMAGE.spanCols, 0, MIN_CELL_WIDTH)
  )
})

const cellHeight = computed(() => {
  const maxIconRow = Math.max(1, ...Object.values(iconGridPos).map((p) => p.row))
  return Math.min(
    fitCellSize(desktopHeight.value, GRID_OFFSET_Y, maxIconRow - 1, ICON_HEIGHT, MIN_CELL_HEIGHT),
    fitCellSize(desktopHeight.value, GRID_OFFSET_Y, DESKTOP_IMAGE.row - 1 + DESKTOP_IMAGE.spanRows, 0, MIN_CELL_HEIGHT)
  )
})

// Keep an element of the given size fully inside the desktop area
const clampToDesktop = (left, top, width, height) => ({
  left: Math.max(0, Math.min(left, viewportWidth.value - width)),
  top: Math.max(0, Math.min(top, desktopHeight.value - height))
})

const desktopImageStyle = computed(() => {
  const width = DESKTOP_IMAGE.spanCols * cellWidth.value
  const height = DESKTOP_IMAGE.spanRows * cellHeight.value
  const px = clampToDesktop(GRID_OFFSET_X + (DESKTOP_IMAGE.col - 1) * cellWidth.value, GRID_OFFSET_Y + (DESKTOP_IMAGE.row - 1) * cellHeight.value, width, height)
  return {
    position: 'absolute',
    left: px.left + 'px',
    top: px.top + 'px',
    width: width + 'px',
    height: height + 'px',
    pointerEvents: 'none'
  }
})

const gridToPixel = (col, row) => ({
  left: GRID_OFFSET_X + (col - 1) * cellWidth.value,
  top: GRID_OFFSET_Y + (row - 1) * cellHeight.value
})

const pixelToGrid = (left, top) => ({
  col: Math.max(1, Math.round((left - GRID_OFFSET_X) / cellWidth.value) + 1),
  row: Math.max(1, Math.round((top - GRID_OFFSET_Y) / cellHeight.value) + 1)
})

// Number of grid cells where an icon is fully visible
const gridBounds = computed(() => ({
  maxCol: Math.max(1, Math.floor((viewportWidth.value - GRID_OFFSET_X - ICON_WIDTH) / cellWidth.value) + 1),
  maxRow: Math.max(1, Math.floor((desktopHeight.value - GRID_OFFSET_Y - ICON_HEIGHT) / cellHeight.value) + 1)
}))

// Grid cells covered by the (possibly clamped) desktop image
const imageCells = computed(() => {
  const start = pixelToGrid(parseFloat(desktopImageStyle.value.left), parseFloat(desktopImageStyle.value.top))
  const cells = new Set()
  for (let c = start.col; c < start.col + DESKTOP_IMAGE.spanCols; c++) {
    for (let r = start.row; r < start.row + DESKTOP_IMAGE.spanRows; r++) cells.add(`${c},${r}`)
  }
  return cells
})

// --- Runtime icon grid positions (not persisted, reset on reload) ---
// Each entry: { col, row } — the icon's preferred cell
const iconGridPos = reactive({})

watchEffect(() => {
  desktopEntities.value.forEach((entity) => {
    if (!iconGridPos[entity.id]) {
      iconGridPos[entity.id] = {
        col: entity.desktopGridPos?.col ?? 1,
        row: entity.desktopGridPos?.row ?? 1
      }
    }
  })
})

// Where each icon is actually shown. Icons whose preferred cell is off-screen (small
// viewport) are moved to the nearest free visible cell instead of overlapping others.
const displayGridPos = computed(() => {
  const { maxCol, maxRow } = gridBounds.value
  const taken = new Set(imageCells.value)
  const result = {}
  const overflow = []

  Object.entries(iconGridPos).forEach(([id, pos]) => {
    const key = `${pos.col},${pos.row}`
    if (pos.col <= maxCol && pos.row <= maxRow && !taken.has(key)) {
      taken.add(key)
      result[id] = pos
    } else {
      overflow.push([id, pos])
    }
  })

  // Place overflowing icons in reading order so their relative arrangement is kept
  overflow.sort(([, a], [, b]) => a.row - b.row || a.col - b.col)
  overflow.forEach(([id, pos]) => {
    let best = null
    let bestDist = Infinity
    for (let c = 1; c <= maxCol; c++) {
      for (let r = 1; r <= maxRow; r++) {
        if (taken.has(`${c},${r}`)) continue
        const dist = (c - pos.col) ** 2 + (r - pos.row) ** 2
        if (dist < bestDist) {
          bestDist = dist
          best = { col: c, row: r }
        }
      }
    }
    // No free cell at all: fall back to the preferred cell (clamped when rendered)
    result[id] = best ?? pos
    if (best) taken.add(`${best.col},${best.row}`)
  })

  return result
})

const getIconStyle = (entity) => {
  const pos = displayGridPos.value[entity.id]
  if (!pos) return { position: 'absolute', top: '20px', left: '20px' }

  // During drag, use live pixel position for smooth movement
  if (dragEntityId.value === entity.id && dragLivePos.value) {
    return {
      position: 'absolute',
      top: dragLivePos.value.top + 'px',
      left: dragLivePos.value.left + 'px'
    }
  }

  const grid = gridToPixel(pos.col, pos.row)
  const px = clampToDesktop(grid.left, grid.top, ICON_WIDTH, ICON_HEIGHT)
  return {
    position: 'absolute',
    top: px.top + 'px',
    left: px.left + 'px'
  }
}

// --- Drag state ---
const DRAG_THRESHOLD = 5 // pixels before a mousedown counts as a drag
const dragEntityId = ref(null)
const dragStartMouseX = ref(0)
const dragStartMouseY = ref(0)
const dragStartPixelLeft = ref(0)
const dragStartPixelTop = ref(0)
const hasDragged = ref(false)
const dragLivePos = ref(null) // live pixel position during drag

const startDrag = (event, entity) => {
  if (event.button !== 0) return

  const grid = gridToPixel(displayGridPos.value[entity.id]?.col ?? 1, displayGridPos.value[entity.id]?.row ?? 1)
  const startPx = clampToDesktop(grid.left, grid.top, ICON_WIDTH, ICON_HEIGHT)

  dragEntityId.value = entity.id
  dragStartMouseX.value = event.clientX
  dragStartMouseY.value = event.clientY
  dragStartPixelLeft.value = startPx.left
  dragStartPixelTop.value = startPx.top
  hasDragged.value = false
  dragLivePos.value = null

  document.addEventListener('mousemove', onDrag)
  document.addEventListener('mouseup', stopDrag)
}

const onDrag = (event) => {
  if (!dragEntityId.value) return

  const deltaX = event.clientX - dragStartMouseX.value
  const deltaY = event.clientY - dragStartMouseY.value

  if (!hasDragged.value && Math.abs(deltaX) < DRAG_THRESHOLD && Math.abs(deltaY) < DRAG_THRESHOLD) {
    return
  }
  hasDragged.value = true

  // Clamp live position to desktop bounds
  dragLivePos.value = clampToDesktop(dragStartPixelLeft.value + deltaX, dragStartPixelTop.value + deltaY, ICON_WIDTH, ICON_HEIGHT)
}

const stopDrag = () => {
  document.removeEventListener('mousemove', onDrag)
  document.removeEventListener('mouseup', stopDrag)

  if (hasDragged.value && dragEntityId.value && dragLivePos.value) {
    // Snap to nearest grid cell
    const snapped = pixelToGrid(dragLivePos.value.left, dragLivePos.value.top)

    // Clamp to max grid size based on desktop dimensions
    const { maxCol, maxRow } = gridBounds.value
    snapped.col = Math.min(snapped.col, maxCol)
    snapped.row = Math.min(snapped.row, maxRow)

    // Prevent overlap: only move if no other icon occupies the target cell
    const isOccupied = Object.entries(displayGridPos.value).some(([id, pos]) => id !== dragEntityId.value && pos.col === snapped.col && pos.row === snapped.row)

    // Also check if target cell overlaps with the static desktop image
    const isOnImage = imageCells.value.has(`${snapped.col},${snapped.row}`)

    if (!isOccupied && !isOnImage) {
      iconGridPos[dragEntityId.value] = snapped
    }
  }

  dragLivePos.value = null

  // Small delay so click/dblclick handlers can check hasDragged
  setTimeout(() => {
    dragEntityId.value = null
  }, 0)
}

// --- Click / double-click handling ---
const toggleEffect = (selectedEntity) => {
  if (hasDragged.value) return
  localEntities.value.forEach((entity) => {
    entity.isActive = entity.id === selectedEntity.id
  })
}

const removeFilterAndToggle = (entity) => {
  if (hasDragged.value) return
  localEntities.value.forEach((e) => {
    e.isActive = false
  })
  if (entity.isExternalLink && entity.url) {
    window.open(entity.url, '_blank', 'noopener,noreferrer')
  } else {
    emit('toggle-' + entity.id)
  }
}

// Detect if the user is on a mobile device
const isMobile = ref(false)

if (typeof window !== 'undefined') {
  isMobile.value = /Mobi|Android/i.test(navigator.userAgent)
}

// Locale management
const localeStore = useLocaleStore()

const getLocalizedTitle = (entity) => {
  return entity.title[localeStore.currentLocale] || entity.title['en']
}

// If click occurs somewhere else, remove the active state
const onWindowClick = (e) => {
  if (!e.target.closest('.desktop-icon')) {
    localEntities.value.forEach((entity) => {
      entity.isActive = false
    })
  }
}

window.addEventListener('click', onWindowClick)

onBeforeUnmount(() => {
  window.removeEventListener('click', onWindowClick)
  window.removeEventListener('resize', onResize)
  document.removeEventListener('mousemove', onDrag)
  document.removeEventListener('mouseup', stopDrag)
})
</script>

<template>
  <section class="absolute top-0 left-0 w-full h-full">
    <img :src="DESKTOP_IMAGE.src" alt="" :style="desktopImageStyle" draggable="false" class="object-contain" />
    <button
      v-for="entity in desktopEntities"
      :key="entity.id"
      class="desktop-icon flex flex-col gap-2 items-center cursor-pointer"
      :style="getIconStyle(entity)"
      @mousedown="startDrag($event, entity)"
      @click="isMobile ? removeFilterAndToggle(entity) : toggleEffect(entity)"
      @dblclick="!isMobile && removeFilterAndToggle(entity)"
      :class="{ active: entity.isActive }"
    >
      <img
        class="w-11 h-11 pointer-events-none"
        :style="{
          ...entity.imageStyle,
          filter: entity.isActive ? 'opacity(0.5)' : 'opacity(1)'
        }"
        :src="entity.imgSrc"
        :alt="getLocalizedTitle(entity)"
        draggable="false"
      />
      <p
        class="text-white text-xs font-normal py-px px-1 text-center pointer-events-none"
        :style="{
          ...entity.textStyle,
          backgroundColor: entity.isActive ? '#0B61FF' : 'transparent',
          textShadow: entity.isActive ? 'none' : '0px 1px 1px rgba(1, 1, 1, 1), 0px 0px 4px #000'
        }"
      >
        {{ getLocalizedTitle(entity) }}
      </p>
    </button>
  </section>
</template>

<style scoped>
.desktop-icon {
  width: 80px;
  user-select: none;
}
</style>
