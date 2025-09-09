<template>
  <aside class="sidebar">
    <nav>
      <ul class="nav-list">
        <li class="nav-item">
          <a href="#" class="nav-link">Libros</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link">Autores</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link">Generos</a>
        </li>
      </ul>
    </nav>
  </aside>
</template>

<script>
export default {
  name: 'SideBar'
}
</script>

<style scoped>
.sidebar {
  background-color: #f3f4f6;
  width: 16rem;
  min-height: 100%;
  padding: 1rem;
  border-right: 1px solid #d1d5db;
}

.nav-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.nav-item {
  margin-bottom: 0.5rem;
}

.nav-link {
  display: block;
  padding: 0.5rem;
  color: #374151;
  text-decoration: none;
  border-radius: 0.25rem;
  transition: background-color 0.2s;
}

.nav-link:hover {
  background-color: #e5e7eb;
}
</style>