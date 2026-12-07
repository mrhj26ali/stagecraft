<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import * as THREE from 'three'
import { FontLoader } from 'three/examples/jsm/loaders/FontLoader.js'
import { TextGeometry } from 'three/examples/jsm/geometries/TextGeometry.js'
import gsap from 'gsap'
import { verifaiTypeface } from './verifaiTypeface'

/**
 * One persistent 3D space. The camera glides between poses and a stack of
 * "abstract" sheets re-composes (scatter → wall → fan → floor → scatter)
 * every time `view` changes. The extruded VerifAI letters stay where they
 * were built, so the hero is always one camera move away.
 */
const props = defineProps<{ view: number }>()

const COBALT = 0x0f4c81
const AMBER = 0xd97706
const SHEET_COUNT = 36
const WORD = 'VerifAI'

type Vec3 = [number, number, number]
interface Pose { cam: Vec3; look: Vec3 }
interface Slot { p: Vec3; r: Vec3; s: number }
type LayoutKind = 'scatterA' | 'wall' | 'fan' | 'floor' | 'scatterFar' | 'scatterB'

// Camera poses, one per view. Tune here.
const POSES: Pose[] = [
  { cam: [0, 2.7, 12.5], look: [0, 0.85, 0] },
  { cam: [-0.4, 3.2, 10.5], look: [-0.4, 3.0, -3] },
  { cam: [0.8, 2.4, 10.5], look: [0.8, 1.9, -1] },
  { cam: [0, 8.5, 6.5], look: [0, 0, -1.5] },
  { cam: [0, 3.2, 12], look: [0, 3.0, -6] },
  { cam: [1.2, 4.6, 17.5], look: [0, 1.6, -2.5] },
]
const LAYOUTS: LayoutKind[] = ['scatterA', 'wall', 'fan', 'floor', 'scatterFar', 'scatterB']
const SHEET_OPACITY = [0.95, 1, 1, 0.16, 0.2, 0.28]

const host = ref<HTMLDivElement | null>(null)

interface Sheet {
  root: THREE.Group
  bob: THREE.Group
  paper: THREE.Mesh
}

let renderer: THREE.WebGLRenderer | null = null
let scene: THREE.Scene | null = null
let camera: THREE.PerspectiveCamera | null = null
let resizeObserver: ResizeObserver | null = null
let paperMat: THREE.MeshStandardMaterial | null = null
const sheetMats: THREE.Material[] = []
let titleMat: THREE.MeshStandardMaterial | null = null
let contactMat: THREE.MeshBasicMaterial | null = null
const sheets: Sheet[] = []
const letters: THREE.Mesh[] = []
const rig = { px: 0, py: 3, pz: 11, lx: 0, ly: 1, lz: 0 }
const disposables: Array<{ dispose: () => void }> = []

const reduceMotion = (): boolean =>
  typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches

function rnd(k: number, seed: number): number {
  const x = Math.sin(k * 127.1 + seed * 311.7) * 43758.5453
  return x - Math.floor(x)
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
    case 'wall': {
      if (i === 0) return { p: [3.6, 3.2, -1.2], r: [0, -0.18, 0], s: 1.5 }
      const cols = 9
      const col = i % cols
      const row = Math.floor(i / cols)
      return { p: [3.0 + (col - 4) * 0.74, 3.0 + (1.5 - row) * 0.95, -3.4], r: [0, 0, 0], s: 0.55 }
    }
    case 'fan': {
      const k = i - 17.5
      if (i === 0) return { p: [4.4, 2.5, 0.2], r: [0, -0.3, 0], s: 1.3 }
      return { p: [3.2 + k * 0.19, 1.3 + (1 - Math.cos(k * 0.045)) * 6, -1.5 - Math.abs(k) * 0.03], r: [0, -0.25, -k * 0.04], s: 0.95 }
    }
    case 'floor': {
      const cols = 9
      const col = i % cols
      const row = Math.floor(i / cols)
      return { p: [(col - 4) * 1.15, 0.03, -1.5 + (row - 1.5) * 1.5], r: [-Math.PI / 2, 0, 0], s: 0.9 }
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
  const mat = new THREE.MeshStandardMaterial({ color: COBALT, roughness: 0.34, metalness: 0.08 })
  disposables.push(mat)
  titleMat = mat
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
  s.add(shadow)
  s.add(group)
}

function buildSheets(s: THREE.Scene): void {
  paperMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.92, transparent: true, opacity: 1 })
  const rimMat = new THREE.MeshStandardMaterial({ color: AMBER, roughness: 0.6 })
  const lineMat = new THREE.MeshBasicMaterial({ color: 0xd3dbe6 })
  const titleMat = new THREE.MeshBasicMaterial({ color: 0x9fb6d0 })
  const evidenceMat = new THREE.MeshBasicMaterial({ color: AMBER })
  const paperGeo = new THREE.BoxGeometry(1, 1.3, 0.03)
  const rimGeo = new THREE.BoxGeometry(1.07, 1.37, 0.02)
  const lineGeo = new THREE.BoxGeometry(1, 0.05, 0.004)
  for (const m of [lineMat, titleMat, evidenceMat]) m.transparent = true
  sheetMats.push(paperMat, rimMat, lineMat, titleMat, evidenceMat)
  rimMat.transparent = true
  disposables.push(paperMat, rimMat, lineMat, titleMat, evidenceMat, paperGeo, rimGeo, lineGeo)

  for (let i = 0; i < SHEET_COUNT; i++) {
    const root = new THREE.Group()
    const bob = new THREE.Group()
    const paper = new THREE.Mesh(paperGeo, paperMat)
    paper.castShadow = true
    bob.add(paper)
    const rows: Array<{ y: number; w: number; mat: THREE.Material }> = [
      { y: 0.46, w: 0.66, mat: i === 0 ? evidenceMat : titleMat },
      { y: 0.28, w: 0.74, mat: lineMat },
      { y: 0.14, w: 0.7, mat: i === 0 ? evidenceMat : lineMat },
      { y: 0.0, w: 0.74, mat: lineMat },
      { y: -0.14, w: 0.72, mat: lineMat },
      { y: -0.28, w: 0.4, mat: lineMat },
    ]
    for (const row of rows) {
      const line = new THREE.Mesh(lineGeo, row.mat)
      line.scale.x = row.w
      line.position.set(row.w === 0.4 ? -0.17 : 0, row.y, 0.02)
      bob.add(line)
    }
    if (i === 0) {
      const rim = new THREE.Mesh(rimGeo, rimMat)
      rim.position.z = -0.012
      bob.add(rim)
    }
    root.add(bob)
    s.add(root)
    sheets.push({ root, bob, paper })
  }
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
  sheets.forEach((sh, i) => {
    const slot = slotFor(kind, i)
    const delay = d === 0 ? 0 : i * 0.014
    gsap.to(sh.root.position, { x: slot.p[0], y: slot.p[1], z: slot.p[2], duration: d, delay, ease: 'power3.inOut', overwrite: 'auto' })
    gsap.to(sh.root.rotation, { x: slot.r[0], y: slot.r[1], z: slot.r[2], duration: d, delay, ease: 'power3.inOut', overwrite: 'auto' })
    gsap.to(sh.root.scale, { x: slot.s, y: slot.s, z: slot.s, duration: d, delay, ease: 'power3.inOut', overwrite: 'auto' })
    sh.paper.castShadow = SHEET_OPACITY[view] > 0.5
  })
  sheetMats.forEach((m) => gsap.to(m, { opacity: SHEET_OPACITY[view], duration: d, overwrite: 'auto' }))
  fadeTitle(view === 0, d)
}

// The letters dissolve while the sheets take over, and return whenever the hero is revisited.
function fadeTitle(show: boolean, d: number): void {
  const fadeIn = show ? d * 0.3 : 0
  if (titleMat) {
    const m = titleMat
    m.transparent = true
    gsap.to(m, { opacity: show ? 1 : 0, duration: d, delay: fadeIn, overwrite: 'auto', onUpdate: () => { m.transparent = m.opacity < 0.999; m.visible = m.opacity > 0.01 } })
  }
  if (contactMat) {
    const c = contactMat
    gsap.to(c, { opacity: show ? 1 : 0, duration: d, delay: fadeIn, overwrite: 'auto', onUpdate: () => { c.visible = c.opacity > 0.01 } })
  }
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
    sheets.forEach((sh, i) => {
      sh.bob.position.y = Math.sin(t * 0.7 + i * 1.7) * 0.05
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
  buildSheets(scene)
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
  sheets.forEach((sh) => {
    gsap.killTweensOf(sh.root.position)
    gsap.killTweensOf(sh.root.rotation)
    gsap.killTweensOf(sh.root.scale)
  })
  sheetMats.forEach((m) => gsap.killTweensOf(m))
  if (titleMat) gsap.killTweensOf(titleMat)
  if (contactMat) gsap.killTweensOf(contactMat)
  if (renderer) {
    renderer.setAnimationLoop(null)
    renderer.dispose()
    renderer.forceContextLoss()
    renderer.domElement.remove()
  }
  disposables.splice(0).forEach((d) => d.dispose())
  sheets.length = 0
  letters.length = 0
  sheetMats.length = 0
  paperMat = null
  titleMat = null
  contactMat = null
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
