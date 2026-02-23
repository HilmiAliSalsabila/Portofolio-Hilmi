<template>
  <header class="glass fixed-header">
    <nav class="container nav-content">
      <div class="logo">
        <span class="gradient-text font-bold text-xl">Portfolio</span>
      </div>
      <ul class="nav-links">
        <li><a href="#hero">Home</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>
</template>

<style scoped>
.fixed-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 1rem 0;
  border-top: none;
  border-left: none;
  border-right: none;
}

.nav-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-links {
  display: flex;
  gap: 2rem;
}

.nav-links a {
  font-weight: 500;
  color: var(--text-muted);
}

.nav-links a:hover {
  color: var(--accent-primary);
}

.font-bold {
  font-weight: 700;
}
.text-xl {
  font-size: 1.25rem;
}
</style>
