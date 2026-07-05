<template>
  <header class="header">
    <div class="header-left">
      <span class="logo">📊</span>
      <span class="title">SmartMall 数据运营驾驶舱</span>
    </div>
    <div class="header-center">
      <span class="time">{{ currentTime }}</span>
    </div>
    <div class="header-right">
      <div class="metric-item">
        <span class="metric-label">今日订单</span>
        <span class="metric-value">1,286</span>
      </div>
      <div class="metric-divider"></div>
      <div class="metric-item">
        <span class="metric-label">销售额</span>
        <span class="metric-value">￥328.6万</span>
      </div>
      <div class="metric-divider"></div>
      <div class="metric-item">
        <span class="metric-label">客单价</span>
        <span class="metric-value">￥255</span>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const currentTime = ref('')

const updateTime = () => {
  const now = new Date()
  currentTime.value = now.toLocaleString('zh-CN', { hour12: false })
}

onMounted(() => {
  updateTime()
  const timer = setInterval(updateTime, 1000)
  window._timeTimer = timer
})

onBeforeUnmount(() => {
  if (window._timeTimer) clearInterval(window._timeTimer)
})
</script>

<style scoped>
.header {
  background: rgba(7, 27, 58, 0.8);
  border: 1px solid rgba(34, 211, 238, 0.2);
  border-radius: 0.6vh;
  backdrop-filter: blur(10px);
  display: grid;
  grid-template-columns: 1fr 1.5fr 1.5fr;
  align-items: center;
  padding: 0 1.5vw;
  height: 100%;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 0.6vw;
}
.logo { font-size: 2.2vh; }
.title {
  font-size: 1.8vh;
  font-weight: bold;
  background: linear-gradient(90deg, #22d3ee, #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  white-space: nowrap;
}

.header-center { text-align: center; }
.time {
  font-size: 2vh;
  font-weight: bold;
  color: #22d3ee;
  text-shadow: 0 0 2vh rgba(34, 211, 238, 0.3);
  font-family: 'Courier New', monospace;
  letter-spacing: 0.2vw;
}

.header-right {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 1.2vw;
}
.metric-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.metric-label {
  font-size: 1vh;
  color: rgba(255, 255, 255, 0.4);
  letter-spacing: 0.05vw;
}
.metric-value {
  font-size: 1.6vh;
  font-weight: bold;
  color: #22d3ee;
}
.metric-divider {
  width: 0.06vw;
  height: 2.5vh;
  background: rgba(34, 211, 238, 0.2);
}
</style>