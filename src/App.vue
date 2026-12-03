<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { IndoorMapEditor, IndoorMapPreview } from '@meeek/indoor-map-editor'
import type { FloorElement, FloorPlan } from '@meeek/indoor-map-editor'
import '@meeek/indoor-map-editor/style.css'

const storageKey = 'norgard-floorplan-demo'

function room(
  id: string,
  name: string,
  code: string,
  x: number,
  y: number,
  width: number,
  height: number,
  damage: string,
  moisture: string,
  status: string,
  equipment: string,
): FloorElement {
  return {
    id,
    type: 'rectangle',
    x,
    y,
    width,
    height,
    rotation: 0,
    metadata: {
      name,
      code,
      showName: true,
      showCode: false,
      restoration: true,
      damage,
      moisture,
      status,
      equipment,
    },
  }
}

function marker(
  id: string,
  name: string,
  code: string,
  x: number,
  y: number,
  note: string,
): FloorElement {
  return {
    id,
    type: 'ellipse',
    x,
    y,
    width: 64,
    height: 64,
    rotation: 0,
    zIndex: 20,
    metadata: {
      name,
      code,
      showName: true,
      showCode: false,
      restoration: false,
      note,
    },
  }
}

function fixture(
  id: string,
  type: FloorElement['type'],
  name: string,
  code: string,
  x: number,
  y: number,
  width: number,
  height: number,
  rotation = 0,
): FloorElement {
  return {
    id,
    type,
    x,
    y,
    width,
    height,
    rotation,
    zIndex: 10,
    metadata: {
      name,
      code,
      showName: false,
      showCode: false,
      restoration: false,
    },
  }
}

function sampleFloorPlan(): FloorPlan {
  return {
    id: 'job-nr-1048-main-floor',
    name: 'Main floor',
    code: 'MAIN',
    width: 1600,
    height: 1000,
    version: 1,
    metadata: {
      jobNumber: 'NR-1048',
      address: '123 Example Street, Burlington',
      lossType: 'Water loss',
    },
    elements: [
      room('entry', 'Entry', 'ENTRY', 80, 80, 300, 220, 'No damage noted', 'Dry', 'Monitor', 'None'),
      room('living', 'Living room', 'LIV', 400, 80, 520, 360, 'Wet carpet edge', '14%', 'Drying', '2 air movers'),
      room('kitchen', 'Kitchen', 'KIT', 940, 80, 560, 360, 'Supply line leak', '18%', 'Drying', '1 dehumidifier, 3 air movers'),
      room('hallway', 'Hallway', 'HALL', 80, 330, 300, 180, 'Moisture at baseboard', '16%', 'Drying', '1 air mover'),
      room('bathroom', 'Bathroom', 'BATH', 400, 470, 300, 260, 'Wet subfloor at vanity', '22%', 'Needs check', '1 dehumidifier'),
      room('bedroom', 'Bedroom', 'BED', 720, 470, 360, 260, 'No damage noted', 'Dry', 'Monitor', 'None'),
      room('laundry', 'Laundry', 'LAUN', 1100, 470, 400, 260, 'Source area', '20%', 'Drying', '1 dehumidifier, 2 air movers'),
      fixture('front-door', 'entrance', 'Front door', 'DOOR-F', 190, 56, 90, 24),
      fixture('kitchen-window', 'window', 'Kitchen window', 'WIN-K', 1120, 56, 180, 24),
      fixture('living-window', 'window', 'Living room window', 'WIN-L', 560, 56, 180, 24),
      fixture('bath-door', 'door', 'Bathroom door', 'DOOR-B', 520, 446, 84, 24),
      fixture('laundry-door', 'door', 'Laundry door', 'DOOR-L', 1220, 446, 84, 24),
      fixture('stairs', 'stairs', 'Stairs', 'STAIR', 80, 540, 300, 190),
      marker('moisture-1', 'M1', 'M1', 1230, 220, 'Kitchen moisture reading 18%'),
      marker('moisture-2', 'M2', 'M2', 540, 560, 'Bathroom moisture reading 22%'),
      marker('photo-1', 'P1', 'P1', 1320, 560, 'Photo set: laundry source area'),
    ],
  }
}

const floorPlan = ref<FloorPlan>(sampleFloorPlan())
const previewVisible = ref(false)
const savedAt = ref<string>('Not saved yet')
const saveMessage = ref<string>('Sample plan loaded. Edit the plan, then save it to the job.')

const scopeRows = computed(() =>
  floorPlan.value.elements
    .filter((element) => element.metadata.restoration === true)
    .map((element) => ({
      id: element.id,
      name: String(element.metadata.name),
      code: String(element.metadata.code),
      damage: String(element.metadata.damage ?? ''),
      moisture: String(element.metadata.moisture ?? ''),
      status: String(element.metadata.status ?? ''),
      equipment: String(element.metadata.equipment ?? ''),
    })),
)

const dryingCount = computed(() => scopeRows.value.filter((row) => row.status === 'Drying').length)
const needsCheckCount = computed(() => scopeRows.value.filter((row) => row.status === 'Needs check').length)
const jsonSizeKb = computed(() => Math.max(1, Math.round(JSON.stringify(floorPlan.value).length / 1024)))

function persist(nextFloorPlan: FloorPlan) {
  floorPlan.value = nextFloorPlan
  localStorage.setItem(storageKey, JSON.stringify(nextFloorPlan))
  savedAt.value = new Date().toLocaleTimeString('en-CA', { hour: 'numeric', minute: '2-digit' })
  saveMessage.value = 'Saved to the job record in this demo browser storage.'
}

function handleSave(nextFloorPlan: FloorPlan) {
  persist(nextFloorPlan)
}

function saveToJob() {
  persist(floorPlan.value)
}

function resetSample() {
  const sample = sampleFloorPlan()
  floorPlan.value = sample
  localStorage.removeItem(storageKey)
  savedAt.value = 'Not saved yet'
  saveMessage.value = 'Sample plan reset.'
}

function exportJson() {
  const blob = new Blob([JSON.stringify(floorPlan.value, null, 2)], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = 'norgard-job-floor-plan.json'
  link.click()
  URL.revokeObjectURL(url)
}

onMounted(() => {
  const saved = localStorage.getItem(storageKey)
  if (!saved) return
  try {
    floorPlan.value = JSON.parse(saved) as FloorPlan
    savedAt.value = 'Loaded from demo storage'
    saveMessage.value = 'Loaded the last saved demo plan.'
  } catch {
    localStorage.removeItem(storageKey)
  }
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
      <div class="sidebar-note">
        Demo only. Sample job data, no customer records.
      </div>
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
              <p>Editor from @meeek/indoor-map-editor, bound to this job. Main labels translated for evaluation.</p>
            </div>
            <div class="actions">
              <button type="button" @click="previewVisible = true">Preview</button>
              <button type="button" class="primary" @click="saveToJob">Save to job</button>
              <button type="button" @click="exportJson">Export JSON</button>
              <button type="button" @click="resetSample">Reset sample</button>
            </div>
          </div>

          <div class="editor-frame">
            <IndoorMapEditor v-model="floorPlan" @save="handleSave" />
          </div>

          <div class="save-bar">
            <span>{{ saveMessage }}</span>
            <span>Last saved: {{ savedAt }}</span>
          </div>
        </div>

        <aside class="rail">
          <section class="rail-card">
            <h2>Restoration scope</h2>
            <p class="rail-intro">These rows are read from the floor plan element metadata.</p>
            <div class="scope-list">
              <article v-for="row in scopeRows" :key="row.id" class="scope-row">
                <div>
                  <strong>{{ row.name }}</strong>
                  <span>{{ row.code }}</span>
                </div>
                <p>{{ row.damage }}</p>
                <div class="scope-meta">
                  <span>Moisture: {{ row.moisture }}</span>
                  <span>{{ row.status }}</span>
                </div>
                <p class="equipment">{{ row.equipment }}</p>
              </article>
            </div>
          </section>

          <section class="rail-card compact">
            <h2>Job snapshot</h2>
            <dl>
              <div><dt>Areas drying</dt><dd>{{ dryingCount }}</dd></div>
              <div><dt>Needs check</dt><dd>{{ needsCheckCount }}</dd></div>
              <div><dt>Plan elements</dt><dd>{{ floorPlan.elements.length }}</dd></div>
              <div><dt>Saved JSON</dt><dd>{{ jsonSizeKb }} KB</dd></div>
            </dl>
          </section>

          <section class="rail-card compact">
            <h2>Integration idea</h2>
            <ul>
              <li>Save the FloorPlan JSON on the job record.</li>
              <li>Link photos and moisture readings by room code.</li>
              <li>Use the preview for adjuster and customer views.</li>
              <li>Add restoration fields beside the editor, not inside it.</li>
            </ul>
          </section>
        </aside>
      </section>
    </main>

    <IndoorMapPreview v-model:visible="previewVisible" :floor-plan="floorPlan" />
  </div>
</template>
