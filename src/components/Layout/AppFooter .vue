<template>
  <footer class="footer">
    <div class="footer-card">
      <div class="card-title">支付方式占比</div>
      <div ref="paymentRef" class="chart-box"></div>
    </div>
    <div class="footer-card">
      <div class="card-title">新老用户对比</div>
      <div ref="userRef" class="chart-box"></div>
    </div>
    <div class="footer-card">
      <div class="card-title">库存预警</div>
      <div class="stock-list">
        <div v-for="item in stockData" :key="item.name" class="stock-item">
          <span class="stock-name">{{ item.name }}</span>
          <span class="stock-count" :style="{ color: item.count < 10 ? '#ef4444' : '#f59e0b' }">
            {{ item.count }}件
          </span>
          <div class="stock-bar">
            <div class="stock-bar-fill" :style="{ 
              width: (item.count / 30 * 100) + '%', 
              background: item.count < 10 ? '#ef4444' : '#f59e0b' 
            }"></div>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import * as echarts from 'echarts'

const paymentRef = ref(null)
const userRef = ref(null)
let paymentChart = null
let userChart = null

const stockData = ref([
  { name: 'iPhone 15', count: 5 },
  { name: 'AirPods Pro', count: 12 },
  { name: '充电器', count: 8 },
  { name: '手机壳', count: 18 }
])

const getFontSize = () => {
  const w = window.innerWidth
  if (w >= 1920) return 9
  if (w >= 1440) return 8
  return 7
}

const initPayment = () => {
  if (!paymentRef.value) return
  if (paymentChart) paymentChart.dispose()
  paymentChart = echarts.init(paymentRef.value)
  const fs = getFontSize()
  paymentChart.setOption({
    series: [{
      type: 'pie',
      radius: ['30%', '55%'],
      label: {
        color: 'rgba(255,255,255,0.5)',
        fontSize: fs,
        formatter: '{b}\n{d}%'
      },
      data: [
        { value: 45, name: '微信', itemStyle: { color: '#22c55e' } },
        { value: 30, name: '支付宝', itemStyle: { color: '#22d3ee' } },
        { value: 15, name: '银行卡', itemStyle: { color: '#8b5cf6' } },
        { value: 10, name: '其他', itemStyle: { color: '#f59e0b' } }
      ]
    }]
  })
}

const initUser = () => {
  if (!userRef.value) return
  if (userChart) userChart.dispose()
  userChart = echarts.init(userRef.value)
  const fs = getFontSize()
  userChart.setOption({
    grid: { left: '12%', right: '5%', top: '10%', bottom: '18%' },
    xAxis: {
      type: 'category',
      data: ['周一', '周二', '周三', '周四', '周五', '周六', '周日'],
      axisLine: { lineStyle: { color: 'rgba(255,255,255,0.05)' } },
      axisLabel: { color: 'rgba(255,255,255,0.25)', fontSize: fs }
    },
    yAxis: {
      type: 'value',
      splitLine: { lineStyle: { color: 'rgba(255,255,255,0.03)' } },
      axisLabel: { color: 'rgba(255,255,255,0.25)', fontSize: fs }
    },
    legend: {
      bottom: 0,
      textStyle: { color: 'rgba(255,255,255,0.35)', fontSize: fs },
      itemWidth: 8,
      itemHeight: 5
    },
    series: [
      {
        name: '新用户',
        type: 'bar',
        stack: 'total',
        data: [120, 150, 180, 200, 220, 280, 250],
        itemStyle: { color: '#22d3ee' }
      },
      {
        name: '老用户',
        type: 'bar',
        stack: 'total',
        data: [80, 100, 130, 160, 190, 220, 200],
        itemStyle: { color: '#8b5cf6', borderRadius: [2, 2, 0, 0] }
      }
    ]
  })
}

const initAll = () => {
  nextTick(() => {
    initPayment()
    initUser()
  })
}

let resizeTimer = null
const handleResize = () => {
  if (resizeTimer) clearTimeout(resizeTimer)
  resizeTimer = setTimeout(() => {
    initPayment()
    initUser()
  }, 300)
}

onMounted(() => {
  initAll()
  window.addEventListener('resize', handleResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
  if (resizeTimer) clearTimeout(resizeTimer)
  paymentChart?.dispose()
  userChart?.dispose()
})
</script>

<style scoped>
.footer {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 0.6vw;
  height: 100%;
  overflow: hidden;
}

.footer-card {
  background: rgba(7, 27, 58, 0.6);
  border: 1px solid rgba(34, 211, 238, 0.12);
  border-radius: 0.5vh;
  padding: 0.4vh 0.4vw;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.card-title {
  font-size: 1vh;
  color: rgba(255, 255, 255, 0.5);
  margin-bottom: 0.2vh;
  padding-bottom: 0.2vh;
  border-bottom: 1px solid rgba(34, 211, 238, 0.05);
  flex-shrink: 0;
  letter-spacing: 0.05vw;
}

.chart-box { flex: 1; min-height: 0; width: 100%; }

.stock-list {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 0.2vh;
}

.stock-item {
  display: flex;
  align-items: center;
  gap: 0.3vw;
  font-size: 1vh;
}

.stock-name {
  color: rgba(255, 255, 255, 0.5);
  width: 4.5vw;
  flex-shrink: 0;
}

.stock-count {
  font-weight: bold;
  width: 2.5vw;
  flex-shrink: 0;
  text-align: right;
  font-size: 1vh;
}

.stock-bar {
  flex: 1;
  height: 0.25vh;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 0.15vh;
  overflow: hidden;
}

.stock-bar-fill {
  height: 100%;
  border-radius: 0.15vh;
  transition: width 0.5s ease;
}
</style>