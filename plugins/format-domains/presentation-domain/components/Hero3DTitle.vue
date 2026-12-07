<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'
import { FontLoader } from 'three/examples/jsm/loaders/FontLoader.js'
import { TextGeometry } from 'three/examples/jsm/geometries/TextGeometry.js'

const props = defineProps<{
  title: string
  subtitle: string
  phase: string
  author: string
  github: string
}>()

const container = ref<HTMLDivElement>()
let scene: THREE.Scene
let camera: THREE.PerspectiveCamera
let renderer: THREE.WebGLRenderer
let animationId: number

onMounted(() => {
  if (!container.value) return

  // Scene setup
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0xF4F6F9)

  // Camera
  camera = new THREE.PerspectiveCamera(
    50,
    window.innerWidth / window.innerHeight,
    0.1,
    1000
  )
  camera.position.z = 15

  // Renderer
  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap
  container.value.appendChild(renderer.domElement)

  // Lighting
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(ambientLight)

  const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
  directionalLight.position.set(5, 10, 7)
  directionalLight.castShadow = true
  directionalLight.shadow.mapSize.width = 2048
  directionalLight.shadow.mapSize.height = 2048
  directionalLight.shadow.camera.near = 0.5
  directionalLight.shadow.camera.far = 50
  scene.add(directionalLight)

  const pointLight = new THREE.PointLight(0x0D9488, 0.5)
  pointLight.position.set(-5, 5, 5)
  scene.add(pointLight)

  // Load font and create text
  const loader = new FontLoader()
  loader.load('https://threejs.org/examples/fonts/helvetiker_bold.typeface.json', (font) => {
    // Main title
    const titleGeometry = new TextGeometry(props.title, {
      font: font,
      size: 2,
      height: 0.5,
      curveSegments: 12,
      bevelEnabled: true,
      bevelThickness: 0.03,
      bevelSize: 0.02,
      bevelOffset: 0,
      bevelSegments: 5
    })

    const titleMaterial = new THREE.MeshPhongMaterial({
      color: 0x0F4C81,
      specular: 0x0D9488,
      shininess: 30
    })

    const titleMesh = new THREE.Mesh(titleGeometry, titleMaterial)
    titleMesh.castShadow = true
    titleMesh.receiveShadow = true
    titleGeometry.computeBoundingBox()
    const titleCenterOffset = -0.5 * (titleGeometry.boundingBox!.max.x - titleGeometry.boundingBox!.min.x)
    titleMesh.position.set(titleCenterOffset, 2, 0)
    scene.add(titleMesh)

    // Subtitle
    const subtitleGeometry = new TextGeometry(props.subtitle, {
      font: font,
      size: 0.8,
      height: 0.2,
      curveSegments: 8,
      bevelEnabled: true,
      bevelThickness: 0.02,
      bevelSize: 0.01,
      bevelSegments: 3
    })

    const subtitleMaterial = new THREE.MeshPhongMaterial({
      color: 0x0D9488,
      specular: 0xD97706,
      shininess: 20
    })

    const subtitleMesh = new THREE.Mesh(subtitleGeometry, subtitleMaterial)
    subtitleMesh.castShadow = true
    subtitleGeometry.computeBoundingBox()
    const subtitleCenterOffset = -0.5 * (subtitleGeometry.boundingBox!.max.x - subtitleGeometry.boundingBox!.min.x)
    subtitleMesh.position.set(subtitleCenterOffset, -0.5, 0)
    scene.add(subtitleMesh)

    // Phase text
    const phaseGeometry = new TextGeometry(props.phase, {
      font: font,
      size: 0.4,
      height: 0.1,
      curveSegments: 6
    })

    const phaseMaterial = new THREE.MeshPhongMaterial({
      color: 0xD97706
    })

    const phaseMesh = new THREE.Mesh(phaseGeometry, phaseMaterial)
    phaseGeometry.computeBoundingBox()
    const phaseCenterOffset = -0.5 * (phaseGeometry.boundingBox!.max.x - phaseGeometry.boundingBox!.min.x)
    phaseMesh.position.set(phaseCenterOffset, -2, 0)
    scene.add(phaseMesh)

    // Ground plane for shadows
    const groundGeometry = new THREE.PlaneGeometry(50, 50)
    const groundMaterial = new THREE.ShadowMaterial({ opacity: 0.2 })
    const ground = new THREE.Mesh(groundGeometry, groundMaterial)
    ground.position.y = -3
    ground.rotation.x = -Math.PI / 2
    ground.receiveShadow = true
    scene.add(ground)
  })

  // Animation
  const animate = () => {
    animationId = requestAnimationFrame(animate)
    
    // Gentle rotation
    scene.rotation.y += 0.001
    
    renderer.render(scene, camera)
  }
  animate()

  // Handle resize
  window.addEventListener('resize', handleResize)
})

const handleResize = () => {
  if (!container.value) return
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
}

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  window.removeEventListener('resize', handleResize)
  if (renderer) {
    renderer.dispose()
  }
  if (container.value && renderer.domElement) {
    container.value.removeChild(renderer.domElement)
  }
})
</script>

<template>
  <div ref="container" class="absolute inset-0"></div>
  <div class="absolute bottom-20 left-0 right-0 text-center z-10">
    <p class="text-2xl mb-2" style="color: #0F4C81;">{{ author }}</p>
    <a :href="`https://${github}`" class="text-lg hover:underline" style="color: #0D9488;">
      {{ github }}
    </a>
  </div>
</template>

<style scoped>
div {
  position: relative;
}
</style>