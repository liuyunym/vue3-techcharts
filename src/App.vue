<template>
  <div class="dashboard">
    <AppHeader />
    <main class="main">
      <LeftPanel />
      <CenterPanel />
      <RightPanel />
    </main>
    <AppFooter />
  </div>
</template>

<script setup>
import AppHeader from './components/Layout/AppHeader.vue'
import LeftPanel from './components/Layout/LeftPanel.vue'
import CenterPanel from './components/Layout/CenterPanel.vue'
import RightPanel from './components/Layout/RightPanel.vue'
import AppFooter from './components/Layout/AppFooter .vue'
</script>

<style>
* { 
  margin: 0; 
  padding: 0; 
  box-sizing: border-box; 
}
html, body, #app { 
  width: 100%; 
  height: 100%; 
  background: #061228; 
  overflow: hidden;
  font-family: 'Microsoft YaHei', 'PingFang SC', sans-serif;
}
</style>

<style scoped>
.dashboard {
  width: 100vw;
  height: 100vh;
  background: #061228;
  display: grid;
  grid-template-rows: 7vh 1fr 16vh;  /* 顶部7%，底部16% */
  gap: 0.6vh;
  padding: 0.6vh 0.6vw;
  overflow: hidden;
}

.main {
  display: grid;
  grid-template-columns: 16vw 1fr 16vw;  /* 左右各16% */
  gap: 0.6vw;
  min-height: 0;
  overflow: hidden;
}
</style>