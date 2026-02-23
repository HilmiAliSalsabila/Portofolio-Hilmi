<script setup>
const experiences = [
  {
    company: "PT Kereta Cepat Indonesia China (KCIC)",
    role: "Fullstack & Mobile Application Developer",
    period: "January 2024 - Present",
    description:
      "Developing and optimizing internal management systems. Focusing on UI/UX improvements, API integrations, and robust mobile solutions using Nuxt, Vue, and Next.js.",
    technologies: ["Nuxt.js", "Vue.js", "Next.js", "React", "Mobile Dev"],
  },
  {
    company: "Sabit",
    role: "Front-End Web Developer Intern",
    period: "March 2025 - July 2025",
    description:
      "Developed the PRIME platform, a cake ordering and delivery system with multi-role access controls.",
    technologies: ["Next.js", "Tailwind CSS", "TypeScript"],
  },
  {
    company: "Bangkit Academy",
    role: "Mobile Development Cohort",
    period: "February 2024 - June 2024",
    description:
      "Learned advanced Android development and collaborated on the AquaCulture Mate capstone project.",
    technologies: ["Android SDK", "Kotlin", "Machine Learning"],
  },
];
</script>

<template>
  <section id="experience" class="experience-section">
    <div class="container">
      <h2 class="gradient-text reveal">Work Experience</h2>
      <div class="timeline">
        <div
          v-for="(exp, index) in experiences"
          :key="index"
          class="timeline-item reveal"
          :style="{ transitionDelay: `${index * 0.1}s` }"
        >
          <div class="timeline-dot"></div>
          <div class="timeline-content glass glass-glow">
            <span class="period">{{ exp.period }}</span>
            <h3>{{ exp.role }}</h3>
            <h4>{{ exp.company }}</h4>
            <p>{{ exp.description }}</p>
            <div class="exp-tags">
              <span
                v-for="tech in exp.technologies"
                :key="tech"
                class="exp-tag"
              >
                {{ tech }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.timeline {
  position: relative;
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem 0;
}

.timeline::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0;
  width: 2px;
  height: 100%;
  background: linear-gradient(
    to bottom,
    var(--accent-primary),
    var(--accent-secondary)
  );
  opacity: 0.3;
}

.timeline-item {
  position: relative;
  padding-left: 3rem;
  margin-bottom: 3rem;
}

.timeline-dot {
  position: absolute;
  left: -6px;
  top: 0.5rem;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: var(--accent-primary);
  box-shadow: 0 0 10px var(--accent-primary);
  z-index: 1;
}

.timeline-content {
  padding: 2rem;
  border-radius: 1.5rem;
}

.period {
  display: block;
  font-size: 0.9rem;
  color: var(--accent-primary);
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.timeline-content h3 {
  font-size: 1.5rem;
  margin-bottom: 0.25rem;
}

.timeline-content h4 {
  font-size: 1.1rem;
  color: var(--text-muted);
  margin-bottom: 1rem;
}

.exp-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 1.5rem;
}

.exp-tag {
  font-size: 0.75rem;
  background: rgba(255, 255, 255, 0.05);
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  border: 1px solid var(--glass-border);
  color: var(--text-muted);
}

@media (max-width: 640px) {
  .timeline-item {
    padding-left: 2rem;
  }
}
</style>
