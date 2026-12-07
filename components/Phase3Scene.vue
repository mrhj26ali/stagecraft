<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import * as THREE from 'three'
import { FontLoader } from 'three/examples/jsm/loaders/FontLoader.js'
import { TextGeometry } from 'three/examples/jsm/geometries/TextGeometry.js'
import gsap from 'gsap'
import { verifaiTypeface } from './verifaiTypeface'

/**
 * One persistent 3D space. The camera glides between poses and a field of
 * "token" chips re-composes (scatter, layers, hub, steps, funnel, ring...)
 * every time `view` changes. The extruded VerifAI letters stay where they
 * were built, so the hero is always one camera move away.
 */
const props = defineProps<{ view: number }>()

const COBALT = 0x0f4c81
const TEAL = 0x0d9488
const SLATE = 0x64748b
const CHIP_COUNT = 54
const WORD = 'VerifAI'
const CX = 3.2 // horizontal centre of the 3D subject (right half of the frame)

type Vec3 = [number, number, number]
interface Pose { cam: Vec3; look: Vec3 }
interface Slot { p: Vec3; r: Vec3; s: number }
type LayoutKind = 'scatterA' | 'scatterB' | 'scatterFar' | 'layers' | 'hub' | 'floor' | 'steps' | 'funnel' | 'ring'

// Camera poses, one per view. Tune here.
const POSES: Pose[] = [
  { cam: [0, 2.7, 12.5], look: [0, 0.85, 0] }, // 0 hero
  { cam: [0, 3.4, 11.5], look: [0, 2.3, -1] }, // 1 where we stand (layers)
  { cam: [0, 3.0, 11.5], look: [0, 2.4, -1] }, // 2 toolbox (hub)
  { cam: [1.2, 4.6, 17.5], look: [0, 1.6, -2.5] }, // 3 protocol
  { cam: [0, 8.5, 6.5], look: [0, 0, -1.5] }, // 4 audits
  { cam: [0, 3.2, 12], look: [0, 3.0, -6] }, // 5 train signals
  { cam: [0, 8.5, 6.5], look: [0, 0, -1.5] }, // 6 label stage
  { cam: [1.2, 4.6, 17.5], look: [0, 1.6, -2.5] }, // 7 dev retrieval
  { cam: [0, 3.0, 12.5], look: [0, 2.2, -3] }, // 8 ladder (steps)
  { cam: [0, 3.2, 12], look: [0, 2.6, -3] }, // 9 funnel
  { cam: [0, 3.2, 12], look: [0, 3.0, -6] }, // 10 why
  { cam: [0, 3.0, 11.5], look: [0, 2.4, -1] }, // 11 verdict (ring)
  { cam: [1.2, 4.6, 17.5], look: [0, 1.6, -2.5] }, // 12 phase 4
  { cam: [0, 3.2, 12], look: [0, 3.0, -6] }, // 13 limits
]
const LAYOUTS: LayoutKind[] = [
  'scatterA', 'layers', 'hub', 'scatterFar', 'floor', 'scatterB', 'floor',
  'scatterFar', 'steps', 'funnel', 'scatterA', 'ring', 'scatterFar', 'scatterB',
]
const CHIP_OPACITY = [0.95, 1, 1, 0.2, 0.16, 0.2, 0.16, 0.2, 0.3, 0.4, 0.22, 1, 0.2, 0.28]
const only = (...views: number[]): number[] => POSES.map((_, k) => (views.includes(k) ? 1 : 0))
const PLANES_ON = only(1)
const HUB_ON = only(2, 11)

const STEP_COUNTS = [12, 12, 10, 11, 9]
const FUNNEL_COUNTS = [22, 14, 10, 8]
const LAYER_Y = [0.9, 2.3, 3.7]
const TILT = -1.15

const host = ref<HTMLDivElement | null>(null)

interface Chip { root: THREE.Group; bob: THREE.Group; body: THREE.Mesh }

let renderer: THREE.WebGLRenderer | null = null
let scene: THREE.Scene | null = null
let camera: THREE.PerspectiveCamera | null = null
let resizeObserver: ResizeObserver | null = null
let titleMat: THREE.MeshStandardMaterial | null = null
let contactMat: THREE.MeshBasicMaterial | null = null
let planeMat: THREE.MeshStandardMaterial | null = null
let edgeMat: THREE.LineBasicMaterial | null = null
let hubMat: THREE.MeshStandardMaterial | null = null
const chipMats: THREE.Material[] = []
const fadeMats: THREE.Material[] = []
const chips: Chip[] = []
const letters: THREE.Mesh[] = []
const rig = { px: 0, py: 3, pz: 11, lx: 0, ly: 1, lz: 0 }
const disposables: Array<{ dispose: () => void }> = []

const reduceMotion = (): boolean =>
  typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches

function rnd(k: number, seed: number): number {
  const x = Math.sin(k * 127.1 + seed * 311.7) * 43758.5453
  return x - Math.floor(x)
}

function stack(counts: number[], i: number): { col: number; row: number } {
  let rest = i
  for (let c = 0; c < counts.length; c++) {
    if (rest < counts[c]) return { col: c, row: rest }
    rest -= counts[c]
  }
  return { col: counts.length - 1, row: 0 }
}

function scatter(i: number, seed: number, far: boolean): Slot {
  if (i === 0) {
    return { p: far ? [4.5, 3.4, -9] : [5.4, 1.7, -2.6], r: [0, -0.35, 0.04], s: far ? 1.1 : 1.15 }
  }
  const spread = far ? 30 : 26
  return {
    p: [(rnd(i * 3, seed) - 0.5) * spread, 0.8 + rnd(i * 3 + 1, seed) * (far ? 6 : 4.2), -5 - rnd(i * 3 + 2, seed) * (far ? 14 : 11)],
    r: [(rnd(i * 5, seed) - 0.5) * 0.25, (rnd(i * 7, seed) - 0.5) * 1.3, (rnd(i * 11, seed) - 0.5) * 0.3],
    s: 0.75 + rnd(i * 13, seed) * 0.5,
  }
}

function slotFor(kind: LayoutKind, i: number): Slot {
  switch (kind) {
    case 'scatterA': return scatter(i, 1, false)
    case 'scatterB': return scatter(i, 4, false)
    case 'scatterFar': return scatter(i, 2, true)
    case 'layers': {
      // three tilted sheets: lexical, syntactic, semantic
      const layer = i % 3
      const k = Math.floor(i / 3)
      const u = ((k % 6) - 2.5) * 0.62
      const v = (Math.floor(k / 6) - 1) * 0.6
      return {
        p: [CX + u, LAYER_Y[layer] + v * Math.cos(TILT), -1 + v * Math.sin(TILT) + 0.05],
        r: [TILT, 0, 0],
        s: 0.55,
      }
    }
    case 'hub': {
      // six signal clusters orbiting one shared interface ring
      const k = i % 6
      const j = Math.floor(i / 6)
      const a = (k / 6) * Math.PI * 2 + 0.3
      const b = (j / 9) * Math.PI * 2
      return {
        p: [CX + Math.cos(a) * 2.1 + Math.cos(b) * 0.55, 2.4 + Math.sin(a) * 1.7 + Math.sin(b) * 0.38, -1 + (j % 3) * 0.05],
        r: [0, -0.15, 0],
        s: 0.5,
      }
    }
    case 'steps': {
      const { col, row } = stack(STEP_COUNTS, i)
      return { p: [CX + (col - 2) * 1.15, 0.3 + row * 0.38, -3], r: [0, -0.2, 0], s: 0.7 }
    }
    case 'funnel': {
      const { col, row } = stack(FUNNEL_COUNTS, i)
      return { p: [CX + (col - 1.5) * 1.3, 0.3 + row * 0.26, -1.5], r: [0, -0.25, 0], s: 0.45 }
    }
    case 'floor': {
      const col = i % 9
      const row = Math.floor(i / 9)
      return { p: [CX + (col - 4) * 1.15, 0.03, -1.5 + (row - 2.5) * 1.2], r: [-Math.PI / 2, 0, 0], s: 0.8 }
    }
    case 'ring': {
      const outer = i < 36
      const n = outer ? 36 : 18
      const idx = outer ? i : i - 36
      const a = (idx / n) * Math.PI * 2
      const r = outer ? 2.2 : 1.25
      return { p: [CX + Math.cos(a) * r, 2.4 + Math.sin(a) * r, -1], r: [0, 0, a + Math.PI / 2], s: outer ? 0.5 : 0.4 }
    }
  }
}

function makeContactShadow(width: number, depth: number): THREE.Mesh {
  const c = document.createElement('canvas')
  c.width = 256
  c.height = 64
  const ctx = c.getContext('2d')
  if (ctx) {
    ctx.translate(128, 32)
    ctx.scale(1, 0.25)
    const g = ctx.createRadialGradient(0, 0, 4, 0, 0, 128)
    g.addColorStop(0, 'rgba(15,40,70,0.4)')
    g.addColorStop(0.55, 'rgba(15,40,70,0.13)')
    g.addColorStop(1, 'rgba(15,40,70,0)')
    ctx.fillStyle = g
    ctx.fillRect(-128, -128, 256, 256)
  }
  const tex = new THREE.CanvasTexture(c)
  tex.colorSpace = THREE.SRGBColorSpace
  const mat = new THREE.MeshBasicMaterial({ map: tex, transparent: true, depthWrite: false })
  const geo = new THREE.PlaneGeometry(width, depth)
  disposables.push(tex, mat, geo)
  const m = new THREE.Mesh(geo, mat)
  m.rotation.x = -Math.PI / 2
  m.position.set(0, 0.006, 0.15)
  return m
}

function buildTitle(s: THREE.Scene): void {
  const font = new FontLoader().parse(verifaiTypeface as unknown as Parameters<FontLoader['parse']>[0])
  const mat = new THREE.MeshStandardMaterial({ color: COBALT, roughness: 0.34, metalness: 0.08, transparent: true })
  disposables.push(mat)
  titleMat = mat
  fadeMats.push(mat)
  const group = new THREE.Group()
  let cursor = 0
  const opts = {
    font, size: 1, depth: 0.24, height: 0.24, curveSegments: 12,
    bevelEnabled: true, bevelThickness: 0.03, bevelSize: 0.02, bevelSegments: 3,
  } as ConstructorParameters<typeof TextGeometry>[1]
  for (const ch of WORD) {
    const geo = new TextGeometry(ch, opts)
    disposables.push(geo)
    const mesh = new THREE.Mesh(geo, mat)
    mesh.castShadow = true
    mesh.receiveShadow = true
    mesh.position.x = cursor
    group.add(mesh)
    letters.push(mesh)
    const glyph = (verifaiTypeface.glyphs as Record<string, { ha: number }>)[ch]
    cursor += (glyph ? glyph.ha / 1000 : 0.6) + 0.045
  }
  const targetWidth = 6.8
  const k = targetWidth / cursor
  group.scale.setScalar(k)
  group.position.set(-targetWidth / 2, 0, -0.2)
  const shadow = makeContactShadow(targetWidth + 2.4, 2.4)
  shadow.position.set(0, 0.006, 0.05)
  contactMat = shadow.material as THREE.MeshBasicMaterial
  fadeMats.push(contactMat)
  s.add(shadow)
  s.add(group)
}

function buildChips(s: THREE.Scene): void {
  const colors = [COBALT, SLATE, TEAL] // lexical, syntactic, semantic
  const bodyMats = colors.map((c) => new THREE.MeshStandardMaterial({ color: c, roughness: 0.55, transparent: true }))
  const barMat = new THREE.MeshBasicMaterial({ color: 0xffffff, transparent: true })
  chipMats.push(...bodyMats, barMat)
  fadeMats.push(...bodyMats, barMat)
  const bodyGeo = new THREE.BoxGeometry(0.9, 0.5, 0.12)
  const barGeo = new THREE.BoxGeometry(0.62, 0.07, 0.01)
  const barGeo2 = new THREE.BoxGeometry(0.38, 0.07, 0.01)
  disposables.push(...bodyMats, barMat, bodyGeo, barGeo, barGeo2)

  for (let i = 0; i < CHIP_COUNT; i++) {
    const root = new THREE.Group()
    const bob = new THREE.Group()
    const body = new THREE.Mesh(bodyGeo, bodyMats[i % 3])
    body.castShadow = true
    bob.add(body)
    const bar = new THREE.Mesh(barGeo, barMat)
    bar.position.set(0, 0.07, 0.066)
    bob.add(bar)
    const bar2 = new THREE.Mesh(barGeo2, barMat)
    bar2.position.set(-0.12, -0.08, 0.066)
    bob.add(bar2)
    root.add(bob)
    s.add(root)
    chips.push({ root, bob, body })
  }
}

function buildLayers(s: THREE.Scene): void {
  planeMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.9, transparent: true, opacity: 0, side: THREE.DoubleSide })
  edgeMat = new THREE.LineBasicMaterial({ color: 0x9fb6d0, transparent: true, opacity: 0 })
  planeMat.visible = false
  edgeMat.visible = false
  const geo = new THREE.PlaneGeometry(4.2, 2.3)
  const edges = new THREE.EdgesGeometry(geo)
  disposables.push(planeMat, edgeMat, geo, edges)
  fadeMats.push(planeMat, edgeMat)
  for (const y of LAYER_Y) {
    const g = new THREE.Group()
    g.position.set(CX, y, -1)
    g.rotation.x = TILT
    const plane = new THREE.Mesh(geo, planeMat)
    plane.receiveShadow = true
    plane.position.z = -0.02
    g.add(plane)
    g.add(new THREE.LineSegments(edges, edgeMat))
    s.add(g)
  }
}

function buildHub(s: THREE.Scene): void {
  hubMat = new THREE.MeshStandardMaterial({ color: COBALT, roughness: 0.4, transparent: true, opacity: 0 })
  hubMat.visible = false
  const geo = new THREE.TorusGeometry(0.8, 0.05, 16, 72)
  disposables.push(hubMat, geo)
  fadeMats.push(hubMat)
  const ring = new THREE.Mesh(geo, hubMat)
  ring.position.set(CX, 2.4, -1)
  s.add(ring)
}

function fade(mat: THREE.Material, to: number, d: number, delay = 0): void {
  mat.transparent = true
  if (d === 0) {
    gsap.killTweensOf(mat)
    mat.opacity = to
    mat.visible = to > 0.01
    return
  }
  if (to > 0.01) mat.visible = true
  gsap.to(mat, {
    opacity: to, duration: d, delay, ease: 'power2.inOut', overwrite: 'auto',
    onUpdate: () => { mat.visible = mat.opacity > 0.01 },
    onComplete: () => { mat.visible = mat.opacity > 0.01 },
  })
}

function applyView(v: number, immediate: boolean): void {
  const view = Math.max(0, Math.min(POSES.length - 1, Math.round(v)))
  const d = immediate || reduceMotion() ? 0 : 1.9
  const pose = POSES[view]
  gsap.to(rig, {
    px: pose.cam[0], py: pose.cam[1], pz: pose.cam[2],
    lx: pose.look[0], ly: pose.look[1], lz: pose.look[2],
    duration: d, ease: 'power3.inOut', overwrite: 'auto',
  })
  const kind = LAYOUTS[view]
  chips.forEach((ch, i) => {
    const slot = slotFor(kind, i)
    const delay = d === 0 ? 0 : i * 0.014
    gsap.to(ch.root.position, { x: slot.p[0], y: slot.p[1], z: slot.p[2], duration: d, delay, ease: 'power3.inOut', overwrite: 'auto' })
    gsap.to(ch.root.rotation, { x: slot.r[0], y: slot.r[1], z: slot.r[2], duration: d, delay, ease: 'power3.inOut', overwrite: 'auto' })
    gsap.to(ch.root.scale, { x: slot.s, y: slot.s, z: slot.s, duration: d, delay, ease: 'power3.inOut', overwrite: 'auto' })
    ch.body.castShadow = CHIP_OPACITY[view] > 0.5
  })
  chipMats.forEach((m) => fade(m, CHIP_OPACITY[view], d))
  if (planeMat) fade(planeMat, PLANES_ON[view] * 0.55, d)
  if (edgeMat) fade(edgeMat, PLANES_ON[view], d)
  if (hubMat) fade(hubMat, HUB_ON[view], d)
  fadeTitle(view === 0, d)
}

// The letters dissolve while the chips take over, and return whenever the hero is revisited.
function fadeTitle(show: boolean, d: number): void {
  const wait = show ? d * 0.3 : 0
  if (titleMat) fade(titleMat, show ? 1 : 0, d, wait)
  if (contactMat) fade(contactMat, show ? 1 : 0, d, wait)
  letters.forEach((l) => { l.castShadow = show })
}

function introTitle(): void {
  if (letters.length === 0) return
  if (reduceMotion()) return
  letters.forEach((m, i) => {
    gsap.fromTo(m.rotation, { x: -1.35 }, { x: 0, duration: 1.15, delay: 0.15 + i * 0.07, ease: 'back.out(1.5)' })
    gsap.fromTo(m.position, { z: -1.6 }, { z: 0, duration: 1.15, delay: 0.15 + i * 0.07, ease: 'power3.out' })
  })
}

function resize(): void {
  const el = host.value
  if (!el || !renderer || !camera) return
  const w = Math.max(1, el.clientWidth)
  const h = Math.max(1, el.clientHeight)
  // Slidev scales the slide with a CSS transform: render at the on-screen pixel density.
  const onScreen = el.getBoundingClientRect().width / w || 1
  renderer.setPixelRatio(Math.min(3, (window.devicePixelRatio || 1) * onScreen))
  renderer.setSize(w, h)
  camera.aspect = w / h
  camera.updateProjectionMatrix()
}

function frame(ms: number): void {
  if (!renderer || !scene || !camera) return
  const t = ms / 1000
  if (!reduceMotion()) {
    chips.forEach((ch, i) => {
      ch.bob.position.y = Math.sin(t * 0.7 + i * 1.7) * 0.05
    })
  }
  camera.position.set(rig.px, rig.py, rig.pz)
  camera.lookAt(rig.lx, rig.ly, rig.lz)
  renderer.render(scene, camera)
}

function init(): void {
  const el = host.value
  if (!el) return
  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(32, 16 / 9, 0.1, 120)
  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  renderer.setClearColor(0x000000, 0)
  renderer.shadowMap.enabled = true
  // PCFSoftShadowMap was folded into PCFShadowMap in three r182+.
  renderer.shadowMap.type = Number(THREE.REVISION) >= 182 ? THREE.PCFShadowMap : THREE.PCFSoftShadowMap
  el.appendChild(renderer.domElement)

  const hemi = new THREE.HemisphereLight(0xffffff, 0xcfd9e6, 1.15)
  scene.add(hemi)
  const key = new THREE.DirectionalLight(0xffffff, 2.6)
  key.position.set(-7, 9, 5)
  key.target.position.set(0, 0, -2)
  key.castShadow = true
  key.shadow.mapSize.set(2048, 2048)
  key.shadow.camera.left = -18
  key.shadow.camera.right = 18
  key.shadow.camera.top = 14
  key.shadow.camera.bottom = -14
  key.shadow.camera.near = 1
  key.shadow.camera.far = 40
  key.shadow.bias = -0.0004
  key.shadow.normalBias = 0.02
  key.shadow.radius = 5
  scene.add(key, key.target)
  const fill = new THREE.DirectionalLight(0xdbe8ff, 0.6)
  fill.position.set(8, 3, 9)
  scene.add(fill)

  const floorGeo = new THREE.PlaneGeometry(120, 120)
  const floorMat = new THREE.ShadowMaterial({ color: 0x0f2846, opacity: 0.2 })
  disposables.push(floorGeo, floorMat)
  const floor = new THREE.Mesh(floorGeo, floorMat)
  floor.rotation.x = -Math.PI / 2
  floor.receiveShadow = true
  scene.add(floor)

  buildTitle(scene)
  buildChips(scene)
  buildLayers(scene)
  buildHub(scene)
  resize()
  applyView(props.view, true)
  if (props.view === 0) introTitle()
  renderer.setAnimationLoop(frame)

  resizeObserver = new ResizeObserver(resize)
  resizeObserver.observe(el)
  window.addEventListener('resize', resize)
}

function teardown(): void {
  window.removeEventListener('resize', resize)
  resizeObserver?.disconnect()
  resizeObserver = null
  gsap.killTweensOf(rig)
  letters.forEach((m) => { gsap.killTweensOf(m.rotation); gsap.killTweensOf(m.position) })
  chips.forEach((ch) => {
    gsap.killTweensOf(ch.root.position)
    gsap.killTweensOf(ch.root.rotation)
    gsap.killTweensOf(ch.root.scale)
  })
  fadeMats.forEach((m) => gsap.killTweensOf(m))
  if (renderer) {
    renderer.setAnimationLoop(null)
    renderer.dispose()
    renderer.forceContextLoss()
    renderer.domElement.remove()
  }
  disposables.splice(0).forEach((d) => d.dispose())
  chips.length = 0
  letters.length = 0
  chipMats.length = 0
  fadeMats.length = 0
  titleMat = null
  contactMat = null
  planeMat = null
  edgeMat = null
  hubMat = null
  scene = null
  camera = null
  renderer = null
}

watch(() => props.view, (v, old) => {
  applyView(v, false)
  if (v === 0 && old !== 0) introTitle()
})

onMounted(init)
onBeforeUnmount(teardown)
</script>

<template>
  <div ref="host" class="gallery-scene" aria-hidden="true" />
</template>

<style scoped>
.gallery-scene {
  position: absolute;
  inset: 0;
  overflow: hidden;
}
.gallery-scene :deep(canvas) {
  display: block;
}
</style>
