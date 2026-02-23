<template>
  <section id="about" class="about-section glass glass-glow">
    <div class="container about-grid">
      <div class="about-text">
        <h2 class="text-left gradient-text">About Me</h2>
        <p class="mb-4">
          I am a graduate of Sunan Gunung Djati State Islamic University,
          Bandung, with a Bachelor’s degree in Informatics Engineering. My
          academic journey fueled a deep-seated passion for
          <strong>Android Development</strong>, where I enjoy crafting seamless
          mobile experiences, as well as specialized fields like
          <strong>Image & Audio Compression</strong> and
          <strong>Image Recognition</strong>.
        </p>
        <p class="mb-4">
          Currently, I serve as a
          <strong>Fullstack & Mobile Application Developer</strong> at
          <strong>PT Kereta Cepat Indonesia China (KCIC)</strong>. In this role,
          I am a key contributor to the HPIT team, where I'm responsible for
          modernizing internal systems and elevating user experiences. My daily
          work involves navigating the complexities of both mobile and web
          ecosystems, utilizing powerful frameworks such as
          <strong>React, Vue, Next.js, and Nuxt.js</strong> to build robust,
          scalable solutions.
        </p>
        <p class="mb-8">
          Beyond just writing code, I am committed to the principles of
          <strong>Clean Code</strong> and <strong>SOLID</strong> design,
          ensuring that every application I build is not only functional but
          also maintainable and efficient. I thrive on solving technical
          challenges—whether it's optimizing an API integration or implementing
          a complex UI transition—and I'm always looking for ways to bridge the
          gap between advanced data science and practical, user-centric
          applications.
        </p>
        <div class="skills-grid">
          <div class="skill-item">
            <span class="skill-icon">📱</span>
            <span>Mobile Development (Kotlin/Java)</span>
          </div>
          <div class="skill-item">
            <span class="skill-icon">🌐</span>
            <span>Web Development (Nuxt/Vue/React/Next)</span>
          </div>
          <div class="skill-item">
            <span class="skill-icon">📊</span>
            <span>Data Science & Image Recognition</span>
          </div>
        </div>
      </div>
      <div class="about-visual">
        <div class="visual-box">
          <img
            src="/images/my.jpeg"
            alt="Hilmi Ali Salsabila"
            class="profile-img"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-section {
  margin: 4rem 2rem;
  border-radius: 2rem;
  padding: 6rem 0;
}

.about-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 4rem;
  align-items: center;
}

.text-left {
  text-align: left;
}
.mb-4 {
  margin-bottom: 1rem;
}
.mb-8 {
  margin-bottom: 2rem;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.skill-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.03);
  padding: 1rem;
  border-radius: 1rem;
  border: 1px solid var(--glass-border);
}

.skill-icon {
  font-size: 1.5rem;
}

.about-visual {
  height: 400px;
  position: relative;
}

.visual-box {
  width: 100%;
  height: 100%;
  background: linear-gradient(
    135deg,
    var(--accent-primary),
    var(--accent-secondary)
  );
  border-radius: 2rem;
  opacity: 1; /* Increased from 0.2 to show the image */
  position: relative;
  overflow: hidden; /* Ensure image stays within borders */
}

.profile-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.visual-box:hover .profile-img {
  transform: scale(1.05);
}

.visual-box::after {
  content: "";
  position: absolute;
  top: 2rem;
  left: 2rem;
  right: -2rem;
  bottom: -2rem;
  border: 2px solid var(--accent-primary);
  border-radius: 2rem;
  z-index: -1;
}

@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
  }
}
</style>
