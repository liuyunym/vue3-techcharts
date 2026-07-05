<template>
  <aside class="right-panel">
    <div class="panel-card">
      <div class="panel-title">🏆 城市销售排行</div>
      <div class="rank-list">
        <div v-for="(item, i) in cityRank" :key="i" class="rank-item">
          <span class="rank-num" :class="i < 3 ? 'top' : ''">{{ i + 1 }}</span>
          <span class="rank-name">{{ item.name }}</span>
          <span class="rank-value">{{ item.value }}</span>
          <div class="rank-bar" :style="{ width: (item.value / cityRank[0].value * 100) + '%' }"></div>
        </div>
      </div>
    </div>
    
    <div class="panel-card">
      <div class="panel-title">🔥 热销商品 TOP10</div>
      <div class="rank-list">
        <div v-for="(item, i) in productRank" :key="i" class="rank-item">
          <span class="rank-num" :class="i < 3 ? 'top' : ''">{{ i + 1 }}</span>
          <span class="rank-name">{{ item.name }}</span>
          <span class="rank-value">{{ item.value }}</span>
        </div>
      </div>
    </div>
    
    <div class="panel-card">
      <div class="panel-title">📈 订单转化漏斗</div>
      <div ref="funnelRef" class="chart-box"></div>
    </div>
  </aside>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import * as echarts from 'echarts'

const funnelRef = ref(null)
let funnelChart = null

const cityRank = ref([
  { name: '北京', value: 1286 },
  { name: '上海', value: 1120 },
  { name: '广州', value: 980 },
  { name: '深圳', value: 856 },
  { name: '杭州', value: 723 },
  { name: '成都', value: 654 },
  { name: '武汉', value: 512 },
  { name: '南京', value: 487 }
])

const productRank = ref([
  { name: 'iPhone 15', value: 328 },
  { name: 'MacBook Pro', value: 256 },
  { name: 'AirPods Pro', value: 198 },
  { name: 'iPad Air', value: 167 },
  { name: 'Apple Watch', value: 145 },
  { name: 'Dyson 吸尘器', value: 123 },
  { name: 'Sony 耳机', value: 98 },
  { name: 'Nike 运动鞋', value: 87 },
  { name: 'Adidas 外套', value: 76 },
  { name: '小米 电视', value: 65 }
])

const getFontSize = () => {
  const w = window.innerWidth
  if (w >= 1920) return 10
  if (w >= 1440) return 9
  return 8
}

const initFunnel = () => {
  if (!funnelRef.value) return
  if (funnelChart) funnelChart.dispose()
  funnelChart = echarts.init(funnelRef.value)
  const fs = getFontSize()
  funnelChart.setOption({
    series: [{
      type: 'funnel',
      left: '10%',
      right: '10%',
      top: 0,
      bottom: 0,
      min: 0,
      max: 10000,
      sort: 'descending',
      gap: 2,
      label: {
        show: true,
        position: 'inside',
        color: '#fff',
        fontSize: fs,
        formatter: '{b}\n{c}'
      },
      itemStyle: {
        color: (params) => {
          const colors = ['#22d3ee', '#8b5cf6', '#f59e0b', '#22c55e', '#ef4444']
          return colors[params.dataIndex] || '#22d3ee'
        }
      },
      data: [
        { value: 10000, name: '浏览' },
        { value: 6500, name: '加购' },
        { value: 4200, name: '下单' },
        { value: 2800, name: '支付' },
        { value: 1200, name: '完成' }
      ]
    }]
  })
}

const initAll = () => {
  nextTick(() => { initFunnel() })
}

let resizeTimer = null
const handleResize = () => {
  if (resizeTimer) clearTimeout(resizeTimer)
  resizeTimer = setTimeout(() => {
    initFunnel()
  }, 300)
}

onMounted(() => {
  initAll()
  window.addEventListener('resize', handleResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
  if (resizeTimer) clearTimeout(resizeTimer)
  funnelChart?.dispose()
})
</script>

<style scoped>
.right-panel {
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

.chart-box { flex: 1; min-height: 0; width: 100%; }

.rank-list {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.15vh;
}
.rank-list::-webkit-scrollbar { width: 0.15vw; }
.rank-list::-webkit-scrollbar-thumb { background: rgba(34, 211, 238, 0.2); border-radius: 0.1vw; }

.rank-item {
  display: flex;
  align-items: center;
  gap: 0.3vw;
  padding: 0.15vh 0.3vw;
  background: rgba(34, 211, 238, 0.02);
  border-radius: 0.2vh;
  font-size: 1vh;
  color: rgba(255, 255, 255, 0.6);
  position: relative;
}

.rank-num {
  width: 1.4vh;
  height: 1.4vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.04);
  border-radius: 50%;
  font-size: 0.8vh;
  flex-shrink: 0;
}
.rank-num.top { background: rgba(245, 158, 11, 0.15); color: #f59e0b; font-weight: bold; }

.rank-name { flex: 1; }
.rank-value { font-weight: bold; color: #22d3ee; font-size: 1vh; }

.rank-bar {
  position: absolute;
  left: 0;
  top: 0;
  height: 100%;
  background: rgba(34, 211, 238, 0.06);
  border-radius: 0.2vh;
  z-index: 0;
}
.rank-item > * { position: relative; z-index: 1; }
</style>