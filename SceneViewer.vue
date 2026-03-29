<template>
  <div class="scene-container" ref="sceneContainer">
    <!-- Three.js场景将渲染到这里 -->
    <canvas ref="canvas" class="scene-canvas"></canvas>
    
    <!-- 加载指示器 -->
    <div v-if="loading" class="loading-overlay">
      <div class="loader"></div>
      <div class="loading-text">加载数字人模型中...</div>
    </div>
    
    <!-- 测量工具 -->
    <div v-if="showMeasurement" class="measurement-overlay">
      <div class="measurement-line" v-if="measuring">
        <div class="measurement-label">
          距离: {{ measurementDistance.toFixed(1) }} cm
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { TransformControls } from 'three/examples/jsm/controls/TransformControls.js'

const props = defineProps({
  humanData: {
    type: Object,
    required: true
  },
  sceneConfig: {
    type: Object,
    default: () => ({
      wireframe: false,
      showGrid: true,
      showMeasurement: true,
      backgroundColor: '#1a1a1a'
    })
  }
})

const emit = defineEmits(['pose-update'])

// DOM引用
const sceneContainer = ref(null)
const canvas = ref(null)

// Three.js变量
let scene, camera, renderer, controls, transformControls
let humanModel = null
let skeleton = null
let gridHelper = null
let axesHelper = null

// 状态
const loading = ref(true)
const measuring = ref(false)
const measurementDistance = ref(0)
const currentPose = ref({})

// 人体模型参数
const humanParameters = {
  segments: {
    torso: { height: 0.5, radius: 0.2 },
    pelvis: { height: 0.1, radius: 0.18 },
    head: { radius: 0.12 },
    upperArm: { length: 0.3, radius: 0.05 },
    lowerArm: { length: 0.25, radius: 0.04 },
    hand: { length: 0.08, radius: 0.03 },
    upperLeg: { length: 0.4, radius: 0.07 },
    lowerLeg: { length: 0.35, radius: 0.05 },
    foot: { length: 0.12, width: 0.05, height: 0.04 }
  }
}

// 初始化场景
const initScene = () => {
  // 创建场景
  scene = new THREE.Scene()
  scene.background = new THREE.Color(props.sceneConfig.backgroundColor)
  
  // 创建相机
  camera = new THREE.PerspectiveCamera(
    45, 
    sceneContainer.value.clientWidth / sceneContainer.value.clientHeight, 
    0.1, 
    1000
  )
  camera.position.set(2, 1.5, 2)
  camera.lookAt(0, 1, 0)
  
  // 创建渲染器
  renderer = new THREE.WebGLRenderer({ 
    canvas: canvas.value,
    antialias: true,
    alpha: true
  })
  renderer.setSize(sceneContainer.value.clientWidth, sceneContainer.value.clientHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap
  
  // 添加光源
  addLights()
  
  // 添加辅助工具
  addHelpers()
  
  // 添加轨道控制
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  controls.screenSpacePanning = false
  controls.maxPolarAngle = Math.PI
  controls.minDistance = 1
  controls.maxDistance = 20
  
  // 创建设计平面
  createWorkplane()
  
  // 创建人体模型
  createHumanModel()
  
  // 动画循环
  animate()
  
  loading.value = false
  
  // 窗口大小调整监听
  window.addEventListener('resize', onWindowResize)
}

// 添加光源
const addLights = () => {
  // 环境光
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(ambientLight)
  
  // 方向光（主光源）
  const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
  directionalLight.position.set(5, 5, 5)
  directionalLight.castShadow = true
  directionalLight.shadow.mapSize.width = 2048
  directionalLight.shadow.mapSize.height = 2048
  scene.add(directionalLight)
  
  // 补光
  const fillLight = new THREE.DirectionalLight(0xffffff, 0.3)
  fillLight.position.set(-5, 3, -5)
  scene.add(fillLight)
}

// 添加辅助工具
const addHelpers = () => {
  // 坐标轴
  axesHelper = new THREE.AxesHelper(0.5)
  scene.add(axesHelper)
  
  // 网格
  if (props.sceneConfig.showGrid) {
    gridHelper = new THREE.GridHelper(2, 20, 0x888888, 0x444444)
    gridHelper.position.y = 0
    scene.add(gridHelper)
  }
}

// 创建设计平面
const createWorkplane = () => {
  const planeGeometry = new THREE.PlaneGeometry(2, 2)
  const planeMaterial = new THREE.MeshStandardMaterial({ 
    color: 0x3a3a3a,
    side: THREE.DoubleSide,
    transparent: true,
    opacity: 0.3
  })
  const plane = new THREE.Mesh(planeGeometry, planeMaterial)
  plane.rotation.x = -Math.PI / 2
  plane.receiveShadow = true
  scene.add(plane)
}

// 创建人体模型
const createHumanModel = () => {
  // 移除旧模型
  if (humanModel) {
    scene.remove(humanModel)
  }
  
  // 创建人体模型组
  humanModel = new THREE.Group()
  humanModel.name = 'humanModel'
  
  // 创建立方体简化的人体模型
  createBoxHuman()
  
  // 添加到场景
  scene.add(humanModel)
  
  // 更新模型尺寸
  updateHumanDimensions()
}

// 创建立方体简化人体模型
const createBoxHuman = () => {
  const materials = {
    skin: new THREE.MeshStandardMaterial({ 
      color: 0xffcc99,
      roughness: 0.7,
      metalness: 0.1
    }),
    joint: new THREE.MeshStandardMaterial({ 
      color: 0x666666,
      roughness: 0.8
    }),
    wireframe: new THREE.MeshBasicMaterial({ 
      color: 0x00aaff,
      wireframe: true
    })
  }
  
  const { segments } = humanParameters
  
  // 创建骨架结构
  skeleton = new THREE.Group()
  skeleton.name = 'skeleton'
  
  // 骨盆
  const pelvis = createSegment('pelvis', segments.pelvis, materials.skin)
  pelvis.position.y = segments.pelvis.height / 2
  skeleton.add(pelvis)
  
  // 躯干
  const torso = createSegment('torso', segments.torso, materials.skin)
  torso.position.y = segments.pelvis.height + segments.torso.height / 2
  skeleton.add(torso)
  
  // 头部
  const head = new THREE.Mesh(
    new THREE.SphereGeometry(segments.head.radius, 16, 16),
    materials.skin
  )
  head.name = 'head'
  head.position.y = segments.pelvis.height + segments.torso.height + segments.head.radius
  skeleton.add(head)
  
  // 左臂
  createLimb('left', {
    upperArm: segments.upperArm,
    lowerArm: segments.lowerArm,
    hand: segments.hand
  }, materials, skeleton, segments)
  
  // 右臂
  createLimb('right', {
    upperArm: segments.upperArm,
    lowerArm: segments.lowerArm,
    hand: segments.hand
  }, materials, skeleton, segments)
  
  // 左腿
  createLimb('left', {
    upperLeg: segments.upperLeg,
    lowerLeg: segments.lowerLeg,
    foot: segments.foot
  }, materials, skeleton, segments, true)
  
  // 右腿
  createLimb('right', {
    upperLeg: segments.upperLeg,
    lowerLeg: segments.lowerLeg,
    foot: segments.foot
  }, materials, skeleton, segments, true)
  
  // 添加骨架到人体模型
  humanModel.add(skeleton)
  
  // 添加骨骼线
  addBoneLines()
}

// 创建肢体
const createLimb = (side, parts, materials, parent, baseSegments, isLeg = false) => {
  const sideFactor = side === 'left' ? -1 : 1
  const prefix = side.charAt(0).toUpperCase() + side.slice(1)
  const isArm = !isLeg
  
  if (isArm) {
    // 上臂
    const upperArm = createSegment(`${side}UpperArm`, parts.upperArm, materials.skin)
    upperArm.position.set(
      sideFactor * (baseSegments.torso.radius + parts.upperArm.radius),
      baseSegments.pelvis.height + baseSegments.torso.height - baseSegments.torso.height * 0.3,
      0
    )
    parent.add(upperArm)
    
    // 肘关节
    const elbow = new THREE.Mesh(
      new THREE.SphereGeometry(parts.upperArm.radius * 0.8, 8, 8),
      materials.joint
    )
    elbow.name = `${side}Elbow`
    elbow.position.set(
      sideFactor * (baseSegments.torso.radius + parts.upperArm.radius * 2),
      baseSegments.pelvis.height + baseSegments.torso.height - baseSegments.torso.height * 0.3 - parts.upperArm.length,
      0
    )
    parent.add(elbow)
    
    // 下臂
    const lowerArm = createSegment(`${side}LowerArm`, parts.lowerArm, materials.skin)
    lowerArm.position.set(
      sideFactor * (baseSegments.torso.radius + parts.upperArm.radius * 2),
      baseSegments.pelvis.height + baseSegments.torso.height - baseSegments.torso.height * 0.3 - parts.upperArm.length - parts.lowerArm.length / 2,
      0
    )
    parent.add(lowerArm)
    
    // 手
    const hand = new THREE.Mesh(
      new THREE.BoxGeometry(parts.hand.length, parts.hand.radius * 2, parts.hand.radius * 2),
      materials.skin
    )
    hand.name = `${side}Hand`
    hand.position.set(
      sideFactor * (baseSegments.torso.radius + parts.upperArm.radius * 2),
      baseSegments.pelvis.height + baseSegments.torso.height - baseSegments.torso.height * 0.3 - parts.upperArm.length - parts.lowerArm.length - parts.hand.length / 2,
      0
    )
    parent.add(hand)
  } else {
    // 大腿
    const upperLeg = createSegment(`${side}UpperLeg`, parts.upperLeg, materials.skin)
    upperLeg.position.set(
      sideFactor * (baseSegments.pelvis.radius * 0.7),
      parts.upperLeg.length / 2,
      0
    )
    parent.add(upperLeg)
    
    // 膝盖
    const knee = new THREE.Mesh(
      new THREE.SphereGeometry(parts.upperLeg.radius * 0.8, 8, 8),
      materials.joint
    )
    knee.name = `${side}Knee`
    knee.position.set(
      sideFactor * (baseSegments.pelvis.radius * 0.7),
      parts.upperLeg.length + parts.lowerLeg.radius,
      0
    )
    parent.add(knee)
    
    // 小腿
    const lowerLeg = createSegment(`${side}LowerLeg`, parts.lowerLeg, materials.skin)
    lowerLeg.position.set(
      sideFactor * (baseSegments.pelvis.radius * 0.7),
      parts.upperLeg.length + parts.lowerLeg.length / 2 + parts.lowerLeg.radius * 2,
      0
    )
    parent.add(lowerLeg)
    
    // 脚
    const foot = new THREE.Mesh(
      new THREE.BoxGeometry(parts.foot.length, parts.foot.height, parts.foot.width),
      materials.skin
    )
    foot.name = `${side}Foot`
    foot.position.set(
      sideFactor * (baseSegments.pelvis.radius * 0.7) + parts.foot.length / 2 * 0.7,
      parts.upperLeg.length + parts.lowerLeg.length + parts.foot.height / 2,
      0
    )
    foot.rotation.z = sideFactor * Math.PI * 0.1
    parent.add(foot)
  }
}

// 创建身体段
const createSegment = (name, dimensions, material) => {
  let geometry
  if (dimensions.radius && dimensions.height) {
    // 圆柱体（躯干、肢体）
    geometry = new THREE.CylinderGeometry(
      dimensions.radius * 0.8,
      dimensions.radius,
      dimensions.height,
      8
    )
  } else if (dimensions.length && dimensions.radius) {
    // 胶囊体（四肢）
    geometry = new THREE.CapsuleGeometry(
      dimensions.radius,
      dimensions.length,
      4,
      8
    )
  } else {
    // 默认立方体
    geometry = new THREE.BoxGeometry(0.1, 0.1, 0.1)
  }
  
  const mesh = new THREE.Mesh(geometry, material)
  mesh.name = name
  mesh.castShadow = true
  mesh.receiveShadow = true
  return mesh
}

// 添加骨骼线
const addBoneLines = () => {
  const points = []
  const material = new THREE.LineBasicMaterial({ color: 0xff0000, linewidth: 2 })
  
  // 简化的骨骼连线
  const spinePoints = [
    new THREE.Vector3(0, 0, 0),
    new THREE.Vector3(0, humanParameters.segments.pelvis.height, 0),
    new THREE.Vector3(0, humanParameters.segments.pelvis.height + humanParameters.segments.torso.height, 0),
    new THREE.Vector3(0, humanParameters.segments.pelvis.height + humanParameters.segments.torso.height + humanParameters.segments.head.radius, 0)
  ]
  
  const spineGeometry = new THREE.BufferGeometry().setFromPoints(spinePoints)
  const spineLine = new THREE.Line(spineGeometry, material)
  humanModel.add(spineLine)
}

// 更新人体尺寸
const updateHumanDimensions = () => {
  if (!humanModel || !skeleton) return
  
  const data = props.humanData.dimensions
  const heightScale = data.stature / 170 // 以170cm为基准
  
  // 缩放整个模型
  humanModel.scale.set(heightScale, heightScale, heightScale)
  humanModel.updateMatrixWorld(true)
  
  // 更新关节角度
  updatePose()
  
  // 发射姿势更新事件
  emitPoseData()
}

// 更新姿势
const updatePose = () => {
  // 这里可以添加姿势控制逻辑
  // 例如：T-pose、A-pose、坐姿等
}

// 发射姿势数据
const emitPoseData = () => {
  if (!humanModel) return
  
  const pose = {
    timestamp: Date.now(),
    joints: {},
    comfortScore: calculateComfortScore()
  }
  
  currentPose.value = pose
  emit('pose-update', pose)
}

// 计算舒适度评分
const calculateComfortScore = () => {
  // 简化计算，实际应基于关节角度
  return Math.random() * 100
}

// 窗口大小调整
const onWindowResize = () => {
  if (!camera || !renderer || !sceneContainer.value) return
  
  camera.aspect = sceneContainer.value.clientWidth / sceneContainer.value.clientHeight
  camera.updateProjectionMatrix()
  renderer.setSize(sceneContainer.value.clientWidth, sceneContainer.value.clientHeight)
}

// 动画循环
const animate = () => {
  requestAnimationFrame(animate)
  
  if (controls) {
    controls.update()
  }
  
  if (renderer && scene && camera) {
    renderer.render(scene, camera)
  }
}

// 监听数据变化
watch(() => props.humanData, () => {
  updateHumanDimensions()
}, { deep: true })

watch(() => props.sceneConfig.showGrid, (show) => {
  if (gridHelper) {
    gridHelper.visible = show
  }
})

watch(() => props.sceneConfig.wireframe, (wireframe) => {
  if (humanModel) {
    humanModel.traverse((child) => {
      if (child.isMesh && child.material) {
        child.material.wireframe = wireframe
      }
    })
  }
})

// 生命周期
onMounted(() => {
  if (sceneContainer.value && canvas.value) {
    initScene()
  }
})

onUnmounted(() => {
  window.removeEventListener('resize', onWindowResize)
  
  if (controls) {
    controls.dispose()
  }
  
  if (renderer) {
    renderer.dispose()
  }
})
</script>

<style scoped>
.scene-container {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
}

.scene-canvas {
  display: block;
  width: 100%;
  height: 100%;
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.loader {
  width: 50px;
  height: 50px;
  border: 5px solid #f3f3f3;
  border-top: 5px solid #3498db;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 20px;
}

.loading-text {
  color: white;
  font-size: 16px;
}

.measurement-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 500;
}

.measurement-line {
  position: absolute;
  background: rgba(255, 0, 0, 0.5);
  height: 2px;
  transform-origin: 0 0;
}

.measurement-label {
  position: absolute;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  white-space: nowrap;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>