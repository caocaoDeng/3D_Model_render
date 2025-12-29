<template>
  <main ref="warp">
    <p class="message">{{ message }}</p>
  </main>
</template>

<script setup>
import { useTemplateRef, onMounted, ref } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js'

const warp = useTemplateRef('warp')

const message = ref('')

onMounted(() => {
  new Scene3D()
})

class Scene3D {
  constructor() {
    this.init()
  }

  init() {
    this.installScene()
    this.installControls()
    this.installLight()
    this.loadModel()
  }

  installScene() {
    this.scene = new THREE.Scene()

    this.camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
    this.camera.position.z = 5

    this.renderer = new THREE.WebGLRenderer()
    this.renderer.setSize(window.innerWidth, window.innerHeight)
    this.renderer.setAnimationLoop(() => this.render())
    warp.value.appendChild(this.renderer.domElement)
  }

  installAxesHelper() {
    const axesHelper = new THREE.AxesHelper(5) // 参数表示坐标轴长度
    this.scene.add(axesHelper)
  }

  installControls() {
    this.controls = new OrbitControls(this.camera, this.renderer.domElement)
    this.controls.enableDamping = true
  }

  installLight() {
    // 环境光
    const ambientLight = new THREE.AmbientLight(0xffffff, 2.0)
    this.scene.add(ambientLight)

    // 太阳光
    const directionalLight = new THREE.DirectionalLight(0xffffff, 2.0)
    directionalLight.position.set(20, 20, 10)
    directionalLight.castShadow = true
    this.scene.add(directionalLight)
  }

  loadModel() {
    const loader = new GLTFLoader()
    loader.load(
      'st_happens/scene.gltf',
      (gltf) => {
        const model = gltf.scene.children.at(0)
        model.position.set(0, 0, 0)
        model.rotation.z = Math.PI
        this.scene.add(gltf.scene)
      },
      ({ loaded, total }) => {
        this.message = `${((loaded / total) * 100).toFixed(2)}%`
      },
      () => {
        this.message = '加载失败'
      },
    )
  }

  render() {
    this.controls.update()
    this.renderer.render(this.scene, this.camera)
  }
}
</script>

<style>
html,
body {
  margin: 0;
  padding: 0;
}
</style>
<style scoped>
.message {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #fff;
}
</style>
