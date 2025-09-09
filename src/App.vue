<template>
  <div class="app">
    <!-- Header en la parte superior -->
    <Header />

    <!-- Contenedor principal con SideBar y TaskList -->
    <div class="main-container">
      <!-- SideBar en el lado izquierdo -->
      <SideBar />

      <!-- TaskList en la parte central -->
      <TaskList />
    </div>

    <!-- Footer en la parte inferior -->
    <Footer />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import SideBar from './components/SideBar.vue'
import TaskList from './components/TaskList.vue'
import Footer from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    Header,
    SideBar,
    TaskList,
    Footer
  }
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-container {
  display: flex;
  flex: 1;
}
</style>