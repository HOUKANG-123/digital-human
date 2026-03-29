<template>
  <div class="ergo-analyzer">
    <div class="analyzer-section">
      <h3>📈 身体数据</h3>
      
      <el-row :gutter="12" class="data-grid">
        <el-col :span="12" v-for="item in dimensionData" :key="item.label">
          <div class="data-card">
            <div class="data-label">{{ item.label }}</div>
            <div class="data-value">{{ item.value }}<span class="data-unit">{{ item.unit }}</span></div>
            <div class="data-percentile" :class="item.status">
              {{ item.percentile }}
            </div>
          </div>
        </el-col>
      </el-row>
      
      <div class="bmi-card">
        <div class="bmi-header">
          <span>身体质量指数 (BMI)</span>
          <el-tag :type="bmiTagType" size="small">{{ bmiStatus }}</el-tag>
        </div>
        <div class="bmi-value">{{ bmi.toFixed(1) }}</div>
        <el-progress 
          :percentage="bmiPercentage" 
          :color="bmiColor"
          :show-text="false"
        />
        <div class="bmi-scale">
          <span>偏瘦</span>
          <span>正常</span>
          <span>超重</span>
          <span>肥胖</span>
        </div>
      </div>
    </div>

    <div class="analyzer-section">
      <h3>🧍 姿势分析</h3>
      
      <div class="posture-analysis">
        <div class="posture-card" v-for="item in postureData" :key="item.label">
          <div class="posture-header">
            <div class="posture-icon">{{ item.icon }}</div>
            <div class="posture-info">
              <div class="posture-label">{{ item.label }}</div>
              <div class="posture-value">{{ item.value }}</div>
            </div>
          </div>
          <el-progress 
            :percentage="item.score" 
            :color="item.color"
            :stroke-width="8"
            :show-text="false"
          />
          <div class="posture-suggestion">{{ item.suggestion }}</div>
        </div>
      </div>
    </div>

    <div class="analyzer-section">
      <h3>🎯 人体工学建议</h3>
      
      <el-collapse v-model="activeSuggestions" class="suggestions-collapse">
        <el-collapse-item 
          v-for="suggestion in ergoSuggestions" 
          :key="suggestion.title"
          :name="suggestion.title"
        >
          <template #title>
            <div class="suggestion-title">
              <span class="suggestion-icon">{{ suggestion.icon }}</span>
              {{ suggestion.title }}
            </div>
            <el-tag :type="suggestion.type" size="small">{{ suggestion.priority }}</el-tag>
          </template>
          <div class="suggestion-content">
            {{ suggestion.content }}
          </div>
          <div class="suggestion-actions" v-if="suggestion.action">
            <el-button type="text" size="small" @click="applySuggestion(suggestion)">
              {{ suggestion.action }}
            </el-button>
          </div>
        </el-collapse-item>
      </el-collapse>
    </div>

    <div class="analyzer-section">
      <h3>📊 尺寸对比</h3>
      
      <div class="comparison">
        <div class="comparison-item" v-for="compare in comparisons" :key="compare.label">
          <div class="comparison-header">
            <span>{{ compare.label }}</span>
            <span :class="compare.diffClass">{{ compare.diff }}</span>
          </div>
          <div class="comparison-bars">
            <div class="comparison-bar current" :style="{ width: compare.currentPercent + '%' }">
              <span>当前 {{ compare.current }}{{ compare.unit }}</span>
            </div>
            <div class="comparison-bar standard" :style="{ width: compare.standardPercent + '%' }">
              <span>标准 {{ compare.standard }}{{ compare.unit }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  humanData: {
    type: Object,
    required: true
  },
  currentPose: {
    type: Object,
    default: () => ({})
  }
})

const activeSuggestions = ref(['工作台高度'])

// 计算BMI相关
const bmi = computed(() => {
  const heightM = props.humanData.dimensions.stature / 100
  return props.humanData.weight / (heightM * heightM)
})

const bmiStatus = computed(() => {
  if (bmi.value < 18.5) return '偏瘦'
  if (bmi.value < 24) return '正常'
  if (bmi.value < 28) return '超重'
  return '肥胖'
})

const bmiTagType = computed(() => {
  if (bmi.value < 18.5) return 'warning'
  if (bmi.value < 24) return 'success'
  if (bmi.value < 28) return 'warning'
  return 'danger'
})

const bmiColor = computed(() => {
  if (bmi.value < 18.5) return '#e6a23c'
  if (bmi.value < 24) return '#67c23a'
  if (bmi.value < 28) return '#e6a23c'
  return '#f56c6c'
})

const bmiPercentage = computed(() => {
  // 将BMI映射到0-100% (假设10-40为范围)
  return Math.min(100, Math.max(0, (bmi.value - 10) / 30 * 100))
})

// 尺寸数据
const dimensionData = computed(() => [
  { 
    label: '身高', 
    value: props.humanData.dimensions.stature, 
    unit: 'cm', 
    percentile: getPercentileText('stature', props.humanData.dimensions.stature, props.humanData.gender),
    status: getStatusClass('stature', props.humanData.dimensions.stature, props.humanData.gender)
  },
  { 
    label: '肩宽', 
    value: props.humanData.dimensions.shoulderBreadth, 
    unit: 'cm',
    percentile: getPercentileText('shoulderBreadth', props.humanData.dimensions.shoulderBreadth, props.humanData.gender),
    status: getStatusClass('shoulderBreadth', props.humanData.dimensions.shoulderBreadth, props.humanData.gender)
  },
  { 
    label: '胸围', 
    value: props.humanData.dimensions.chestGirth, 
    unit: 'cm',
    percentile: getPercentileText('chestGirth', props.humanData.dimensions.chestGirth, props.humanData.gender),
    status: getStatusClass('chestGirth', props.humanData.dimensions.chestGirth, props.humanData.gender)
  },
  { 
    label: '腰围', 
    value: props.humanData.dimensions.waistGirth, 
    unit: 'cm',
    percentile: getPercentileText('waistGirth', props.humanData.dimensions.waistGirth, props.humanData.gender),
    status: getStatusClass('waistGirth', props.humanData.dimensions.waistGirth, props.humanData.gender)
  },
  { 
    label: '臀围', 
    value: props.humanData.dimensions.hipGirth, 
    unit: 'cm',
    percentile: getPercentileText('hipGirth', props.humanData.dimensions.hipGirth, props.humanData.gender),
    status: getStatusClass('hipGirth', props.humanData.dimensions.hipGirth, props.humanData.gender)
  },
  { 
    label: '臂长', 
    value: props.humanData.dimensions.armLength, 
    unit: 'cm',
    percentile: getPercentileText('armLength', props.humanData.dimensions.armLength, props.humanData.gender),
    status: getStatusClass('armLength', props.humanData.dimensions.armLength, props.humanData.gender)
  },
])

// 姿势数据
const postureData = computed(() => [
  { 
    icon: '💺', 
    label: '坐姿舒适度', 
    value: '良好', 
    score: 85,
    color: '#67c23a',
    suggestion: '建议保持腰部支撑'
  },
  { 
    icon: '🖱️', 
    label: '操作可达性', 
    value: '优秀', 
    score: 92,
    color: '#67c23a',
    suggestion: '所有控件均在舒适范围内'
  },
  { 
    icon: '👀', 
    label: '视觉舒适度', 
    value: '一般', 
    score: 65,
    color: '#e6a23c',
    suggestion: '屏幕高度建议调整'
  },
  { 
    icon: '💪', 
    label: '肌肉负荷', 
    value: '低风险', 
    score: 78,
    color: '#67c23a',
    suggestion: '建议定期休息'
  }
])

// 人体工学建议
const ergoSuggestions = computed(() => [
  {
    icon: '📏',
    title: '工作台高度',
    priority: '高优先级',
    type: 'warning',
    content: `根据您${props.humanData.dimensions.stature}cm的身高，建议工作台高度调整为${calculateDeskHeight()}cm，肘部应呈90-110°弯曲。`,
    action: '应用推荐高度'
  },
  {
    icon: '💺',
    title: '座椅设置',
    priority: '中优先级',
    type: 'info',
    content: `座椅高度应使双脚平放地面，大腿与地面平行。建议座椅高度${calculateSeatHeight()}cm。`,
    action: '查看座椅指南'
  },
  {
    icon: '🖥️',
    title: '显示器位置',
    priority: '中优先级',
    type: 'info',
    content: '显示器上缘应与眼睛平齐，距离眼睛50-70cm，避免颈部过度弯曲。',
    action: '调整显示位置'
  },
  {
    icon: '🖱️',
    title: '输入设备',
    priority: '低优先级',
    type: 'success',
    content: '键盘和鼠标应位于肘部高度，手腕保持平直，避免腕管综合症。',
    action: '查看正确姿势'
  }
])

// 尺寸对比
const comparisons = computed(() => {
  const standardMale = {
    stature: 170,
    shoulderBreadth: 43,
    chestGirth: 90,
    waistGirth: 76,
    armLength: 55
  }
  
  return [
    {
      label: '身高对比',
      current: props.humanData.dimensions.stature,
      standard: standardMale.stature,
      unit: 'cm',
      diff: ((props.humanData.dimensions.stature - standardMale.stature) / standardMale.stature * 100).toFixed(1) + '%',
      diffClass: props.humanData.dimensions.stature > standardMale.stature ? 'higher' : 'lower',
      currentPercent: 50 + (props.humanData.dimensions.stature - standardMale.stature) / 2,
      standardPercent: 50
    },
    {
      label: '肩宽对比',
      current: props.humanData.dimensions.shoulderBreadth,
      standard: standardMale.shoulderBreadth,
      unit: 'cm',
      diff: ((props.humanData.dimensions.shoulderBreadth - standardMale.shoulderBreadth) / standardMale.shoulderBreadth * 100).toFixed(1) + '%',
      diffClass: props.humanData.dimensions.shoulderBreadth > standardMale.shoulderBreadth ? 'higher' : 'lower',
      currentPercent: 50 + (props.humanData.dimensions.shoulderBreadth - standardMale.shoulderBreadth) * 2,
      standardPercent: 50
    }
  ]
})

// 计算建议工作台高度
const calculateDeskHeight = () => {
  const height = props.humanData.dimensions.stature
  // 简化公式：身高 * 0.25 + 小腿高
  return Math.round(height * 0.25 + 40)
}

// 计算建议座椅高度
const calculateSeatHeight = () => {
  const height = props.humanData.dimensions.stature
  // 简化公式：身高 * 0.25 - 2
  return Math.round(height * 0.25 - 2)
}

// 获取百分位文本
const getPercentileText = (dimension, value, gender) => {
  // 简化计算，实际应查询GB/T标准数据表
  const standards = {
    male: {
      stature: { p5: 162, p50: 170, p95: 178 },
      shoulderBreadth: { p5: 39, p50: 43, p95: 47 },
      chestGirth: { p5: 84, p50: 90, p95: 96 },
      waistGirth: { p5: 71, p50: 76, p95: 81 },
      armLength: { p5: 52, p50: 55, p95: 58 }
    },
    female: {
      stature: { p5: 152, p50: 158, p95: 164 },
      shoulderBreadth: { p5: 34, p50: 37, p95: 40 },
      chestGirth: { p5: 79, p50: 84, p95: 89 },
      waistGirth: { p5: 64, p50: 68, p95: 72 },
      armLength: { p5: 47, p50: 50, p95: 53 }
    }
  }
  
  const genderStandards = standards[gender] || standards.male
  const dimStandards = genderStandards[dimension]
  
  if (!dimStandards) return '标准数据'
  
  if (value < dimStandards.p5) return '< P5'
  if (value < dimStandards.p50) return 'P5-P50'
  if (value < dimStandards.p95) return 'P50-P95'
  return '> P95'
}

// 获取状态类
const getStatusClass = (dimension, value, gender) => {
  const percentileText = getPercentileText(dimension, value, gender)
  if (percentileText.includes('< P5') || percentileText.includes('> P95')) return 'warning'
  return 'normal'
}

// 应用建议
const applySuggestion = (suggestion) => {
  console.log('应用建议:', suggestion.title)
  // 这里可以实现具体的建议应用逻辑
}
</script>

<style scoped>
.ergo-analyzer {
  height: 100%;
  overflow-y: auto;
}

.analyzer-section {
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--el-border-color-lighter);
}

.analyzer-section:last-child {
  border-bottom: none;
  margin-bottom: 0;
}

.analyzer-section h3 {
  margin: 0 0 16px 0;
  font-size: 16px;
  font-weight: 600;
  color: var(--el-text-color-primary);
  display: flex;
  align-items: center;
  gap: 8px;
}

.data-grid {
  margin-bottom: 16px;
}

.data-card {
  background: var(--el-bg-color-page);
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 12px;
  border: 1px solid var(--el-border-color-lighter);
  transition: all 0.3s ease;
}

.data-card:hover {
  border-color: var(--el-color-primary-light-5);
  box-shadow: var(--el-box-shadow-light);
}

.data-label {
  font-size: 12px;
  color: var(--el-text-color-secondary);
  margin-bottom: 4px;
}

.data-value {
  font-size: 20px;
  font-weight: 600;
  color: var(--el-text-color-primary);
  margin-bottom: 4px;
}

.data-unit {
  font-size: 12px;
  color: var(--el-text-color-secondary);
  margin-left: 4px;
}

.data-percentile {
  font-size: 11px;
  padding: 2px 6px;
  border-radius: 10px;
  display: inline-block;
  background: var(--el-color-primary-light-9);
  color: var(--el-color-primary);
}

.data-percentile.warning {
  background: var(--el-color-warning-light-9);
  color: var(--el-color-warning);
}

.data-percentile.normal {
  background: var(--el-color-success-light-9);
  color: var(--el-color-success);
}

.bmi-card {
  background: var(--el-bg-color-page);
  border-radius: 8px;
  padding: 16px;
  border: 1px solid var(--el-border-color-lighter);
}

.bmi-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.bmi-header span {
  font-size: 14px;
  font-weight: 500;
  color: var(--el-text-color-primary);
}

.bmi-value {
  font-size: 32px;
  font-weight: 700;
  text-align: center;
  margin: 16px 0;
  color: var(--el-text-color-primary);
}

.bmi-scale {
  display: flex;
  justify-content: space-between;
  font-size: 11px;
  color: var(--el-text-color-secondary);
  margin-top: 8px;
}

.posture-analysis {
  display: grid;
  gap: 12px;
}

.posture-card {
  background: var(--el-bg-color-page);
  border-radius: 8px;
  padding: 12px;
  border: 1px solid var(--el-border-color-lighter);
}

.posture-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.posture-icon {
  font-size: 24px;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--el-color-primary-light-9);
  border-radius: 8px;
}

.posture-info {
  flex: 1;
}

.posture-label {
  font-size: 13px;
  font-weight: 500;
  color: var(--el-text-color-primary);
  margin-bottom: 2px;
}

.posture-value {
  font-size: 12px;
  color: var(--el-text-color-secondary);
}

.posture-suggestion {
  font-size: 12px;
  color: var(--el-text-color-regular);
  margin-top: 8px;
  line-height: 1.4;
}

.suggestions-collapse {
  border: 1px solid var(--el-border-color-lighter);
  border-radius: 8px;
  overflow: hidden;
}

.suggestion-title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 500;
}

.suggestion-icon {
  font-size: 16px;
}

.suggestion-content {
  font-size: 13px;
  line-height: 1.5;
  color: var(--el-text-color-regular);
  margin-bottom: 12px;
}

.suggestion-actions {
  text-align: right;
}

.comparison {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.comparison-item {
  background: var(--el-bg-color-page);
  border-radius: 8px;
  padding: 12px;
  border: 1px solid var(--el-border-color-lighter);
}

.comparison-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  font-size: 13px;
  font-weight: 500;
}

.comparison-header .higher {
  color: var(--el-color-success);
}

.comparison-header .lower {
  color: var(--el-color-warning);
}

.comparison-bars {
  display: flex;
  align-items: center;
  height: 24px;
  background: var(--el-border-color-lighter);
  border-radius: 4px;
  overflow: hidden;
  position: relative;
}

.comparison-bar {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: width 0.5s ease;
  position: relative;
}

.comparison-bar.current {
  background: var(--el-color-primary-light-3);
  color: white;
  font-size: 11px;
  font-weight: 500;
}

.comparison-bar.standard {
  background: var(--el-color-success-light-3);
  color: white;
  font-size: 11px;
  font-weight: 500;
}

.comparison-bar span {
  padding: 0 4px;
  white-space: nowrap;
}
</style>