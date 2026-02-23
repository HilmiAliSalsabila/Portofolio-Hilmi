<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <div class="contact-card glass">
        <h2 class="gradient-text">Get In Touch</h2>
        <p class="contact-intro">
          I'm always open to new opportunities and collaborations. Whether you
          have a question or just want to say hi, I'll try my best to get back
          to you!
        </p>
        <div class="contact-links">
          <a href="mailto:alihilmi93@gmail.com" class="contact-item">
            <span class="icon">✉️</span>
            <span>Email</span>
          </a>
          <a
            href="https://www.linkedin.com/in/hilmialisalsabila/"
            target="_blank"
            class="contact-item"
          >
            <span class="icon">💼</span>
            <span>LinkedIn</span>
          </a>
          <a
            href="https://github.com/HilmiAliSalsabila"
            target="_blank"
            class="contact-item"
          >
            <span class="icon">🐙</span>
            <span>GitHub</span>
          </a>
          <a
            href="https://www.instagram.com/hilmialisalsabila/"
            target="_blank"
            class="contact-item"
          >
            <span class="icon">📸</span>
            <span>Instagram</span>
          </a>
        </div>
        <div class="footer-note">
          <p>© 2026 Hilmi Ali Salsabila</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact-section {
  padding-bottom: 8rem; /* Extra padding at bottom */
}

.contact-card {
  max-width: 800px;
  margin: 0 auto;
  padding: 4rem;
  border-radius: 2.5rem;
  text-align: center;
}

.contact-intro {
  color: var(--text-muted);
  font-size: 1.1rem;
  margin-bottom: 3rem;
  max-width: 500px;
  margin-left: auto;
  margin-right: auto;
}

.contact-links {
  display: flex;
  justify-content: center;
  gap: 3rem;
  margin-bottom: 4rem;
}

.contact-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  color: var(--text-main);
  font-weight: 500;
}

.contact-item .icon {
  font-size: 2rem;
  margin-bottom: 0.25rem;
}

.contact-item:hover {
  color: var(--accent-primary);
  transform: translateY(-5px);
}

.footer-note {
  margin-top: 4rem;
  padding-top: 2rem;
  border-top: 1px solid var(--glass-border);
  color: var(--text-muted);
  font-size: 0.9rem;
}

@media (max-width: 640px) {
  .contact-links {
    flex-direction: column;
    gap: 2rem;
  }
}
</style>
