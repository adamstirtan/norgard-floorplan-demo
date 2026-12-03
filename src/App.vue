<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

type Edge = 'top' | 'right' | 'bottom' | 'left'
type OpeningKind = 'door' | 'window'

interface Room {
  id: string
  name: string
  code: string
  x: number
  y: number
  width: number
  height: number
  damage: string
  moisture: string
  status: string
  equipment: string
}

interface Opening {
  id: string
  roomId: string
  kind: OpeningKind
  edge: Edge
  offset: number
  length: number
}

interface FloorPlan {
  id: string
  name: string
  unit: 'ft'
  width: number
  height: number
  rooms: Room[]
  openings: Opening[]
}

const storageKey = 'norgard-custom-floorplan-demo'
const pxPerFt = 18
const snapStep = 0.5
const snapThreshold = 0.35

function samplePlan(): FloorPlan {
  return {
    id: 'job-nr-1048-main-floor',
    name: 'Main floor',
    unit: 'ft',
    width: 64,
    height: 44,
    rooms: [
      { id: 'entry', name: 'Entry', code: 'ENTRY', x: 2, y: 2, width: 12, height: 10, damage: 'No damage noted', moisture: 'Dry', status: 'Monitor', equipment: 'None' },
      { id: 'living', name: 'Living room', code: 'LIV', x: 14, y: 2, width: 20, height: 16, damage: 'Wet carpet edge', moisture: '14%', status: 'Drying', equipment: '2 air movers' },
      { id: 'kitchen', name: 'Kitchen', code: 'KIT', x: 34, y: 2, width: 24, height: 16, damage: 'Supply line leak', moisture: '18%', status: 'Drying', equipment: '1 dehumidifier, 3 air movers' },
      { id: 'hallway', name: 'Hallway', code: 'HALL', x: 2, y: 12, width: 12, height: 8, damage: 'Moisture at baseboard', moisture: '16%', status: 'Drying', equipment: '1 air mover' },
      { id: 'bathroom', name: 'Bathroom', code: 'BATH', x: 14, y: 18, width: 12, height: 10, damage: 'Wet subfloor at vanity', moisture: '22%', status: 'Needs check', equipment: '1 dehumidifier' },
      { id: 'bedroom', name: 'Bedroom', code: 'BED', x: 26, y: 18, width: 18, height: 10, damage: 'No damage noted', moisture: 'Dry', status: 'Monitor', equipment: 'None' },
      { id: 'laundry', name: 'Laundry', code: 'LAUN', x: 44, y: 18, width: 14, height: 10, damage: 'Source area', moisture: '20%', status: 'Drying', equipment: '1 dehumidifier, 2 air movers' },
    ],
    openings: [
      { id: 'front-door', roomId: 'entry', kind: 'door', edge: 'top', offset: 4, length: 3 },
      { id: 'living-window', roomId: 'living', kind: 'window', edge: 'top', offset: 6, length: 6 },
      { id: 'kitchen-window', roomId: 'kitchen', kind: 'window', edge: 'top', offset: 8, length: 6 },
      { id: 'kitchen-side-window', roomId: 'kitchen', kind: 'window', edge: 'right', offset: 5, length: 5 },
      { id: 'bath-door', roomId: 'bathroom', kind: 'door', edge: 'top', offset: 4, length: 2.5 },
      { id: 'laundry-door', roomId: 'laundry', kind: 'door', edge: 'top', offset: 5, length: 3 },
    ],
  }
}

const plan = ref<FloorPlan>(samplePlan())
const selectedRoomId = ref('kitchen')
const savedAt = ref('Not saved yet')
const saveMessage = ref('Sample plan loaded. Drag rooms to snap them together. Hold Shift to disable snapping.')
const previewImage = ref('')
const svgRef = ref<SVGSVGElement | null>(null)
const fileInput = ref<HTMLInputElement | null>(null)
const guides = ref<{ x?: number; y?: number }>({})

type DragState = {
  mode: 'move' | 'resize'
  roomId: string
  startX: number
  startY: number
  orig: Room
}
const drag = ref<DragState | null>(null)

const selectedRoom = computed(() => plan.value.rooms.find((room) => room.id === selectedRoomId.value) ?? plan.value.rooms[0])
const selectedOpenings = computed(() => plan.value.openings.filter((opening) => opening.roomId === selectedRoom.value?.id))
const dryingCount = computed(() => plan.value.rooms.filter((room) => room.status === 'Drying').length)
const needsCheckCount = computed(() => plan.value.rooms.filter((room) => room.status === 'Needs check').length)
const jsonSizeKb = computed(() => Math.max(1, Math.round(JSON.stringify(plan.value).length / 1024)))
const viewBox = computed(() => `0 0 ${plan.value.width * pxPerFt} ${plan.value.height * pxPerFt}`)

function clamp(value: number, min: number, max: number) {
  return Math.min(max, Math.max(min, value))
}

function roundTo(value: number, step: number) {
  return Math.round(value / step) * step
}

function fmt(value: number) {
  return Number.isInteger(value) ? String(value) : value.toFixed(1)
}

function roomFill(room: Room) {
  if (room.status === 'Drying') return '#dbeafe'
  if (room.status === 'Needs check') return '#fef3c7'
  return '#f1f5f9'
}

function roomStroke(room: Room) {
  return room.id === selectedRoomId.value ? '#2563eb' : '#334155'
}

function pointerToPlan(event: PointerEvent) {
  const svg = svgRef.value
  if (!svg) return { x: 0, y: 0 }
  const rect = svg.getBoundingClientRect()
  return {
    x: ((event.clientX - rect.left) / rect.width) * plan.value.width,
    y: ((event.clientY - rect.top) / rect.height) * plan.value.height,
  }
}

function snapAxis(value: number, candidates: number[], disableSnap: boolean) {
  if (disableSnap) return { value: roundTo(value, 0.1), guide: undefined as number | undefined }
  let best: number | undefined
  let bestDistance = snapThreshold
  for (const candidate of candidates) {
    const distance = Math.abs(candidate - value)
    if (distance <= bestDistance) {
      best = candidate
      bestDistance = distance
    }
  }
  if (best !== undefined) return { value: best, guide: best }
  return { value: roundTo(value, snapStep), guide: undefined as number | undefined }
}

function startDrag(event: PointerEvent, room: Room, mode: 'move' | 'resize') {
  event.preventDefault()
  selectedRoomId.value = room.id
  const point = pointerToPlan(event)
  drag.value = { mode, roomId: room.id, startX: point.x, startY: point.y, orig: { ...room } }
}

function onPointerMove(event: PointerEvent) {
  if (!drag.value) return
  const room = plan.value.rooms.find((item) => item.id === drag.value?.roomId)
  if (!room) return
  const point = pointerToPlan(event)
  const dx = point.x - drag.value.startX
  const dy = point.y - drag.value.startY
  const disableSnap = event.shiftKey
  const others = plan.value.rooms.filter((item) => item.id !== room.id)
  guides.value = {}

  if (drag.value.mode === 'move') {
    const rawX = drag.value.orig.x + dx
    const rawY = drag.value.orig.y + dy
    const xCandidates = others.flatMap((other) => [other.x, other.x + other.width, other.x - room.width, other.x + other.width - room.width])
    const yCandidates = others.flatMap((other) => [other.y, other.y + other.height, other.y - room.height, other.y + other.height - room.height])
    const snappedX = snapAxis(rawX, xCandidates, disableSnap)
    const snappedY = snapAxis(rawY, yCandidates, disableSnap)
    room.x = clamp(snappedX.value, 0, plan.value.width - room.width)
    room.y = clamp(snappedY.value, 0, plan.value.height - room.height)
    if (snappedX.guide !== undefined) guides.value.x = snappedX.guide === room.x ? room.x : room.x + room.width
    if (snappedY.guide !== undefined) guides.value.y = snappedY.guide === room.y ? room.y : room.y + room.height
  } else {
    const rawRight = drag.value.orig.x + drag.value.orig.width + dx
    const rawBottom = drag.value.orig.y + drag.value.orig.height + dy
    const xCandidates = others.flatMap((other) => [other.x, other.x + other.width])
    const yCandidates = others.flatMap((other) => [other.y, other.y + other.height])
    const snappedRight = snapAxis(rawRight, xCandidates, disableSnap)
    const snappedBottom = snapAxis(rawBottom, yCandidates, disableSnap)
    room.width = clamp(snappedRight.value - room.x, 4, plan.value.width - room.x)
    room.height = clamp(snappedBottom.value - room.y, 4, plan.value.height - room.y)
    if (snappedRight.guide !== undefined) guides.value.x = room.x + room.width
    if (snappedBottom.guide !== undefined) guides.value.y = room.y + room.height
  }
}

function endDrag() {
  drag.value = null
  guides.value = {}
}

function updateRoomNumber(field: 'x' | 'y' | 'width' | 'height', value: string) {
  const room = selectedRoom.value
  if (!room) return
  const parsed = Number(value)
  if (!Number.isFinite(parsed)) return
  if (field === 'width') room.width = clamp(parsed, 4, plan.value.width - room.x)
  else if (field === 'height') room.height = clamp(parsed, 4, plan.value.height - room.y)
  else if (field === 'x') room.x = clamp(parsed, 0, plan.value.width - room.width)
  else room.y = clamp(parsed, 0, plan.value.height - room.height)
}

function addRoom() {
  const count = plan.value.rooms.length + 1
  const room: Room = {
    id: `room-${Date.now()}`,
    name: `Room ${count}`,
    code: `R${count}`,
    x: 4,
    y: 32,
    width: 12,
    height: 8,
    damage: 'Not assessed',
    moisture: 'Not recorded',
    status: 'Monitor',
    equipment: 'None',
  }
  plan.value.rooms.push(room)
  selectedRoomId.value = room.id
}

function deleteSelectedRoom() {
  if (!selectedRoom.value || plan.value.rooms.length <= 1) return
  const id = selectedRoom.value.id
  plan.value.rooms = plan.value.rooms.filter((room) => room.id !== id)
  plan.value.openings = plan.value.openings.filter((opening) => opening.roomId !== id)
  selectedRoomId.value = plan.value.rooms[0].id
}

function addOpening(kind: OpeningKind) {
  const room = selectedRoom.value
  if (!room) return
  plan.value.openings.push({
    id: `${kind}-${Date.now()}`,
    roomId: room.id,
    kind,
    edge: 'top',
    offset: 2,
    length: kind === 'door' ? 3 : 4,
  })
}

function deleteOpening(id: string) {
  plan.value.openings = plan.value.openings.filter((opening) => opening.id !== id)
}

function openingGeometry(opening: Opening) {
  const room = plan.value.rooms.find((item) => item.id === opening.roomId)
  if (!room) return { x1: 0, y1: 0, x2: 0, y2: 0 }
  const offset = clamp(opening.offset, 0, (opening.edge === 'top' || opening.edge === 'bottom' ? room.width : room.height) - opening.length)
  if (opening.edge === 'top') return { x1: room.x + offset, y1: room.y, x2: room.x + offset + opening.length, y2: room.y }
  if (opening.edge === 'bottom') return { x1: room.x + offset, y1: room.y + room.height, x2: room.x + offset + opening.length, y2: room.y + room.height }
  if (opening.edge === 'left') return { x1: room.x, y1: room.y + offset, x2: room.x, y2: room.y + offset + opening.length }
  return { x1: room.x + room.width, y1: room.y + offset, x2: room.x + room.width, y2: room.y + offset + opening.length }
}

function doorArc(opening: Opening) {
  const room = plan.value.rooms.find((item) => item.id === opening.roomId)
  if (!room) return ''
  const g = openingGeometry(opening)
  const x1 = g.x1 * pxPerFt
  const y1 = g.y1 * pxPerFt
  const x2 = g.x2 * pxPerFt
  const y2 = g.y2 * pxPerFt
  const r = opening.length * pxPerFt
  if (opening.edge === 'top') return `M ${x1} ${y1} L ${x2} ${y2} A ${r} ${r} 0 0 1 ${x1} ${y1 + r}`
  if (opening.edge === 'bottom') return `M ${x1} ${y1} L ${x2} ${y2} A ${r} ${r} 0 0 0 ${x1} ${y1 - r}`
  if (opening.edge === 'left') return `M ${x1} ${y1} L ${x2} ${y2} A ${r} ${r} 0 0 0 ${x1 + r} ${y1}`
  return `M ${x1} ${y1} L ${x2} ${y2} A ${r} ${r} 0 0 1 ${x1 - r} ${y1}`
}

function persist() {
  localStorage.setItem(storageKey, JSON.stringify(plan.value))
  savedAt.value = new Date().toLocaleTimeString('en-CA', { hour: 'numeric', minute: '2-digit' })
  saveMessage.value = 'Saved to the job record in this demo browser storage.'
}

function resetSample() {
  plan.value = samplePlan()
  selectedRoomId.value = 'kitchen'
  localStorage.removeItem(storageKey)
  savedAt.value = 'Not saved yet'
  saveMessage.value = 'Sample plan reset.'
}

function downloadBlob(blob: Blob, filename: string) {
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = filename
  link.click()
  URL.revokeObjectURL(url)
}

function exportJson() {
  downloadBlob(new Blob([JSON.stringify(plan.value, null, 2)], { type: 'application/json' }), 'norgard-floor-plan.json')
}

function importJson(event: Event) {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  if (!file) return
  file.text().then((text) => {
    const parsed = JSON.parse(text) as FloorPlan
    if (!Array.isArray(parsed.rooms) || !Array.isArray(parsed.openings)) throw new Error('Invalid plan')
    plan.value = parsed
    selectedRoomId.value = parsed.rooms[0]?.id ?? ''
    saveMessage.value = 'Imported floor plan JSON.'
  }).catch(() => {
    saveMessage.value = 'That file is not a valid floor plan JSON.'
  }).finally(() => {
    input.value = ''
  })
}

async function renderPng() {
  const svg = svgRef.value
  if (!svg) return ''
  const clone = svg.cloneNode(true) as SVGSVGElement
  clone.setAttribute('xmlns', 'http://www.w3.org/2000/svg')
  clone.setAttribute('width', String(plan.value.width * pxPerFt * 2))
  clone.setAttribute('height', String(plan.value.height * pxPerFt * 2))
  clone.querySelectorAll('[data-export-hide="true"]').forEach((node) => node.remove())
  const text = new XMLSerializer().serializeToString(clone)
  const blob = new Blob([text], { type: 'image/svg+xml;charset=utf-8' })
  const url = URL.createObjectURL(blob)
  try {
    const image = new Image()
    await new Promise<void>((resolve, reject) => {
      image.onload = () => resolve()
      image.onerror = () => reject(new Error('Image render failed'))
      image.src = url
    })
    const canvas = document.createElement('canvas')
    canvas.width = plan.value.width * pxPerFt * 2
    canvas.height = plan.value.height * pxPerFt * 2
    const context = canvas.getContext('2d')
    if (!context) return ''
    context.fillStyle = '#ffffff'
    context.fillRect(0, 0, canvas.width, canvas.height)
    context.drawImage(image, 0, 0, canvas.width, canvas.height)
    return canvas.toDataURL('image/png')
  } finally {
    URL.revokeObjectURL(url)
  }
}

async function exportPng() {
  const dataUrl = await renderPng()
  if (!dataUrl) return
  const link = document.createElement('a')
  link.href = dataUrl
  link.download = 'norgard-floor-plan.png'
  link.click()
}

async function openPreview() {
  previewImage.value = await renderPng()
}

onMounted(() => {
  window.addEventListener('pointermove', onPointerMove)
  window.addEventListener('pointerup', endDrag)
  const saved = localStorage.getItem(storageKey)
  if (!saved) return
  try {
    const parsed = JSON.parse(saved) as FloorPlan
    if (Array.isArray(parsed.rooms) && Array.isArray(parsed.openings)) {
      plan.value = parsed
      selectedRoomId.value = parsed.rooms[0]?.id ?? ''
      savedAt.value = 'Loaded from demo storage'
      saveMessage.value = 'Loaded the last saved demo plan.'
    }
  } catch {
    localStorage.removeItem(storageKey)
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('pointermove', onPointerMove)
  window.removeEventListener('pointerup', endDrag)
})
</script>

<template>
  <div class="app-shell">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-mark">N</div>
        <div>
          <strong>Norgard Restoration</strong>
          <span>Job management</span>
        </div>
      </div>
      <nav>
        <a class="active" href="#">Jobs</a>
        <a href="#">Customers</a>
        <a href="#">Schedule</a>
        <a href="#">Documents</a>
        <a href="#">Reports</a>
      </nav>
      <div class="sidebar-note">Demo only. Sample job data, no customer records.</div>
    </aside>

    <main class="main">
      <header class="job-header">
        <div>
          <p class="eyebrow">Job details</p>
          <h1>NR-1048 · 123 Example Street</h1>
          <p class="subhead">Burlington · Water loss · Emergency drying</p>
        </div>
        <div class="job-meta">
          <span class="status-pill">Emergency</span>
          <span>Customer: Sample Homeowner</span>
          <span>Adjuster: Sample Adjuster</span>
        </div>
      </header>

      <div class="tabs" aria-label="Job sections">
        <button type="button">Overview</button>
        <button type="button" class="active">Floor plan</button>
        <button type="button">Photos</button>
        <button type="button">Documents</button>
        <button type="button">Field reports</button>
      </div>

      <section class="content-grid">
        <div class="plan-card">
          <div class="card-header">
            <div>
              <h2>Main floor plan</h2>
              <p>Custom room editor. Rooms snap together. Hold Shift to disable snapping.</p>
            </div>
            <div class="actions">
              <button type="button" @click="openPreview">Preview</button>
              <button type="button" class="primary" @click="persist">Save to job</button>
              <button type="button" @click="exportPng">Export PNG</button>
              <button type="button" @click="exportJson">Export JSON</button>
              <button type="button" @click="fileInput?.click()">Import JSON</button>
              <button type="button" @click="resetSample">Reset sample</button>
              <input ref="fileInput" type="file" accept="application/json" hidden @change="importJson" />
            </div>
          </div>

          <div class="editor-toolbar">
            <button type="button" @click="addRoom">Add room</button>
            <button type="button" @click="addOpening('door')">Add door</button>
            <button type="button" @click="addOpening('window')">Add window</button>
            <button type="button" @click="deleteSelectedRoom">Delete room</button>
            <span>Grid: 1 ft minor, 5 ft major. Snap: 0.5 ft and room edges.</span>
          </div>

          <div class="editor-frame">
            <svg ref="svgRef" class="floor-svg" :viewBox="viewBox" role="img" aria-label="Editable floor plan">
              <defs>
                <pattern id="minor-grid" :width="pxPerFt" :height="pxPerFt" patternUnits="userSpaceOnUse">
                  <path :d="`M ${pxPerFt} 0 L 0 0 0 ${pxPerFt}`" fill="none" stroke="#e2e8f0" stroke-width="1" />
                </pattern>
                <pattern id="major-grid" :width="pxPerFt * 5" :height="pxPerFt * 5" patternUnits="userSpaceOnUse">
                  <path :d="`M ${pxPerFt * 5} 0 L 0 0 0 ${pxPerFt * 5}`" fill="none" stroke="#cbd5e1" stroke-width="1.5" />
                </pattern>
              </defs>
              <rect x="0" y="0" :width="plan.width * pxPerFt" :height="plan.height * pxPerFt" fill="#ffffff" />
              <rect x="0" y="0" :width="plan.width * pxPerFt" :height="plan.height * pxPerFt" fill="url(#minor-grid)" />
              <rect x="0" y="0" :width="plan.width * pxPerFt" :height="plan.height * pxPerFt" fill="url(#major-grid)" />

              <g v-for="room in plan.rooms" :key="room.id">
                <rect
                  :x="room.x * pxPerFt"
                  :y="room.y * pxPerFt"
                  :width="room.width * pxPerFt"
                  :height="room.height * pxPerFt"
                  :fill="roomFill(room)"
                  :stroke="roomStroke(room)"
                  :stroke-width="room.id === selectedRoomId ? 4 : 3"
                  rx="4"
                  class="room-rect"
                  @pointerdown="startDrag($event, room, 'move')"
                />
                <text :x="(room.x + room.width / 2) * pxPerFt" :y="(room.y + room.height / 2 - 0.4) * pxPerFt" text-anchor="middle" class="room-name">{{ room.name }}</text>
                <text :x="(room.x + room.width / 2) * pxPerFt" :y="(room.y + room.height / 2 + 0.9) * pxPerFt" text-anchor="middle" class="room-dims">{{ fmt(room.width) }} × {{ fmt(room.height) }} ft</text>
                <g v-if="room.id === selectedRoomId" data-export-hide="true">
                  <line :x1="room.x * pxPerFt" :y1="(room.y - 0.7) * pxPerFt" :x2="(room.x + room.width) * pxPerFt" :y2="(room.y - 0.7) * pxPerFt" stroke="#2563eb" stroke-width="2" />
                  <text :x="(room.x + room.width / 2) * pxPerFt" :y="(room.y - 1) * pxPerFt" text-anchor="middle" class="dim-label">{{ fmt(room.width) }} ft</text>
                  <line :x1="(room.x - 0.7) * pxPerFt" :y1="room.y * pxPerFt" :x2="(room.x - 0.7) * pxPerFt" :y2="(room.y + room.height) * pxPerFt" stroke="#2563eb" stroke-width="2" />
                  <text :x="(room.x - 1.1) * pxPerFt" :y="(room.y + room.height / 2) * pxPerFt" text-anchor="middle" class="dim-label" :transform="`rotate(-90 ${(room.x - 1.1) * pxPerFt} ${(room.y + room.height / 2) * pxPerFt})`">{{ fmt(room.height) }} ft</text>
                  <rect :x="(room.x + room.width) * pxPerFt - 9" :y="(room.y + room.height) * pxPerFt - 9" width="18" height="18" rx="4" fill="#2563eb" class="resize-handle" @pointerdown="startDrag($event, room, 'resize')" />
                </g>
              </g>

              <g v-for="opening in plan.openings" :key="opening.id">
                <line
                  :x1="openingGeometry(opening).x1 * pxPerFt"
                  :y1="openingGeometry(opening).y1 * pxPerFt"
                  :x2="openingGeometry(opening).x2 * pxPerFt"
                  :y2="openingGeometry(opening).y2 * pxPerFt"
                  :stroke="opening.kind === 'window' ? '#0284c7' : '#f59e0b'"
                  :stroke-width="opening.kind === 'window' ? 8 : 6"
                  stroke-linecap="round"
                />
                <path v-if="opening.kind === 'door'" :d="doorArc(opening)" fill="none" stroke="#f59e0b" stroke-width="2" stroke-dasharray="5 4" />
              </g>

              <line v-if="guides.x !== undefined" data-export-hide="true" :x1="guides.x * pxPerFt" y1="0" :x2="guides.x * pxPerFt" :y2="plan.height * pxPerFt" stroke="#ef4444" stroke-width="2" stroke-dasharray="6 5" />
              <line v-if="guides.y !== undefined" data-export-hide="true" x1="0" :y1="guides.y * pxPerFt" :x2="plan.width * pxPerFt" :y2="guides.y * pxPerFt" stroke="#ef4444" stroke-width="2" stroke-dasharray="6 5" />
            </svg>
          </div>

          <div class="save-bar">
            <span>{{ saveMessage }}</span>
            <span>Last saved: {{ savedAt }}</span>
          </div>
        </div>

        <aside class="rail">
          <section v-if="selectedRoom" class="rail-card">
            <h2>Selected room</h2>
            <div class="form-grid">
              <label>Name<input v-model="selectedRoom.name" /></label>
              <label>Code<input v-model="selectedRoom.code" /></label>
              <label>X (ft)<input type="number" step="0.5" :value="selectedRoom.x" @input="updateRoomNumber('x', ($event.target as HTMLInputElement).value)" /></label>
              <label>Y (ft)<input type="number" step="0.5" :value="selectedRoom.y" @input="updateRoomNumber('y', ($event.target as HTMLInputElement).value)" /></label>
              <label>Width (ft)<input type="number" step="0.5" min="4" :value="selectedRoom.width" @input="updateRoomNumber('width', ($event.target as HTMLInputElement).value)" /></label>
              <label>Height (ft)<input type="number" step="0.5" min="4" :value="selectedRoom.height" @input="updateRoomNumber('height', ($event.target as HTMLInputElement).value)" /></label>
              <label>Damage<input v-model="selectedRoom.damage" /></label>
              <label>Moisture<input v-model="selectedRoom.moisture" /></label>
              <label>Status
                <select v-model="selectedRoom.status">
                  <option>Drying</option>
                  <option>Needs check</option>
                  <option>Monitor</option>
                </select>
              </label>
              <label>Equipment<input v-model="selectedRoom.equipment" /></label>
            </div>

            <h3>Doors and windows</h3>
            <div v-if="selectedOpenings.length" class="opening-list">
              <article v-for="opening in selectedOpenings" :key="opening.id" class="opening-row">
                <strong>{{ opening.kind === 'door' ? 'Door' : 'Window' }}</strong>
                <label>Edge
                  <select v-model="opening.edge">
                    <option value="top">Top</option>
                    <option value="right">Right</option>
                    <option value="bottom">Bottom</option>
                    <option value="left">Left</option>
                  </select>
                </label>
                <label>Offset<input v-model.number="opening.offset" type="number" step="0.5" min="0" /></label>
                <label>Length<input v-model.number="opening.length" type="number" step="0.5" min="1" /></label>
                <button type="button" @click="deleteOpening(opening.id)">Delete</button>
              </article>
            </div>
            <p v-else class="rail-intro">No doors or windows on this room yet.</p>
          </section>

          <section class="rail-card">
            <h2>Restoration scope</h2>
            <p class="rail-intro">These rows come from the room data in the JSON plan.</p>
            <div class="scope-list">
              <article v-for="room in plan.rooms" :key="room.id" class="scope-row" @click="selectedRoomId = room.id">
                <div><strong>{{ room.name }}</strong><span>{{ room.code }}</span></div>
                <p>{{ room.damage }}</p>
                <div class="scope-meta"><span>Moisture: {{ room.moisture }}</span><span>{{ room.status }}</span></div>
                <p class="equipment">{{ room.equipment }}</p>
              </article>
            </div>
          </section>

          <section class="rail-card compact">
            <h2>Job snapshot</h2>
            <dl>
              <div><dt>Areas drying</dt><dd>{{ dryingCount }}</dd></div>
              <div><dt>Needs check</dt><dd>{{ needsCheckCount }}</dd></div>
              <div><dt>Rooms</dt><dd>{{ plan.rooms.length }}</dd></div>
              <div><dt>Openings</dt><dd>{{ plan.openings.length }}</dd></div>
              <div><dt>Saved JSON</dt><dd>{{ jsonSizeKb }} KB</dd></div>
            </dl>
          </section>
        </aside>
      </section>
    </main>

    <div v-if="previewImage" class="preview-backdrop" @click="previewImage = ''">
      <div class="preview-card" @click.stop>
        <div class="preview-header">
          <strong>Floor plan preview</strong>
          <button type="button" @click="previewImage = ''">Close</button>
        </div>
        <img :src="previewImage" alt="Floor plan preview" />
      </div>
    </div>
  </div>
</template>
