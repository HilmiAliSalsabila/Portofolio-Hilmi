<template>
  <section id="hero" class="hero-section">
    <div class="container hero-content">
      <h1 class="hero-title">
        Building <span class="gradient-text">Scalable Solutions</span> for
        Mobile & Web
      </h1>
      <p class="hero-subtitle">
        Hi, I'm **Hilmi Ali Salsabila**. A Mobile Developer, Web Developer, and
        Data Scientist currently helping the HPIT team at PT Kereta Cepat
        Indonesia China (KCIC).
      </p>
      <div class="hero-actions">
        <a href="#projects" class="btn btn-primary">View My Work</a>
        <a href="#contact" class="btn btn-outline">Let's Talk</a>
      </div>
    </div>
    <div class="hero-blob"></div>
  </section>
</template>

<style scoped>
.hero-section {
  position: relative;
  min-height: 90vh;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero-content {
  position: relative;
  z-index: 2;
  text-align: center;
  max-width: 800px;
}

.hero-title {
  font-size: clamp(2.5rem, 8vw, 4.5rem);
  line-height: 1.1;
  margin-bottom: 1.5rem;
  font-weight: 700;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: var(--text-muted);
  margin-bottom: 2.5rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.btn-outline {
  border: 1px solid var(--glass-border);
  color: var(--text-main);
  background: rgba(255, 255, 255, 0.05);
}

.btn-outline:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: var(--text-muted);
}

.hero-blob {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 600px;
  height: 600px;
  background: radial-gradient(
    circle,
    rgba(99, 102, 241, 0.15) 0%,
    transparent 70%
  );
  filter: blur(60px);
  z-index: 1;
}
</style>
