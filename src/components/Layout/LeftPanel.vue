<template>
  <aside class="left-panel">
    <div class="panel-card">
      <div class="panel-title">近30天销售趋势</div>
      <div ref="trendRef" class="chart-box"></div>
    </div>
    <div class="panel-card">
      <div class="panel-title">商品品类销售</div>
      <div ref="categoryRef" class="chart-box"></div>
    </div>
    <div class="panel-card">
      <div class="panel-title">用户来源</div>
      <div ref="sourceRef" class="chart-box"></div>
    </div>
  </aside>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import * as echarts from 'echarts'

const trendRef = ref(null)
const categoryRef = ref(null)
const sourceRef = ref(null)

let trendChart = null
let categoryChart = null
let sourceChart = null

// 根据屏幕宽度计算字体大小
const getFontSize = () => {
  const w = window.innerWidth
  if (w >= 1920) return 11
  if (w >= 1440) return 10
  if (w >= 1024) return 9
  return 8
}

const initTrend = () => {
  if (!trendRef.value) return
  if (trendChart) trendChart.dispose()
  trendChart = echarts.init(trendRef.value)
  const fs = getFontSize()
  trendChart.setOption({
    grid: { left: '10%', right: '5%', top: '10%', bottom: '15%' },
    xAxis: {
      type: 'category',
      data: ['1日', '5日', '9日', '13日', '17日', '21日', '25日', '30日'],
      axisLine: { lineStyle: { color: 'rgba(255,255,255,0.06)' } },
      axisLabel: { color: 'rgba(255,255,255,0.4)', fontSize: fs }
    },
    yAxis: {
      type: 'value',
      splitLine: { lineStyle: { color: 'rgba(255,255,255,0.04)' } },
      axisLabel: { color: 'rgba(255,255,255,0.4)', fontSize: fs }
    },
    series: [{
      type: 'line',
      data: [120, 200, 150, 280, 220, 340, 290, 400],
      smooth: true,
      lineStyle: { color: '#22d3ee', width: 2 },
      itemStyle: { color: '#22d3ee' },
      areaStyle: {
        color: {
          type: 'linear',
          x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: 'rgba(34, 211, 238, 0.25)' },
            { offset: 1, color: 'rgba(34, 211, 238, 0)' }
          ]
        }
      }
    }]
  })
}

const initCategory = () => {
  if (!categoryRef.value) return
  if (categoryChart) categoryChart.dispose()
  categoryChart = echarts.init(categoryRef.value)
  const fs = getFontSize()
  categoryChart.setOption({
    grid: { left: '10%', right: '5%', top: '10%', bottom: '15%' },
    xAxis: {
      type: 'category',
      data: ['电子', '服装', '食品', '图书', '家居'],
      axisLine: { lineStyle: { color: 'rgba(255,255,255,0.06)' } },
      axisLabel: { color: 'rgba(255,255,255,0.4)', fontSize: fs }
    },
    yAxis: {
      type: 'value',
      splitLine: { lineStyle: { color: 'rgba(255,255,255,0.04)' } },
      axisLabel: { color: 'rgba(255,255,255,0.4)', fontSize: fs }
    },
    series: [{
      type: 'bar',
      data: [350, 280, 250, 150, 120],
      barWidth: '40%',
      itemStyle: {
        color: {
          type: 'linear',
          x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: '#22d3ee' },
            { offset: 1, color: '#22d3ee33' }
          ]
        },
        borderRadius: [3, 3, 0, 0]
      }
    }]
  })
}

const initSource = () => {
  if (!sourceRef.value) return
  if (sourceChart) sourceChart.dispose()
  sourceChart = echarts.init(sourceRef.value)
  const fs = getFontSize()
  sourceChart.setOption({
    legend: {
      orient: 'vertical',
      right: '2%',
      top: 'center',
      textStyle: { color: 'rgba(255,255,255,0.5)', fontSize: fs }
    },
    series: [{
      type: 'pie',
      radius: ['35%', '60%'],
      label: { show: false },
      data: [
        { value: 335, name: '直接访问', itemStyle: { color: '#22d3ee' } },
        { value: 280, name: '搜索引擎', itemStyle: { color: '#8b5cf6' } },
        { value: 234, name: '社交媒体', itemStyle: { color: '#f59e0b' } },
        { value: 150, name: '广告投放', itemStyle: { color: '#22c55e' } }
      ]
    }]
  })
}

const initAll = () => {
  nextTick(() => {
    initTrend()
    initCategory()
    initSource()
  })
}

let resizeTimer = null
const handleResize = () => {
  if (resizeTimer) clearTimeout(resizeTimer)
  resizeTimer = setTimeout(() => {
    initTrend()
    initCategory()
    initSource()
  }, 300)
}

onMounted(() => {
  initAll()
  window.addEventListener('resize', handleResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
  if (resizeTimer) clearTimeout(resizeTimer)
  trendChart?.dispose()
  categoryChart?.dispose()
  sourceChart?.dispose()
})
</script>

<style scoped>
.left-panel {
  display: grid;
  grid-template-rows: 1fr 1fr 1fr;
  gap: 0.6vh;
  height: 100%;
  overflow: hidden;
}

.panel-card {
  background: rgba(7, 27, 58, 0.6);
  border: 1px solid rgba(34, 211, 238, 0.12);
  border-radius: 0.5vh;
  padding: 0.6vh 0.5vw;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.panel-title {
  font-size: 1.1vh;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 0.3vh;
  padding-bottom: 0.3vh;
  border-bottom: 1px solid rgba(34, 211, 238, 0.06);
  letter-spacing: 0.05vw;
  flex-shrink: 0;
}

.chart-box {
  flex: 1;
  min-height: 0;
  width: 100%;
}
</style>