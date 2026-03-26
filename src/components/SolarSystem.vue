<template>
  <section ref="containerRef" class="solar-system-container">
    <div class="hud">
      <div class="hud-title">太阳系 3D 运行图</div>
      <div class="hud-hint">左键旋转 · 右键平移 · 滚轮缩放</div>
    </div>
    <div class="panel">
      <!-- Time control -->
      <div class="panel-row">
        <span style="white-space: nowrap;">当前时间</span>
        <input 
          type="datetime-local" 
          :value="uiState.dateString" 
          @input="handleDateInput"
          style="flex: 1; background: rgba(0,0,0,0.5); color: #fff; border: 1px solid rgba(105, 140, 235, 0.4); border-radius: 4px; padding: 2px 4px;"
        />
      </div>
      <div class="panel-row">
        <button class="pause-btn" style="flex: 1;" @click="resetToNow">实时时间</button>
        <button class="pause-btn" style="flex: 1;" @click="uiState.paused = !uiState.paused">
          {{ uiState.paused ? '▶ 继续' : '⏸ 暂停' }}
        </button>
      </div>
      <!-- Time scale -->
      <label class="panel-row">
        <span>时间倍率</span>
        <input
          v-model.number="uiState.timeScale"
          type="range"
          min="1"
          max="100"
          step="1"
          :disabled="uiState.paused"
        />
        <strong>{{ uiState.timeScale }}x</strong>
      </label>
      <!-- Asteroid toggle -->
      <label class="panel-row panel-toggle">
        <input v-model="uiState.showAsteroids" type="checkbox" />
        <span>显示小行星带</span>
      </label>
      <!-- Planet label toggle -->
      <label class="panel-row panel-toggle">
        <input v-model="uiState.showPlanetLabels" type="checkbox" />
        <span>显示行星标签</span>
      </label>
      <!-- Satellite label toggle -->
      <label class="panel-row panel-toggle">
        <input v-model="uiState.showSatelliteLabels" type="checkbox" />
        <span>显示卫星标签</span>
      </label>
      <!-- Planet legend -->
      <div class="legend-divider"></div>
      <div class="legend">
        <div v-for="p in planetDataList" :key="p.name" class="legend-item" @click="uiState.selectedPlanet = p" style="cursor: pointer;">
          <span class="legend-dot" :style="{ background: `#${p.color.toString(16).padStart(6, '0')}` }"></span>
          <span class="legend-name">{{ p.name }}</span>
        </div>
      </div>
    </div>

    <!-- Planet Info Modal -->
    <div v-if="uiState.selectedPlanet" class="planet-info-modal">
      <div class="modal-header">
        <h3 :style="{ color: `#${uiState.selectedPlanet.color.toString(16).padStart(6, '0')}` }">
          {{ uiState.selectedPlanet.name }}
        </h3>
        <button class="close-btn" @click="uiState.selectedPlanet = null">×</button>
      </div>
      <div class="modal-content">
        <p><strong>真实半径：</strong> {{ uiState.selectedPlanet.realRadiusKm.toLocaleString() }} km</p>
        <p v-if="uiState.selectedPlanet.name !== '太阳' && !uiState.selectedPlanet.isSatellite"><strong>距日距离：</strong> {{ uiState.selectedPlanet.realDistanceAU.toFixed(3) }} AU (约 {{ Math.round(uiState.selectedPlanet.realDistanceAU * 149597870).toLocaleString() }} km)</p>
        <p v-if="uiState.selectedPlanet.isSatellite"><strong>距行星距离：</strong> {{ uiState.selectedPlanet.realDistanceAU.toLocaleString() }} km</p>
        <p v-if="uiState.selectedPlanet.name !== '太阳'"><strong>轨道偏心率：</strong> {{ uiState.selectedPlanet.eccentricity.toFixed(4) }}</p>
        <p v-if="uiState.selectedPlanet.name !== '太阳'"><strong>轨道倾角：</strong> {{ uiState.selectedPlanet.inclination.toFixed(2) }}°</p>
        <p v-if="uiState.selectedPlanet.name !== '太阳'"><strong>升交点黄经：</strong> {{ uiState.selectedPlanet.longNode.toFixed(2) }}°</p>
        <p v-if="uiState.selectedPlanet.name !== '太阳'"><strong>近日点幅角：</strong> {{ uiState.selectedPlanet.argPeri.toFixed(2) }}°</p>
        <p v-if="uiState.selectedPlanet.name !== '太阳' && !uiState.selectedPlanet.isSatellite"><strong>自转倾角：</strong> {{ (uiState.selectedPlanet.axialTilt * 180 / Math.PI).toFixed(2) }}°</p>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { CSS2DObject, CSS2DRenderer } from 'three/examples/jsm/renderers/CSS2DRenderer.js'

// ─── Types ────────────────────────────────────────────────────────────────────

type SatelliteData = {
  name: string
  color: number
  realRadiusKm: number
  realDistanceKm: number
  eccentricity: number
  inclination: number // degrees
  longNode: number // degrees
  argPeri: number // degrees
  meanAnomalyEpoch: number // degrees
  orbitalPeriod: number // days
  displayRadius: number
}

type PlanetData = {
  name: string
  color: number
  realRadiusKm: number
  realDistanceAU: number
  eccentricity: number
  inclination: number // degrees
  longNode: number // degrees
  argPeri: number // degrees
  meanAnomalyEpoch: number // degrees
  orbitalPeriod: number // days
  displayRadius: number
  hasRing: boolean
  axialTilt: number // radians
  satellites: SatelliteData[]
  isSatellite?: boolean
}

type SatelliteEntity = {
  data: SatelliteData
  mesh: THREE.Mesh
  labelAnchor: THREE.Object3D
  orbitGroup: THREE.Group
  orbitAngle: number
}

type PlanetEntity = {
  data: PlanetData
  mesh: THREE.Mesh
  labelAnchor: THREE.Object3D
  orbitGroup: THREE.Group
  planetCenterGroup: THREE.Group
  orbitAngle: number // Mean anomaly or simply an animating angle
  satelliteEntities: SatelliteEntity[]
}

// ─── Constants ────────────────────────────────────────────────────────────────

const SUN_REAL_RADIUS = 696340
const SUN_DISPLAY_RADIUS = 6.0 // 恢复并稍微增大太阳的显示基准半径，使其在初始视角更加醒目
const KM_TO_DISPLAY = SUN_DISPLAY_RADIUS / SUN_REAL_RADIUS
const AU_IN_KM = 149597870
const AU_TO_DISPLAY = AU_IN_KM * KM_TO_DISPLAY

// ─── Planet data ──────────────────────────────────────────────────────────────
// displayRadius derived from real ratio: (planetKm / sunKm) * SUN_DISPLAY_RADIUS
// axialTilt in radians (obliquity of the ecliptic for each planet)

const planetDataList: PlanetData[] = [
  { name: '水星',  color: 0xb0b0b0, realRadiusKm: 2439,  realDistanceAU: 0.387,  eccentricity: 0.2056, inclination: 7.00, longNode: 48.33, argPeri: 29.12, meanAnomalyEpoch: 174.796, orbitalPeriod: 87.969,  displayRadius: (2439  / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS, hasRing: false, axialTilt: 0.010, satellites: [] },
  { name: '金星',  color: 0xe3c89d, realRadiusKm: 6051,  realDistanceAU: 0.723,  eccentricity: 0.0067, inclination: 3.39, longNode: 76.68, argPeri: 54.88, meanAnomalyEpoch: 50.115,  orbitalPeriod: 224.701, displayRadius: (6051  / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS, hasRing: false, axialTilt: 0.047, satellites: [] },
  { name: '地球',  color: 0x4f99f4, realRadiusKm: 6371,  realDistanceAU: 1.000,  eccentricity: 0.0167, inclination: 0.00, longNode: -11.26, argPeri: 114.20, meanAnomalyEpoch: 357.529, orbitalPeriod: 365.256, displayRadius: (6371  / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS, hasRing: false, axialTilt: 0.409, satellites: [
    { name: '月球', color: 0xc8c8c8, realRadiusKm: 1737, realDistanceKm: 384400, eccentricity: 0.0549, inclination: 5.14, longNode: 125.08, argPeri: 318.15, meanAnomalyEpoch: 135.27, orbitalPeriod: 27.321, displayRadius: (1737 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS }
  ] },
  { name: '火星',  color: 0xc14d2a, realRadiusKm: 3389,  realDistanceAU: 1.524,  eccentricity: 0.0934, inclination: 1.85, longNode: 49.56, argPeri: 286.50, meanAnomalyEpoch: 19.387,  orbitalPeriod: 686.980, displayRadius: (3389  / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS, hasRing: false, axialTilt: 0.440, satellites: [
    { name: '火卫一', color: 0x999999, realRadiusKm: 11, realDistanceKm: 9376, eccentricity: 0.0151, inclination: 1.093, longNode: 314, argPeri: 150, meanAnomalyEpoch: 0, orbitalPeriod: 0.3189, displayRadius: (11 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS },
    { name: '火卫二', color: 0xaaaaaa, realRadiusKm: 6, realDistanceKm: 23460, eccentricity: 0.0002, inclination: 0.93, longNode: 316, argPeri: 260, meanAnomalyEpoch: 0, orbitalPeriod: 1.263, displayRadius: (6 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS }
  ] },
  { name: '木星',  color: 0xc88e5f, realRadiusKm: 69911, realDistanceAU: 5.203,  eccentricity: 0.0489, inclination: 1.30, longNode: 100.46, argPeri: 273.87, meanAnomalyEpoch: 20.020,  orbitalPeriod: 4332.589, displayRadius: (69911 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS, hasRing: false, axialTilt: 0.055, satellites: [
    { name: '木卫一', color: 0xe6e6a1, realRadiusKm: 1821, realDistanceKm: 421700, eccentricity: 0.0041, inclination: 0.05, longNode: 43.97, argPeri: 84.12, meanAnomalyEpoch: 342.02, orbitalPeriod: 1.769, displayRadius: (1821 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS },
    { name: '木卫二', color: 0xd4c4b4, realRadiusKm: 1560, realDistanceKm: 671034, eccentricity: 0.009, inclination: 0.47, longNode: 219.10, argPeri: 88.97, meanAnomalyEpoch: 171.01, orbitalPeriod: 3.551, displayRadius: (1560 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS },
    { name: '木卫三', color: 0x9c9c9c, realRadiusKm: 2634, realDistanceKm: 1070412, eccentricity: 0.0013, inclination: 0.20, longNode: 63.55, argPeri: 192.41, meanAnomalyEpoch: 317.54, orbitalPeriod: 7.155, displayRadius: (2634 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS },
    { name: '木卫四', color: 0x6e6e6e, realRadiusKm: 2410, realDistanceKm: 1882700, eccentricity: 0.0074, inclination: 0.192, longNode: 298.84, argPeri: 52.64, meanAnomalyEpoch: 181.40, orbitalPeriod: 16.689, displayRadius: (2410 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS }
  ] },
  { name: '土星',  color: 0xe6cf92, realRadiusKm: 58232, realDistanceAU: 9.537,  eccentricity: 0.0565, inclination: 2.48, longNode: 113.66, argPeri: 339.39, meanAnomalyEpoch: 317.020, orbitalPeriod: 10759.22, displayRadius: (58232 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS, hasRing: true,  axialTilt: 0.466, satellites: [
    { name: '土卫六', color: 0xdba85e, realRadiusKm: 2574, realDistanceKm: 1221870, eccentricity: 0.0288, inclination: 0.348, longNode: 168.54, argPeri: 186.10, meanAnomalyEpoch: 15.0, orbitalPeriod: 15.945, displayRadius: (2574 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS },
    { name: '土卫二', color: 0xeaeaea, realRadiusKm: 252, realDistanceKm: 237948, eccentricity: 0.0047, inclination: 0.009, longNode: 93.06, argPeri: 211.92, meanAnomalyEpoch: 291.0, orbitalPeriod: 1.370, displayRadius: (252 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS }
  ] },
  { name: '天王星', color: 0x82f0ea, realRadiusKm: 25362, realDistanceAU: 19.190, eccentricity: 0.0457, inclination: 0.77, longNode: 74.00, argPeri: 96.99, meanAnomalyEpoch: 142.590, orbitalPeriod: 30685.4, displayRadius: (25362 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS, hasRing: false, axialTilt: 1.706, satellites: [
    { name: '天卫三', color: 0xc4c4c4, realRadiusKm: 788, realDistanceKm: 435910, eccentricity: 0.0011, inclination: 0.34, longNode: 165.5, argPeri: 274.7, meanAnomalyEpoch: 30.0, orbitalPeriod: 8.706, displayRadius: (788 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS },
    { name: '天卫四', color: 0xb5b5b5, realRadiusKm: 761, realDistanceKm: 583520, eccentricity: 0.0014, inclination: 0.058, longNode: 275.5, argPeri: 104.4, meanAnomalyEpoch: 200.0, orbitalPeriod: 13.46, displayRadius: (761 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS }
  ] },
  { name: '海王星', color: 0x5e67f4, realRadiusKm: 24622, realDistanceAU: 30.070, eccentricity: 0.0113, inclination: 1.77, longNode: 131.78, argPeri: 273.18, meanAnomalyEpoch: 256.228, orbitalPeriod: 60189.0, displayRadius: (24622 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS, hasRing: false, axialTilt: 0.494, satellites: [
    { name: '海卫一', color: 0xdadada, realRadiusKm: 1353, realDistanceKm: 354759, eccentricity: 0.00001, inclination: 156.88, longNode: 109.3, argPeri: 150.0, meanAnomalyEpoch: 50.0, orbitalPeriod: 5.877, displayRadius: (1353 / SUN_REAL_RADIUS) * SUN_DISPLAY_RADIUS }
  ] },
]

// ─── State ────────────────────────────────────────────────────────────────────

const containerRef = ref<HTMLDivElement | null>(null)
const uiState = reactive({
  timeScale: 10, // days per second
  showAsteroids: true,
  showPlanetLabels: true,
  showSatelliteLabels: true,
  paused: false,
  selectedPlanet: null as PlanetData | null,
  currentTimeMs: Date.now(),
  dateString: '',
})

// Initialize date string
uiState.dateString = formatUTC8(uiState.currentTimeMs)

function formatUTC8(ms: number) {
  const d = new Date(ms + 8 * 3600 * 1000)
  const pad = (n: number) => n.toString().padStart(2, '0')
  return `${d.getUTCFullYear()}-${pad(d.getUTCMonth()+1)}-${pad(d.getUTCDate())}T${pad(d.getUTCHours())}:${pad(d.getUTCMinutes())}`
}

function parseUTC8(str: string) {
  const [datePart, timePart] = str.split('T')
  if (!datePart || !timePart) return Date.now()
  const [Y, M, D] = datePart.split('-').map(Number)
  const [h, m] = timePart.split(':').map(Number)
  return Date.UTC(Y, M - 1, D, h, m) - 8 * 3600 * 1000
}

function handleDateInput(e: Event) {
  const val = (e.target as HTMLInputElement).value
  if (!val) return
  uiState.dateString = val
  uiState.currentTimeMs = parseUTC8(val)
  uiState.paused = true
}

function resetToNow() {
  uiState.currentTimeMs = Date.now()
  uiState.dateString = formatUTC8(uiState.currentTimeMs)
}

const planetEntities: PlanetEntity[] = []
const runtime = {
  scene:         null as THREE.Scene | null,
  camera:        null as THREE.PerspectiveCamera | null,
  renderer:      null as THREE.WebGLRenderer | null,
  labelRenderer: null as CSS2DRenderer | null,
  controls:      null as OrbitControls | null,
  clock:         null as THREE.Clock | null,
  sunMesh:       null as THREE.Mesh | null,
  sunGlow:       null as THREE.Sprite | null,
  asteroidBelt:  null as THREE.Points | null,
  sunLabel:      null as CSS2DObject | null,
}
let animationId = 0

// ─── Helpers ──────────────────────────────────────────────────────────────────

function mapDistance(au: number): number {
  // 严格按真实距离比例
  return au * AU_TO_DISPLAY
}

function createLabel(text: string, onClick?: () => void): CSS2DObject {
  const el = document.createElement('div')
  el.textContent = text
  el.style.cssText = [
    'padding:2px 6px',
    'border-radius:10px',
    'color:#dbe9ff',
    'font-size:12px',
    'background:rgba(6,16,44,0.52)',
    'border:1px solid rgba(120,164,255,0.4)',
    'text-shadow:0 0 12px rgba(0,0,0,0.95)',
    'white-space:nowrap',
    'user-select:none',
    onClick ? 'pointer-events:auto;cursor:pointer;' : 'pointer-events:none;',
  ].join(';')
  
  if (onClick) {
    el.addEventListener('click', onClick)
    // Add hover effect
    el.addEventListener('mouseenter', () => { el.style.background = 'rgba(107,146,242,0.4)' })
    el.addEventListener('mouseleave', () => { el.style.background = 'rgba(6,16,44,0.52)' })
  }
  
  return new CSS2DObject(el)
}

function createSunGlowTexture(): THREE.CanvasTexture {
  const size   = 256
  const canvas = document.createElement('canvas')
  canvas.width = canvas.height = size
  const ctx    = canvas.getContext('2d')
  if (!ctx) return new THREE.CanvasTexture(canvas)
  const center   = size / 2
  const gradient = ctx.createRadialGradient(center, center, 0, center, center, center)
  gradient.addColorStop(0,    'rgba(255,240,180,1)')
  gradient.addColorStop(0.18, 'rgba(255,190,60,0.95)')
  gradient.addColorStop(0.45, 'rgba(255,110,0,0.45)')
  gradient.addColorStop(1,    'rgba(0,0,0,0)')
  ctx.fillStyle = gradient
  ctx.fillRect(0, 0, size, size)
  return new THREE.CanvasTexture(canvas)
}

// ─── Scene builders ───────────────────────────────────────────────────────────

function addLights(scene: THREE.Scene): void {
  scene.add(new THREE.AmbientLight(0x273350, 0.45))
  // 距离设为 0 表示无衰减限制，适应真实庞大空间
  const sunLight = new THREE.PointLight(0xfff2c8, 3.1, 0)
  sunLight.position.set(0, 0, 0)
  scene.add(sunLight)
  const fillLight = new THREE.DirectionalLight(0x7890b8, 0.28)
  fillLight.position.set(-180, 90, -220)
  scene.add(fillLight)
}

function addStars(scene: THREE.Scene): void {
  const starCount = 12000
  const positions = new Float32Array(starCount * 3)
  const colors    = new Float32Array(starCount * 3)

  for (let i = 0; i < starCount; i++) {
    const i3     = i * 3
    // 半径需包围所有真实比例轨道 (海王星在约 11600 单位处，星空必须更远)
    const radius = 50000 + Math.random() * 50000
    const theta  = Math.random() * Math.PI * 2
    const phi    = Math.acos(2 * Math.random() - 1)
    positions[i3]     = radius * Math.sin(phi) * Math.cos(theta)
    positions[i3 + 1] = radius * Math.sin(phi) * Math.sin(theta)
    positions[i3 + 2] = radius * Math.cos(phi)

    // Warm (orange-ish) ↔ cool (blue-ish) variation
    const t = Math.random()
    colors[i3]     = 0.78 + t * 0.22
    colors[i3 + 1] = 0.82 + t * 0.10
    colors[i3 + 2] = 0.88 + (1 - t) * 0.12
  }

  const geo = new THREE.BufferGeometry()
  geo.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  geo.setAttribute('color',    new THREE.BufferAttribute(colors, 3))
  scene.add(new THREE.Points(geo, new THREE.PointsMaterial({
    size: 0.62,
    vertexColors: true,
    sizeAttenuation: true,
    transparent: true,
    opacity: 0.9,
  })))
}

function getOrbitEllipse(a: number, e: number): { b: number, c: number } {
  const c = a * e
  const b = a * Math.sqrt(1 - e * e)
  return { b, c }
}

function addOrbitLine(scene: THREE.Scene, a: number, e: number, group: THREE.Group): void {
  const { b, c } = getOrbitEllipse(a, e)
  const curve = new THREE.EllipseCurve(
    -c, 0,            // ax, aY (center of ellipse, shifted so focus is at 0,0)
    a, b,             // xRadius, yRadius
    0, 2 * Math.PI,   // aStartAngle, aEndAngle
    false,            // aClockwise
    0                 // aRotation
  )
  // Mapping to XZ plane: x -> x, y -> -z
  const points = curve.getPoints(240).map(p => new THREE.Vector3(p.x, 0, -p.y))
  const line = new THREE.Line(
    new THREE.BufferGeometry().setFromPoints(points),
    new THREE.LineBasicMaterial({ color: 0x2f3f63, transparent: true, opacity: 0.65 }),
  )
  group.add(line)
}

function addSun(scene: THREE.Scene): void {
  const sun = new THREE.Mesh(
    new THREE.SphereGeometry(SUN_DISPLAY_RADIUS, 64, 64),
    new THREE.MeshStandardMaterial({
      color: 0xffdd59, emissive: 0xff9400, emissiveIntensity: 1.75, roughness: 0.95, metalness: 0.04,
    }),
  )
  scene.add(sun)
  runtime.sunMesh = sun

  const glow = new THREE.Sprite(new THREE.SpriteMaterial({
    map: createSunGlowTexture(), color: 0xff9a20,
    transparent: true, blending: THREE.AdditiveBlending, depthWrite: false,
  }))
  glow.scale.setScalar(24)
  scene.add(glow)
  runtime.sunGlow = glow

  const label = createLabel('太阳', () => {
    // 太阳的特殊信息
    uiState.selectedPlanet = {
      name: '太阳',
      color: 0xffdd59,
      realRadiusKm: SUN_REAL_RADIUS,
      realDistanceAU: 0,
      eccentricity: 0,
      inclination: 0,
      longNode: 0,
      argPeri: 0,
      meanAnomalyEpoch: 0,
      orbitalPeriod: 0,
      displayRadius: SUN_DISPLAY_RADIUS,
      hasRing: false,
      axialTilt: 0,
      satellites: []
    }
  })
  runtime.sunLabel = label
  label.position.set(0, SUN_DISPLAY_RADIUS + 2.2, 0)
  sun.add(label)
}

function mapSatelliteDistance(realDistanceKm: number): number {
  // 严格按真实距离比例
  return realDistanceKm * KM_TO_DISPLAY
}

function addPlanet(scene: THREE.Scene, data: PlanetData): void {
  const mappedA = mapDistance(data.realDistanceAU)
  const e = data.eccentricity
  const { b, c } = getOrbitEllipse(mappedA, e)

  // We create an orbitGroup to hold the orbit orientation
  const orbitGroup = new THREE.Group()
  // Apply orbital elements (Y-up coordinate system)
  // 1. Longitude of ascending node (rotate around Y)
  orbitGroup.rotation.y = THREE.MathUtils.degToRad(data.longNode)
  // 2. Inclination (rotate around local X)
  orbitGroup.rotateX(THREE.MathUtils.degToRad(data.inclination))
  // 3. Argument of periapsis (rotate around local Y)
  orbitGroup.rotateY(THREE.MathUtils.degToRad(data.argPeri))
  scene.add(orbitGroup)

  addOrbitLine(scene, mappedA, e, orbitGroup)

  const planetCenterGroup = new THREE.Group()
  orbitGroup.add(planetCenterGroup)

  const mesh = new THREE.Mesh(
    new THREE.SphereGeometry(data.displayRadius, 36, 36),
    new THREE.MeshStandardMaterial({ color: data.color, roughness: 0.86, metalness: 0.06 }),
  )

  mesh.rotation.z = data.axialTilt

  if (data.hasRing) {
    const r = data.displayRadius
    const ringMain = new THREE.Mesh(
      new THREE.RingGeometry(r * 1.45, r * 2.45, 128),
      new THREE.MeshBasicMaterial({ color: 0xc2a87c, side: THREE.DoubleSide, transparent: true, opacity: 0.75 }),
    )
    ringMain.rotation.x = Math.PI / 2
    mesh.add(ringMain)

    const ringInner = new THREE.Mesh(
      new THREE.RingGeometry(r * 1.15, r * 1.45, 128),
      new THREE.MeshBasicMaterial({ color: 0xd4b48c, side: THREE.DoubleSide, transparent: true, opacity: 0.35 }),
    )
    ringInner.rotation.x = Math.PI / 2
    mesh.add(ringInner)
  }

  planetCenterGroup.add(mesh)

  // Label anchor lives in the world space, but we update its position in animation
  const labelAnchor = new THREE.Object3D()
  scene.add(labelAnchor)
  labelAnchor.add(createLabel(data.name, () => {
    uiState.selectedPlanet = data
  }))

  const satelliteEntities: SatelliteEntity[] = []
  
  if (data.satellites) {
    for (const satData of data.satellites) {
      const satMappedA = mapSatelliteDistance(satData.realDistanceKm)
      const satE = satData.eccentricity
      
      const satOrbitGroup = new THREE.Group()
      satOrbitGroup.rotation.y = THREE.MathUtils.degToRad(satData.longNode)
      satOrbitGroup.rotateX(THREE.MathUtils.degToRad(satData.inclination))
      satOrbitGroup.rotateY(THREE.MathUtils.degToRad(satData.argPeri))
      planetCenterGroup.add(satOrbitGroup)
      
      addOrbitLine(scene, satMappedA, satE, satOrbitGroup)
      
      const satMesh = new THREE.Mesh(
        new THREE.SphereGeometry(satData.displayRadius, 16, 16),
        new THREE.MeshStandardMaterial({ color: satData.color, roughness: 0.9 }),
      )
      satOrbitGroup.add(satMesh)
      
      const satLabelAnchor = new THREE.Object3D()
      scene.add(satLabelAnchor)
      satLabelAnchor.add(createLabel(satData.name, () => {
        // UI support for satellite selection could be added here
        // For now, we can show it in the same modal by wrapping the data
        uiState.selectedPlanet = {
          name: satData.name,
          color: satData.color,
          realRadiusKm: satData.realRadiusKm,
          realDistanceAU: satData.realDistanceKm, // using this for km distance from planet
          eccentricity: satData.eccentricity,
          inclination: satData.inclination,
          longNode: satData.longNode,
          argPeri: satData.argPeri,
          meanAnomalyEpoch: satData.meanAnomalyEpoch,
          orbitalPeriod: satData.orbitalPeriod,
          displayRadius: satData.displayRadius,
          hasRing: false,
          axialTilt: 0,
          satellites: [],
          isSatellite: true
        }
      }))
      
      satelliteEntities.push({
        data: satData,
        mesh: satMesh,
        labelAnchor: satLabelAnchor,
        orbitGroup: satOrbitGroup,
        orbitAngle: 0
      })
    }
  }

  planetEntities.push({ data, mesh, labelAnchor, orbitGroup, orbitAngle: 0, satelliteEntities, planetCenterGroup: planetCenterGroup } as any)
}

function addAsteroidBelt(scene: THREE.Scene): void {
  const count     = 2400
  const minRadius = mapDistance(2.1)
  const maxRadius = mapDistance(3.3)
  const positions = new Float32Array(count * 3)
  const colors    = new Float32Array(count * 3)

  for (let i = 0; i < count; i++) {
    const i3     = i * 3
    const radius = minRadius + Math.random() * (maxRadius - minRadius)
    const angle  = Math.random() * Math.PI * 2
    positions[i3]     = Math.cos(angle) * radius
    positions[i3 + 1] = (Math.random() - 0.5) * 1.4
    positions[i3 + 2] = Math.sin(angle) * radius
    const shade = 0.38 + Math.random() * 0.28
    colors[i3] = shade; colors[i3 + 1] = shade * 0.9; colors[i3 + 2] = shade * 0.82
  }

  const geo = new THREE.BufferGeometry()
  geo.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  geo.setAttribute('color',    new THREE.BufferAttribute(colors, 3))

  const belt = new THREE.Points(geo, new THREE.PointsMaterial({ size: 0.16, vertexColors: true, sizeAttenuation: true }))
  belt.visible = uiState.showAsteroids
  scene.add(belt)
  runtime.asteroidBelt = belt
}

// ─── Scene init ───────────────────────────────────────────────────────────────

function initScene(): void {
  const container = containerRef.value
  if (!container) return

  const width  = container.clientWidth || window.innerWidth
  const height = container.clientHeight || window.innerHeight

  const scene  = new THREE.Scene()
  // 修改 far 参数为 10000000 避免因比例过大导致被裁剪
  const camera = new THREE.PerspectiveCamera(56, width / height, 0.01, 10000000)
  // 将相机初始位置拉近，使太阳占据合理的视野，不至于显得太小
  camera.position.set(0, 45, 120)
  camera.lookAt(0, 0, 0)

  // logarithmicDepthBuffer prevents z-fighting across the wide scale range
  const renderer = new THREE.WebGLRenderer({ antialias: true, logarithmicDepthBuffer: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(width, height)
  renderer.setClearColor(0x02030b, 1)
  renderer.domElement.style.display = 'block'
  container.appendChild(renderer.domElement)

  const labelRenderer = new CSS2DRenderer()
  labelRenderer.setSize(width, height)
  labelRenderer.domElement.style.position    = 'absolute'
  labelRenderer.domElement.style.top         = '0'
  labelRenderer.domElement.style.left        = '0'
  labelRenderer.domElement.style.pointerEvents = 'none'
  container.appendChild(labelRenderer.domElement)

  const controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.07
  controls.minDistance   = 2.5
  controls.maxDistance   = 10000000 // 允许镜头拉远以查看所有真实距离的行星
  controls.mouseButtons  = { LEFT: THREE.MOUSE.ROTATE, MIDDLE: THREE.MOUSE.DOLLY, RIGHT: THREE.MOUSE.PAN }

  runtime.scene         = scene
  runtime.camera        = camera
  runtime.renderer      = renderer
  runtime.labelRenderer = labelRenderer
  runtime.controls      = controls
  runtime.clock         = new THREE.Clock()

  addLights(scene)
  addStars(scene)
  addSun(scene)
  planetDataList.forEach((p) => addPlanet(scene, p))
  addAsteroidBelt(scene)

  window.addEventListener('resize', handleResize)
}

// ─── Resize ───────────────────────────────────────────────────────────────────

function handleResize(): void {
  const container = containerRef.value
  if (!container || !runtime.camera || !runtime.renderer || !runtime.labelRenderer) return
  const width  = container.clientWidth || window.innerWidth
  const height = container.clientHeight || window.innerHeight
  runtime.camera.aspect = width / height
  runtime.camera.updateProjectionMatrix()
  runtime.renderer.setSize(width, height)
  runtime.labelRenderer.setSize(width, height)
}

// ��── Animation ────────────────────────────────────────────────────────────────

function animate(): void {
  if (!runtime.scene || !runtime.camera || !runtime.renderer || !runtime.labelRenderer || !runtime.controls || !runtime.clock) return
  animationId = requestAnimationFrame(animate)

  const delta = runtime.clock.getDelta()

  if (!uiState.paused) {
    // timeScale is days per second. 1 day = 86400000 ms.
    uiState.currentTimeMs += delta * uiState.timeScale * 86400000
    uiState.dateString = formatUTC8(uiState.currentTimeMs)
  }

  // J2000 epoch is Date.UTC(2000, 0, 1, 12, 0, 0)
  const J2000 = Date.UTC(2000, 0, 1, 12, 0, 0)
  const d = (uiState.currentTimeMs - J2000) / 86400000

  // Sun always animates (cosmetic)
  if (runtime.sunMesh) runtime.sunMesh.rotation.y   += delta * 0.10
  if (runtime.sunGlow) runtime.sunGlow.material.rotation += delta * 0.08

  // Asteroid belt slow orbital drift (only when unpaused)
  if (!uiState.paused && runtime.asteroidBelt) {
    runtime.asteroidBelt.rotation.y += delta * uiState.timeScale * 0.005
  }

  for (const entity of planetEntities) {
    const n = 360 / entity.data.orbitalPeriod
    // Calculate Mean Anomaly (M)
    let M = (entity.data.meanAnomalyEpoch + n * d) % 360
    if (M < 0) M += 360
    M = THREE.MathUtils.degToRad(M)

    // Newton-Raphson for Kepler's equation E - e sin E = M
    let E = M
    const e = entity.data.eccentricity
    for (let i = 0; i < 10; i++) { // Increased iterations for better precision
      E = E - (E - e * Math.sin(E) - M) / (1 - e * Math.cos(E))
    }
    entity.orbitAngle = E

    const a = mapDistance(entity.data.realDistanceAU)
    const { b, c } = getOrbitEllipse(a, e)

    // Calculate True Anomaly (nu)
    const nu = 2 * Math.atan2(Math.sqrt(1 + e) * Math.sin(E / 2), Math.sqrt(1 - e) * Math.cos(E / 2))
    
    // Distance from the Sun (r)
    const r = a * (1 - e * Math.cos(E))

    // The orbit line is drawn with center at (-c, 0, 0) relative to orbitGroup.
    // So the focus (Sun) is at (0, 0, 0) in orbitGroup's local coordinates.
    // We can position the planet directly using polar coordinates (r, nu) relative to focus,
    // where x-axis points to periapsis. In Three.js, to make orbit rotation CCW when viewed from top:
    // we map X -> X, and Z -> -Z because positive Z is towards the viewer.
    entity.planetCenterGroup.position.x = r * Math.cos(nu)
    entity.planetCenterGroup.position.z = -r * Math.sin(nu)
    entity.mesh.rotation.y += delta * 0.35 // Self rotation

    // Get the absolute world position for the label
    const worldPos = new THREE.Vector3()
    entity.mesh.getWorldPosition(worldPos)
    entity.labelAnchor.position.set(worldPos.x, worldPos.y + entity.data.displayRadius + 0.88, worldPos.z)

    // Update satellites
    if (entity.satelliteEntities) {
      for (const sat of entity.satelliteEntities) {
        const satN = 360 / sat.data.orbitalPeriod
        let satM = (sat.data.meanAnomalyEpoch + satN * d) % 360
        if (satM < 0) satM += 360
        satM = THREE.MathUtils.degToRad(satM)

        let satE = satM
        const satEcc = sat.data.eccentricity
        for (let i = 0; i < 10; i++) {
          satE = satE - (satE - satEcc * Math.sin(satE) - satM) / (1 - satEcc * Math.cos(satE))
        }

        const satA = mapSatelliteDistance(sat.data.realDistanceKm)
        const satNu = 2 * Math.atan2(Math.sqrt(1 + satEcc) * Math.sin(satE / 2), Math.sqrt(1 - satEcc) * Math.cos(satE / 2))
        const satR = satA * (1 - satEcc * Math.cos(satE))

        sat.mesh.position.x = satR * Math.cos(satNu)
        sat.mesh.position.z = -satR * Math.sin(satNu)
        sat.mesh.rotation.y += delta * 0.35 // Self rotation

        const satWorldPos = new THREE.Vector3()
        sat.mesh.getWorldPosition(satWorldPos)
        sat.labelAnchor.position.set(satWorldPos.x, satWorldPos.y + sat.data.displayRadius + 0.5, satWorldPos.z)
      }
    }
  }

  runtime.controls.update()
  runtime.renderer.render(runtime.scene, runtime.camera)
  runtime.labelRenderer.render(runtime.scene, runtime.camera)
}

// ─── Cleanup ──────────────────────────────────────────────────────────────────

function disposeScene(): void {
  cancelAnimationFrame(animationId)
  window.removeEventListener('resize', handleResize)
  runtime.controls?.dispose()
  runtime.scene?.traverse((object: THREE.Object3D) => {
    if (object instanceof THREE.Mesh || object instanceof THREE.Line || object instanceof THREE.Points) {
      object.geometry.dispose()
      const materials = Array.isArray(object.material) ? object.material : [object.material]
      materials.forEach((m: THREE.Material) => m.dispose())
    }
    if (object instanceof THREE.Sprite) {
      const mat = object.material as THREE.SpriteMaterial
      mat.map?.dispose()
      mat.dispose()
    }
  })
  runtime.renderer?.dispose()
  runtime.renderer?.domElement.remove()
  runtime.labelRenderer?.domElement.remove()
}

// ─── Watchers ─────────────────────────────────────────────────────────────────

// Drive asteroid belt visibility reactively instead of checking every frame
watch(() => uiState.showAsteroids, (visible) => {
  if (runtime.asteroidBelt) runtime.asteroidBelt.visible = visible
})

watch(() => uiState.showPlanetLabels, (visible) => {
  if (runtime.sunLabel) runtime.sunLabel.visible = visible
  for (const entity of planetEntities) {
    const label = entity.labelAnchor.children[0]
    if (label) label.visible = visible
  }
})

watch(() => uiState.showSatelliteLabels, (visible) => {
  for (const entity of planetEntities) {
    for (const sat of entity.satelliteEntities) {
      const label = sat.labelAnchor.children[0]
      if (label) label.visible = visible
    }
  }
})

// ─── Lifecycle ────────────────────────────────────────────────────────────────

onMounted(() => { initScene(); animate() })
onBeforeUnmount(disposeScene)
</script>

<style scoped>
.solar-system-container {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: radial-gradient(circle at center, #090d23 0%, #02030b 65%, #010106 100%);
}

/* ── HUD ─────────────────────────────────────────────────────────────────── */
.hud {
  position: absolute;
  inset: 0;
  z-index: 10;
  pointer-events: none;
  font-family: 'Segoe UI', Arial, sans-serif;
}

.hud-title {
  position: absolute;
  top: 18px;
  left: 22px;
  color: rgba(212, 230, 255, 0.96);
  letter-spacing: 1.8px;
  font-size: 18px;
  font-weight: 600;
}

.hud-hint {
  position: absolute;
  left: 50%;
  bottom: 18px;
  transform: translateX(-50%);
  color: rgba(178, 204, 255, 0.7);
  font-size: 12px;
  padding: 6px 14px;
  border-radius: 18px;
  background: rgba(7, 16, 42, 0.5);
  border: 1px solid rgba(107, 146, 242, 0.38);
}

/* ── Control panel ───────────────────────────────────────────────────────── */
.panel {
  position: absolute;
  top: 16px;
  right: 16px;
  z-index: 11;
  width: 220px;
  padding: 12px;
  border-radius: 12px;
  background: rgba(4, 10, 30, 0.62);
  border: 1px solid rgba(105, 140, 235, 0.4);
  backdrop-filter: blur(8px);
  color: #d9e7ff;
  font-size: 12px;
  font-family: 'Segoe UI', Arial, sans-serif;
}

.panel-row {
  display: flex;
  align-items: center;
  gap: 8px;
}

.panel-row + .panel-row {
  margin-top: 10px;
}

.panel-row input[type='range'] {
  flex: 1;
  accent-color: #6b8ef5;
}

.panel-row input[type='range']:disabled {
  opacity: 0.4;
}

.panel-toggle {
  justify-content: flex-start;
}

/* ── Planet Info Modal ───────────────────────────────────────────────────── */
.planet-info-modal {
  position: absolute;
  bottom: 20px;
  left: 20px;
  z-index: 12;
  width: 260px;
  padding: 16px;
  border-radius: 12px;
  background: rgba(4, 10, 30, 0.75);
  border: 1px solid rgba(105, 140, 235, 0.5);
  backdrop-filter: blur(10px);
  color: #d9e7ff;
  font-family: 'Segoe UI', Arial, sans-serif;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.6);
  animation: fade-in 0.2s ease-out;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  border-bottom: 1px solid rgba(105, 140, 235, 0.3);
  padding-bottom: 8px;
}

.modal-header h3 {
  margin: 0;
  font-size: 16px;
  letter-spacing: 1px;
}

.close-btn {
  background: transparent;
  border: none;
  color: #8faef9;
  font-size: 20px;
  cursor: pointer;
  line-height: 1;
  padding: 0 4px;
}

.close-btn:hover {
  color: #fff;
}

.modal-content p {
  margin: 6px 0;
  font-size: 13px;
  line-height: 1.4;
  color: #b3ccff;
}

.modal-content strong {
  color: #e6f0ff;
}

@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

/* ── Pause button ────────────────────────────────────────────────────────── */
.pause-btn {
  width: 100%;
  padding: 5px 0;
  border-radius: 7px;
  border: 1px solid rgba(120, 160, 255, 0.45);
  background: rgba(30, 50, 110, 0.55);
  color: #d9e7ff;
  font-size: 12px;
  font-family: 'Segoe UI', Arial, sans-serif;
  cursor: pointer;
  transition: background 0.15s;
}

.pause-btn:hover {
  background: rgba(55, 85, 170, 0.65);
}

/* ── Planet legend ─────────────────────────��─────────────────────────────── */
.legend-divider {
  margin: 10px 0 8px;
  border-top: 1px solid rgba(105, 140, 235, 0.3);
}

.legend {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5px 10px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 5px;
}

.legend-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.legend-name {
  font-size: 11px;
  color: rgba(200, 220, 255, 0.82);
}
</style>
