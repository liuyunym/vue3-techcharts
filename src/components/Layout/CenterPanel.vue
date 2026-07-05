<template>
  <section class="center-panel">
    <div class="panel-card map-card">
      <div class="panel-title">全国销售分布</div>
      <div ref="mapRef" class="chart-box"></div>
    </div>
    
    <div class="metrics-row">
      <div class="metric-card">
        <span class="metric-label">今日销售额</span>
        <span class="metric-value">￥328.6万</span>
        <span class="metric-change up">↑ 12.5%</span>
      </div>
      <div class="metric-card">
        <span class="metric-label">订单数</span>
        <span class="metric-value">1,286</span>
        <span class="metric-change up">↑ 8.3%</span>
      </div>
      <div class="metric-card">
        <span class="metric-label">客单价</span>
        <span class="metric-value">￥255</span>
        <span class="metric-change up">↑ 13.2%</span>
      </div>
      <div class="metric-card">
        <span class="metric-label">转化率</span>
        <span class="metric-value">18.6%</span>
        <span class="metric-change up">↑ 3.2%</span>
      </div>
    </div>
    
    <div class="panel-card order-list">
      <div class="panel-title">实时订单动态</div>
      <div class="order-scroll">
        <div v-for="(order, i) in orders" :key="i" class="order-item">
          <span class="order-user">{{ order.user }}</span>
          <span class="order-product">{{ order.product }}</span>
          <span class="order-price">￥{{ order.price }}</span>
          <span class="order-status" :class="order.status">{{ order.statusText }}</span>
          <span class="order-time">{{ order.time }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import * as echarts from 'echarts'

const mapRef = ref(null)
let mapChart = null

const orders = ref([
  { user: '张***', product: 'iPhone 15', price: '6,999', status: 'paid', statusText: '已付款', time: '15:32:18' },
  { user: '李***', product: 'MacBook Pro', price: '12,999', status: 'paid', statusText: '已付款', time: '15:29:42' },
  { user: '王***', product: 'AirPods Pro', price: '1,899', status: 'pending', statusText: '待付款', time: '15:27:15' },
  { user: '赵***', product: 'iPad Air', price: '4,799', status: 'paid', statusText: '已付款', time: '15:23:08' },
  { user: '孙***', product: 'Apple Watch', price: '3,199', status: 'shipped', statusText: '已发货', time: '15:18:56' }
])

const getFontSize = () => {
  const w = window.innerWidth
  if (w >= 1920) return 10
  if (w >= 1440) return 9
  return 8
}

const initMap = () => {
  if (!mapRef.value) return
  if (mapChart) mapChart.dispose()
  mapChart = echarts.init(mapRef.value)
  const fs = getFontSize()
  mapChart.setOption({
    grid: { left: 0, right: 0, top: 0, bottom: 0 },
    xAxis: { show: false, min: 0, max: 100 },
    yAxis: { show: false, min: 0, max: 100 },
    series: [{
      type: 'scatter',
      symbolSize: (val) => val[2] * 0.25 + 6,
      data: [
        [30, 60, 80], [50, 40, 60], [70, 30, 100],
        [20, 50, 40], [80, 70, 90], [40, 20, 50],
        [60, 80, 70], [90, 50, 30], [10, 80, 45]
      ],
      itemStyle: {
        color: {
          type: 'radial',
          x: 0.5, y: 0.5, r: 0.5,
          colorStops: [
            { offset: 0, color: 'rgba(34, 211, 238, 0.8)' },
            { offset: 1, color: 'rgba(34, 211, 238, 0.05)' }
          ]
        },
        shadowColor: 'rgba(34, 211, 238, 0.2)',
        shadowBlur: 8
      },
      label: {
        show: true,
        formatter: (p) => ['北京', '上海', '广州', '深圳', '杭州', '成都', '武汉', '南京', '重庆'][p.dataIndex],
        color: 'rgba(255,255,255,0.5)',
        fontSize: fs
      }
    }]
  })
}

const initAll = () => {
  nextTick(() => { initMap() })
}

let resizeTimer = null
const handleResize = () => {
  if (resizeTimer) clearTimeout(resizeTimer)
  resizeTimer = setTimeout(() => {
    initMap()
  }, 300)
}

onMounted(() => {
  initAll()
  window.addEventListener('resize', handleResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
  if (resizeTimer) clearTimeout(resizeTimer)
  mapChart?.dispose()
})
</script>

<style scoped>
.center-panel {
  display: grid;
  grid-template-rows: 1fr 7vh 1fr;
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

.metrics-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;
  gap: 0.5vw;
}

.metric-card {
  background: rgba(7, 27, 58, 0.6);
  border: 1px solid rgba(34, 211, 238, 0.12);
  border-radius: 0.5vh;
  padding: 0.5vh 0.5vw;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.metric-label {
  font-size: 1vh;
  color: rgba(255, 255, 255, 0.35);
  letter-spacing: 0.05vw;
}
.metric-value {
  font-size: 1.8vh;
  font-weight: bold;
  color: #22d3ee;
  margin: 0.2vh 0;
}
.metric-change {
  font-size: 0.9vh;
  padding: 0.1vh 0.5vw;
  border-radius: 1vh;
}
.metric-change.up { color: #22c55e; background: rgba(34, 197, 94, 0.12); }
.metric-change.down { color: #ef4444; background: rgba(239, 68, 68, 0.12); }

.order-list { overflow: hidden; }
.order-scroll {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.2vh;
}
.order-scroll::-webkit-scrollbar { width: 0.15vw; }
.order-scroll::-webkit-scrollbar-thumb { background: rgba(34, 211, 238, 0.2); border-radius: 0.1vw; }

.order-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.3vh 0.4vw;
  background: rgba(34, 211, 238, 0.03);
  border-radius: 0.3vh;
  font-size: 1vh;
  color: rgba(255, 255, 255, 0.6);
}
.order-user { color: #22d3ee; font-weight: 500; }
.order-product { flex: 1; margin: 0 0.3vw; }
.order-price { color: #f59e0b; font-weight: bold; }
.order-status {
  padding: 0.1vh 0.3vw;
  border-radius: 0.2vh;
  font-size: 0.8vh;
}
.order-status.paid { color: #22c55e; background: rgba(34, 197, 94, 0.12); }
.order-status.pending { color: #f59e0b; background: rgba(245, 158, 11, 0.12); }
.order-status.shipped { color: #22d3ee; background: rgba(34, 211, 238, 0.12); }
.order-time { color: rgba(255, 255, 255, 0.25); font-size: 0.8vh; }
</style>