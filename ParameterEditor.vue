<template>
  <div class="parameter-editor">
    <div class="editor-section">
      <h3>📊 基本参数</h3>
      
      <!-- 性别选择 -->
      <div class="control-group">
        <label>性别</label>
        <el-radio-group v-model="localData.gender" @change="updateData">
          <el-radio-button label="male">男性</el-radio-button>
          <el-radio-button label="female">女性</el-radio-button>
        </el-radio-group>
      </div>

      <!-- 年龄选择 -->
      <div class="control-group">
        <label>年龄组</label>
        <el-select v-model="localData.age" @change="updateData" size="small">
          <el-option label="18-25岁" :value="22"></el-option>
          <el-option label="26-35岁" :value="30"></el-option>
          <el-option label="36-60岁" :value="45"></el-option>
        </el-select>
      </div>

      <!-- 百分位选择 -->
      <div class="control-group">
        <label>人体百分位</label>
        <el-slider
          v-model="localData.percentile"
          :min="1"
          :max="99"
          :step="1"
          :marks="percentileMarks"
          show-stops
          @change="applyPercentile"
        ></el-slider>
        <div class="percentile-tags">
          <el-tag 
            v-for="p in [5, 50, 95]" 
            :key="p"
            :type="localData.percentile === p ? 'primary' : 'info'"
            size="small"
            @click="applyPercentile(p)"
            class="percentile-tag"
          >
            P{{ p }}
          </el-tag>
        </div>
      </div>
    </div>

    <div class="editor-section">
      <h3>📏 尺寸调节</h3>
      
      <!-- 身高 -->
      <div class="control-group">
        <label>身高: {{ localData.dimensions.stature }} cm</label>
        <el-slider
          v-model="localData.dimensions.stature"
          :min="150"
          :max="200"
          :step="0.1"
          show-input
          @input="updateData"
        ></el-slider>
        <div class="percent-info">
          当前: {{ getPercentileText('stature', localData.dimensions.stature) }}
        </div>
      </div>

      <!-- 体重 -->
      <div class="control-group">
        <label>体重: {{ localData.weight }} kg</label>
        <el-slider
          v-model="localData.weight"
          :min="40"
          :max="100"
          :step="0.5"
          show-input
          @input="updateData"
        ></el-slider>
        <div class="bmi-indicator">
          BMI: {{ bmi.toFixed(1) }} - 
          <span :class="bmiClass">{{ bmiStatus }}</span>
        </div>
      </div>

      <!-- 其他尺寸 -->
      <div 
        v-for="dim in dimensionControls" 
        :key="dim.key"
        class="control-group"
      >
        <label>{{ dim.label }}: {{ localData.dimensions[dim.key] }} cm</label>
        <el-slider
          v-model="localData.dimensions[dim.key]"
          :min="dim.min"
          :max="dim.max"
          :step="0.1"
          show-input
          @input="updateData"
        ></el-slider>
      </div>
    </div>

    <div class="editor-section">
      <h3>🎯 预设模板</h3>
      <div class="template-grid">
        <el-card 
          v-for="template in templates" 
          :key="template.name"
          shadow="hover"
          class="template-card"
          @click="applyTemplate(template)"
        >
          <div class="template-content">
            <div class="template-icon">{{ template.icon }}</div>
            <div class="template-info">
              <strong>{{ template.name }}</strong>
              <div class="template-desc">{{ template.desc }}</div>
            </div>
          </div>
        </el-card>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  humanData: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['update:humanData'])

// 本地数据副本
const localData = ref({ ...props.humanData })

// 监听props变化
watch(() => props.humanData, (newVal) => {
  localData.value = { ...newVal }
}, { deep: true })

// 尺寸控制配置
const dimensionControls = [
  { key: 'shoulderBreadth', label: '肩宽', min: 30, max: 60 },
  { key: 'chestGirth', label: '胸围', min: 70, max: 120 },
  { key: 'waistGirth', label: '腰围', min: 60, max: 110 },
  { key: 'hipGirth', label: '臀围', min: 70, max: 120 },
  { key: 'armLength', label: '臂长', min: 40, max: 80 },
  { key: 'legLength', label: '腿长', min: 60, max: 100 },
]

// 百分位标记
const percentileMarks = {
  1: 'P1',
  5: 'P5',
  50: 'P50',
  95: 'P95',
  99: 'P99'
}

// 预设模板
const templates = [
  { 
    name: '中国男性平均', 
    icon: '👨', 
    desc: '身高170cm, 标准体型',
    data: { 
      gender: 'male', 
      dimensions: { stature: 170, shoulderBreadth: 43, chestGirth: 90, waistGirth: 76, hipGirth: 90, armLength: 55, legLength: 80 },
      weight: 65,
      percentile: 50
    }
  },
  { 
    name: '中国女性平均', 
    icon: '👩', 
    desc: '身高158cm, 标准体型',
    data: { 
      gender: 'female', 
      dimensions: { stature: 158, shoulderBreadth: 37, chestGirth: 84, waistGirth: 68, hipGirth: 88, armLength: 50, legLength: 75 },
      weight: 52,
      percentile: 50
    }
  },
  { 
    name: '篮球运动员', 
    icon: '🏀', 
    desc: '身高195cm, 强壮体型',
    data: { 
      gender: 'male', 
      dimensions: { stature: 195, shoulderBreadth: 52, chestGirth: 110, waistGirth: 85, hipGirth: 105, armLength: 70, legLength: 95 },
      weight: 90,
      percentile: 95
    }
  },
  { 
    name: '办公室职员', 
    icon: '💼', 
    desc: '久坐体型, 注意腰围',
    data: { 
      gender: 'male', 
      dimensions: { stature: 172, shoulderBreadth: 44, chestGirth: 92, waistGirth: 85, hipGirth: 95, armLength: 56, legLength: 81 },
      weight: 72,
      percentile: 60
    }
  }
]

// 计算属性
const bmi = computed(() => {
  const heightM = localData.value.dimensions.stature / 100
  return localData.value.weight / (heightM * heightM)
})

const bmiStatus = computed(() => {
  if (bmi.value < 18.5) return '偏瘦'
  if (bmi.value < 24) return '正常'
  if (bmi.value < 28) return '超重'
  return '肥胖'
})

const bmiClass = computed(() => {
  if (bmi.value < 18.5) return 'underweight'
  if (bmi.value < 24) return 'normal'
  if (bmi.value < 28) return 'overweight'
  return 'obese'
})

// 方法
const updateData = () => {
  emit('update:humanData', { ...localData.value })
}

const applyPercentile = (percentile) => {
  if (typeof percentile === 'number') {
    localData.value.percentile = percentile
  }
  
  // 根据百分位计算标准尺寸
  const standardData = calculateFromPercentile(localData.value.percentile, localData.value.gender)
  localData.value = { ...localData.value, ...standardData }
  updateData()
}

const applyTemplate = (template) => {
  localData.value = { ...template.data }
  updateData()
}

// 根据GB/T标准计算百分位
const calculateFromPercentile = (percentile, gender) => {
  // 简化计算，实际应使用GB/T 10000-2023数据
  const base = {
    male: { stature: 170, shoulderBreadth: 43, chestGirth: 90, waistGirth: 76, hipGirth: 90, weight: 65 },
    female: { stature: 158, shoulderBreadth: 37, chestGirth: 84, waistGirth: 68, hipGirth: 88, weight: 52 }
  }
  
  const genderBase = base[gender]
  const factor = percentile / 50 // 以第50百分位为基准
  
  return {
    dimensions: {
      stature: genderBase.stature * factor * 0.6 + genderBase.stature * 0.4,
      shoulderBreadth: genderBase.shoulderBreadth * factor * 0.7 + genderBase.shoulderBreadth * 0.3,
      chestGirth: genderBase.chestGirth * factor * 0.8 + genderBase.chestGirth * 0.2,
      waistGirth: genderBase.waistGirth * factor * 0.9 + genderBase.waistGirth * 0.1,
      hipGirth: genderBase.hipGirth * factor * 0.8 + genderBase.hipGirth * 0.2,
      armLength: genderBase.stature * 0.32, // 臂长约身高32%
      legLength: genderBase.stature * 0.47, // 腿长约身高47%
    },
    weight: genderBase.weight * factor
  }
}

const getPercentileText = (dimension, value) => {
  // 简化计算，返回尺寸对应的百分位范围
  if (dimension === 'stature') {
    if (value < 160) return '偏矮 (< P10)'
    if (value < 170) return '中等 (P10-P60)'
    if (value < 180) return '偏高 (P60-P90)'
    return '很高 (> P90)'
  }
  return ''
}
</script>

<style scoped>
.parameter-editor {
  height: 100%;
  overflow-y: auto;
}

.editor-section {
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--el-border-color-lighter);
}

.editor-section:last-child {
  border-bottom: none;
}

.editor-section h3 {
  margin: 0 0 16px 0;
  font-size: 16px;
  font-weight: 600;
  color: var(--el-text-color-primary);
  display: flex;
  align-items: center;
  gap: 8px;
}

.control-group {
  margin-bottom: 20px;
}

.control-group label {
  display: block;
  margin-bottom: 8px;
  font-size: 13px;
  font-weight: 500;
  color: var(--el-text-color-regular);
}

.percentile-tags {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}

.percentile-tag {
  cursor: pointer;
  user-select: none;
}

.percentile-tag:hover {
  opacity: 0.8;
}

.percent-info {
  font-size: 12px;
  color: var(--el-text-color-secondary);
  margin-top: 4px;
}

.bmi-indicator {
  font-size: 12px;
  margin-top: 4px;
}

.bmi-indicator .underweight {
  color: var(--el-color-info);
}

.bmi-indicator .normal {
  color: var(--el-color-success);
}

.bmi-indicator .overweight {
  color: var(--el-color-warning);
}

.bmi-indicator .obese {
  color: var(--el-color-danger);
}

.template-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 12px;
}

.template-card {
  cursor: pointer;
  transition: all 0.3s ease;
}

.template-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--el-box-shadow-dark);
}

.template-content {
  display: flex;
  align-items: center;
  gap: 12px;
}

.template-icon {
  font-size: 24px;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--el-color-primary-light-9);
  border-radius: 8px;
}

.template-info {
  flex: 1;
}

.template-info strong {
  display: block;
  font-size: 14px;
  margin-bottom: 4px;
}

.template-desc {
  font-size: 12px;
  color: var(--el-text-color-secondary);
  line-height: 1.4;
}
</style>