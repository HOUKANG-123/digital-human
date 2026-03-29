<template>
  <div class="app-container">
    <!-- 头部导航 -->
    <el-header class="app-header">
      <div class="header-content">
        <h1>🦿 数字人生成与人体工学分析系统</h1>
        <div class="header-actions">
          <el-button type="primary" @click="newHuman">新建数字人</el-button>
          <el-button @click="exportModel">导出模型</el-button>
          <el-button @click="toggleTheme">
            {{ darkMode ? '☀️ 亮色' : '🌙 暗色' }}
          </el-button>
        </div>
      </div>
    </el-header>

    <!-- 主内容区 -->
    <el-container class="main-layout">
      <!-- 左侧：参数控制面板 -->
      <el-aside width="320px" class="control-panel">
        <ParameterEditor 
          :humanData="humanData" 
          @update:humanData="updateHumanData"
        />
      </el-aside>

      <!-- 中间：3D视图 -->
      <el-main class="viewer-container">
        <div class="viewer-wrapper">
          <SceneViewer 
            :humanData="humanData"
            :sceneConfig="sceneConfig"
            @pose-update="handlePoseUpdate"
          />
          
          <!-- 工具栏 -->
          <div class="viewer-toolbar">
            <el-button-group>
              <el-button @click="rotateCamera('front')" size="small">前视图</el-button>
              <el-button @click="rotateCamera('side')" size="small">侧视图</el-button>
              <el-button @click="rotateCamera('top')" size="small">俯视图</el-button>
            </el-button-group>
            
            <el-button-group>
              <el-button @click="toggleWireframe" size="small">
                {{ wireframe ? '实体' : '线框' }}
              </el-button>
              <el-button @click="toggleGrid" size="small">
                {{ showGrid ? '隐藏网格' : '显示网格' }}
              </el-button>
              <el-button @click="takeScreenshot" size="small">截图</el-button>
            </el-button-group>
          </div>
        </div>
      </el-main>

      <!-- 右侧：分析面板 -->
      <el-aside width="320px" class="analysis-panel">
        <ErgoAnalyzer 
          :humanData="humanData"
          :currentPose="currentPose"
        />
      </el-aside>
    </el-container>

    <!-- 底部状态栏 -->
    <el-footer class="app-footer">
      <div class="footer-content">
        <span>身高: {{ humanData.dimensions.stature }}cm | 
              体重: {{ humanData.weight }}kg | 
              BMI: {{ bmi.toFixed(1) }} ({{ bmiStatus }})</span>
        <span>基于GB/T 10000-2023中国成年人人体尺寸标准</span>
      </div>
    </el-footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import ParameterEditor from './components/ParameterEditor/ParameterEditor.vue'
import SceneViewer from './components/SceneViewer/SceneViewer.vue'
import ErgoAnalyzer from './components/ErgoAnalyzer/ErgoAnalyzer.vue'

// 响应式数据
const darkMode = ref(false)
const humanData = ref({
  gender: 'male',
  age: 30,
  dimensions: {
    stature: 170,        // 身高
    shoulderBreadth: 43, // 肩宽
    chestGirth: 90,      // 胸围
    waistGirth: 76,      // 腰围
    hipGirth: 90,        // 臀围
    armLength: 55,       // 臂长
    legLength: 80,       // 腿长
  },
  weight: 65,
  percentile: 50,        // 百分位
})

const sceneConfig = ref({
  wireframe: false,
  showGrid: true,
  showMeasurement: true,
  backgroundColor: '#f0f2f5',
})

const currentPose = ref({})

// 计算属性
const bmi = computed(() => {
  const heightM = humanData.value.dimensions.stature / 100
  return humanData.value.weight / (heightM * heightM)
})

const bmiStatus = computed(() => {
  if (bmi.value < 18.5) return '偏瘦'
  if (bmi.value < 24) return '正常'
  if (bmi.value < 28) return '超重'
  return '肥胖'
})

// 方法
const updateHumanData = (newData) => {
  humanData.value = { ...humanData.value, ...newData }
}

const rotateCamera = (view) => {
  console.log(`切换到${view}视图`)
  // 实际实现会通过事件总线或provide/inject传递给SceneViewer
}

const toggleWireframe = () => {
  sceneConfig.value.wireframe = !sceneConfig.value.wireframe
}

const toggleGrid = () => {
  sceneConfig.value.showGrid = !sceneConfig.value.showGrid
}

const newHuman = () => {
  if (confirm('创建新模型会丢失当前修改，是否继续？')) {
    humanData.value = {
      gender: 'male',
      age: 30,
      dimensions: { stature: 170, shoulderBreadth: 43, chestGirth: 90, waistGirth: 76, hipGirth: 90, armLength: 55, legLength: 80 },
      weight: 65,
      percentile: 50,
    }
  }
}

const exportModel = () => {
  console.log('导出模型', humanData.value)
  // 实现导出逻辑
}

const toggleTheme = () => {
  darkMode.value = !darkMode.value
  document.documentElement.setAttribute('data-theme', darkMode.value ? 'dark' : 'light')
}

const handlePoseUpdate = (pose) => {
  currentPose.value = pose
}

const takeScreenshot = () => {
  console.log('截图功能')
}

onMounted(() => {
  console.log('数字人系统已启动')
})
</script>

<style scoped>
.app-container {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--el-bg-color-page);
}

.app-header {
  height: 60px;
  border-bottom: 1px solid var(--el-border-color-light);
  display: flex;
  align-items: center;
  padding: 0 20px;
  background: var(--el-bg-color);
}

.header-content {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-content h1 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: var(--el-text-color-primary);
}

.main-layout {
  flex: 1;
  overflow: hidden;
}

.control-panel {
  border-right: 1px solid var(--el-border-color-light);
  background: var(--el-bg-color);
  overflow-y: auto;
  padding: 20px;
}

.viewer-container {
  padding: 0;
  position: relative;
  background: #1a1a1a;
}

.viewer-wrapper {
  width: 100%;
  height: 100%;
  position: relative;
}

.viewer-toolbar {
  position: absolute;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.7);
  padding: 8px 12px;
  border-radius: 6px;
  display: flex;
  gap: 8px;
  backdrop-filter: blur(10px);
}

.analysis-panel {
  border-left: 1px solid var(--el-border-color-light);
  background: var(--el-bg-color);
  overflow-y: auto;
  padding: 20px;
}

.app-footer {
  height: 40px;
  border-top: 1px solid var(--el-border-color-light);
  display: flex;
  align-items: center;
  padding: 0 20px;
  font-size: 12px;
  color: var(--el-text-color-secondary);
  background: var(--el-bg-color);
}

.footer-content {
  width: 100%;
  display: flex;
  justify-content: space-between;
}

/* 响应式设计 */
@media (max-width: 1200px) {
  .main-layout {
    flex-direction: column;
  }
  
  .control-panel,
  .analysis-panel {
    width: 100% !important;
    height: 300px;
  }
}
</style>