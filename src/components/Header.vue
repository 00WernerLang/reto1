<template>
  <header class="header">
    <div class="logo-section">
      <div class="logo">L</div>
      <span class="logo-text">LOGO</span>
    </div>
    <h1 class="title">Library Center</h1>
  </header>
</template>

<script>
export default {
  name: 'Header'
}
</script>

<style scoped>
.header {
  background-color: #2563eb;
  color: white;
  padding: 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo-section {
  display: flex;
  align-items: center;
}

.logo {
  background-color: white;
  color: #2563eb;
  border-radius: 50%;
  width: 2.5rem;
  height: 2.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  margin-right: 0.75rem;
}

.logo-text {
  font-size: 0.875rem;
}

.title {
  font-size: 1.25rem;
  font-weight: bold;
  margin: 0;
}
</style>