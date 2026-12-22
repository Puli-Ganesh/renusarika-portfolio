<template>
  <div ref="host" class="three-artifact" :aria-label="description" role="img">
    <div class="webgl-fallback" aria-hidden="true"><div class="fallback-ring"></div><div class="fallback-core"></div></div>
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref, watch } from 'vue'
import * as THREE from 'three'

const props = defineProps({
  kind: { type: String, default: 'hero' },
  exploded: { type: Boolean, default: false },
  description: { type: String, default: 'Interactive three dimensional sculpture' }
})
const host = ref(null)
let renderer, scene, camera, group, clock, raf, observer, resizeObserver, visible = true
let layerParts = []
let pointer = { x: 0, y: 0 }
let reduced = false
let onPointer
const disposables = []

function material(color, metalness = 0.2, roughness = 0.35, emissive = 0, intensity = 0) {
  return new THREE.MeshStandardMaterial({ color, metalness, roughness, emissive, emissiveIntensity: intensity })
}
function addMesh(geometry, mat, position, parent = group) {
  const mesh = new THREE.Mesh(geometry, mat)
  mesh.position.set(...position)
  parent.add(mesh)
  disposables.push(geometry, mat)
  return mesh
}
function addRing(radius, tube, color, tilt, position = [0, 0, 0]) {
  const mesh = addMesh(new THREE.TorusGeometry(radius, tube, 12, 120), material(color, .45, .19, color, .16), position)
  mesh.rotation.set(...tilt)
  return mesh
}
function makeParticles(count = 70, radius = 4.5) {
  const vertices = []
  for (let i = 0; i < count; i++) {
    const a = Math.random() * 2 * Math.PI; const z = (Math.random() - .5) * 5
    const r = radius * (.45 + Math.random() * .6)
    vertices.push(r * Math.cos(a), r * Math.sin(a), z)
  }
  const geo = new THREE.BufferGeometry()
  geo.setAttribute('position', new THREE.Float32BufferAttribute(vertices, 3))
  const mat = new THREE.PointsMaterial({ color: 0xffffff, size: .036, transparent: true, opacity: .65, sizeAttenuation: true })
  const points = new THREE.Points(geo, mat); group.add(points); disposables.push(geo, mat)
}
function heroArt() {
  const core = addMesh(new THREE.IcosahedronGeometry(1.52, 5), material(0xb489ff, .35, .14, 0x45288b, .25), [0, 0, 0])
  core.scale.set(1, 1.03, .9)
  const mesh = addMesh(new THREE.IcosahedronGeometry(1.62, 2), new THREE.MeshBasicMaterial({ color: 0xffb3b7, wireframe: true, transparent: true, opacity: .24 }), [0, 0, 0])
  disposables.push(mesh.material)
  addRing(1.97, .029, 0x56efd0, [.34, .4, .5])
  addRing(2.22, .018, 0xff789e, [1.3, 0, -.45])
  addRing(2.52, .012, 0xb4d7ff, [.2, 1, .15])
  for (let i = 0; i < 13; i++) {
    const a = i * Math.PI * 2 / 13
    const r = 1.9 + (i % 3) * .2
    addMesh(new THREE.SphereGeometry(i % 3 === 0 ? .105 : .064, 14, 12), material([0xffac91, 0x62ead5, 0xe4f181][i % 3], .2, .2), [Math.cos(a) * r, Math.sin(a * 1.2) * 1.5, Math.sin(a) * 1.5])
  }
  makeParticles(96, 4.6)
}
function gpuArt() {
  group.rotation.x = -.32
  const component = (geo, mat, pos, drift) => { const m = addMesh(geo, mat, pos); layerParts.push({ m, base: new THREE.Vector3(...pos), drift: new THREE.Vector3(...drift) }); return m }
  component(new THREE.BoxGeometry(3.65, .18, 2.45), material(0x223463, .7, .26), [0, -1.08, 0], [0, -1.1, 0])
  component(new THREE.BoxGeometry(3.38, .09, 2.19), material(0x39d7c1, .6, .3, 0x04aa95, .1), [0, -.94, 0], [0, -.65, 0])
  for (let i = -5; i <= 5; i++) {
    component(new THREE.BoxGeometry(.13, .54, 2.04), material(0xe0a9f8, .65, .22), [i * .25, -.42, 0], [i * .08, .1 + Math.abs(i) * .08, 0])
  }
  component(new THREE.BoxGeometry(2.1, .18, 1.75), material(0x5c69d7, .75, .24, 0x151a61, .12), [0, .05, 0], [0, .8, 0])
  component(new THREE.BoxGeometry(1.26, .26, 1.24), material(0xffb86c, .74, .19, 0x6b2900, .13), [0, .31, 0], [0, 1.22, 0])
  component(new THREE.BoxGeometry(1.65, .09, 1.62), material(0x20385c, .68, .2), [0, .53, 0], [0, 1.6, 0])
  for (let i = 0; i < 4; i++) {
    const a = (i / 4) * Math.PI * 2
    component(new THREE.TorusGeometry(.29, .085, 10, 48), material(0xb7f6fa, .2, .22), [Math.cos(a)*.38, .65, Math.sin(a)*.38], [Math.cos(a)*.42, 2.05, Math.sin(a)*.42])
  }
  for (let i = 0; i < 6; i++) {
    const x = (i - 2.5) * .56
    component(new THREE.BoxGeometry(.13, .11, .22), material(0xfe7ea4, .3, .4, 0xf14477, .18), [x, -.79, -.83], [x * .06, -.25, -.25])
  }
  makeParticles(47, 3.4)
}
function rlArt() {
  for (let i = 0; i < 3; i++) {
    let y = (i - 1) * .8
    const lane = addMesh(new THREE.BoxGeometry(3.8, .09, .53), material([0x6ee7d8, 0xff8fbc, 0xffc978][i], .4, .28), [0, y, 0])
    lane.material.transparent = true; lane.material.opacity = .7
    for (let j = 0; j < 3; j++) {
      const m = addMesh(new THREE.BoxGeometry(.42, .37, .36), material([0x69a9ff, 0xecc5ff, 0x92f7b3][(i+j)%3], .55, .23), [-1.15 + j*1.1, y+.27, .12])
      m.userData = { lane: i, index: j, pos: m.position.x }
      layerParts.push({m, animateTask: true})
    }
  }
  const central = addMesh(new THREE.OctahedronGeometry(.51, 1), material(0xe0c1ff, .2, .23, 0x703ad4, .25), [0, 1.72, 0])
  layerParts.push({m:central, agent: true})
  for (let i = 0; i < 3; i++) {
    const nodes = addMesh(new THREE.SphereGeometry(.12, 16, 12), material(0x65f8dd), [1.98, (i-1)*.8, 0])
    nodes.scale.set(1.1, 1.1, 1.1)
  }
  makeParticles(40, 3.2)
}
function animate() {
  raf = requestAnimationFrame(animate)
  if (!visible || !renderer || !host.value) return
  const t = clock.getElapsedTime()
  if (!reduced) {
    const targetX = (props.kind === 'gpu' ? -.3 : 0) + pointer.y * .12
    group.rotation.x += (targetX - group.rotation.x) * .032
    group.rotation.y += ((props.kind === 'hero' ? .17 : -.17) + pointer.x * .18 + Math.sin(t*.24) * .08 - group.rotation.y) * .027
    if (props.kind === 'hero') group.rotation.z = Math.sin(t*.35)*.045
    if (props.kind === 'gpu') for (const p of layerParts) {
      const target = p.base.clone().addScaledVector(p.drift, props.exploded ? 1 : 0)
      p.m.position.lerp(target, .055)
    }
    if (props.kind === 'rl') for (const p of layerParts) {
      if (p.animateTask) p.m.position.x = p.m.userData.pos + Math.sin(t*.68 + p.m.userData.index * 2.3 + p.m.userData.lane) * .1
      if (p.agent) p.m.rotation.y += .01
    }
  }
  renderer.render(scene, camera)
}
function sizeScene() {
  if (!host.value || !renderer || !camera) return
  const w = host.value.clientWidth, h = host.value.clientHeight
  if (w < 5 || h < 5) return
  renderer.setSize(w, h, false)
  camera.aspect = w / h
  camera.position.z = w < 430 ? (props.kind === 'gpu' ? 10 : 9.4) : props.kind === 'hero' ? 7.8 : 8.4
  camera.updateProjectionMatrix()
}
onMounted(() => {
  reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  try {
    scene = new THREE.Scene()
    camera = new THREE.PerspectiveCamera(42, 1, .1, 100)
    scene.add(new THREE.AmbientLight(0xffffff, 2.05))
    const a = new THREE.PointLight(0xff81bf, 62, 20); a.position.set(-3, 4, 5); scene.add(a)
    const b = new THREE.PointLight(0x7df9e6, 56, 20); b.position.set(4, -2, 1); scene.add(b)
    const c = new THREE.PointLight(0xfce19a, 33, 12); c.position.set(1, 3, -4); scene.add(c)
    group = new THREE.Group(); scene.add(group)
    if (props.kind === 'gpu') gpuArt(); else if (props.kind === 'rl') rlArt(); else heroArt()
    renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true, powerPreference: 'high-performance' })
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.7))
    renderer.outputColorSpace = THREE.SRGBColorSpace
    host.value.appendChild(renderer.domElement)
    onPointer = e => { const r = host.value.getBoundingClientRect(); pointer.x = ((e.clientX-r.left)/r.width-.5)*2; pointer.y = ((e.clientY-r.top)/r.height-.5)*2 }
    host.value.addEventListener('pointermove', onPointer, {passive:true})
    resizeObserver = new ResizeObserver(sizeScene); resizeObserver.observe(host.value)
    observer = new IntersectionObserver(entries => { visible = entries[0]?.isIntersecting ?? true }, {rootMargin:'100px'}); observer.observe(host.value)
    clock = new THREE.Clock(); sizeScene(); animate()
  } catch (e) {
    console.warn('WebGL preview unavailable; using CSS fallback', e)
    if (renderer) renderer.dispose()
    renderer = undefined
  }
})
onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  observer?.disconnect(); resizeObserver?.disconnect()
  if (host.value && onPointer) host.value.removeEventListener('pointermove', onPointer)
  if (renderer) { renderer.domElement?.remove(); renderer.dispose(); renderer.forceContextLoss() }
  for (const d of disposables) d.dispose?.()
})
</script>

<style scoped>
.three-artifact { width: 100%; height: 100%; min-height: 240px; position: relative; overflow: hidden; isolation: isolate }
.three-artifact canvas { position:absolute; z-index:2; inset:0; display:block }
.webgl-fallback { position:absolute; inset:0; display:grid; place-items:center; opacity:.65 }
.fallback-ring { border: 2px solid #93e8e0; border-radius:50%; width:min(60%,260px); aspect-ratio:1; transform:rotateX(62deg); box-shadow:0 0 70px #7cfbd744 }
.fallback-core { position:absolute; width:20%; aspect-ratio:1; border-radius:29%; background:linear-gradient(135deg,#ed83d3,#8268ea,#76f1d3); box-shadow:0 0 70px #b080ff99; transform:rotate(27deg) }
</style>
