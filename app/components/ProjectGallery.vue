<script setup>
const projects = [
  {
    id: 1,
    title: "KCIC Internal Systems",
    description:
      "Assisting the HPIT team in developing and improving application UI/UX using Next.js, Bun and API integration.",
    image: "/images/whoosh.jpg",
    tags: ["Nuxt", "Vue", "API Integration", "UI/UX", "Next.js", "Bun"],
  },
  {
    id: 2,
    title: "PRIME Web Platform",
    description:
      "A comprehensive cake ordering and delivery system with multi-role access (Admin, Seller, Courier, Customer).",
    image:
      "https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&q=80&w=1200",
    tags: ["Next.js", "Tailwind", "TypeScript"],
  },
  {
    id: 3,
    title: "AquaCulture Mate",
    description:
      "Android application for fish farming education with image recognition for species and disease detection.",
    image: "/images/aqua.jpg",
    tags: ["Kotlin", "Android SDK", "Machine Learning"],
  },
  {
    id: 4,
    title: "Fish Disease Detection",
    description:
      "Deep learning research for classifying tilapia diseases using transfer learning (InceptionV3).",
    image: "/images/Disease.jpg",
    tags: ["Python", "Deep Learning", "CNN"],
  },
  {
    id: 5,
    title: "PresensiPro",
    description:
      "Mobile application for practical and efficient attendance management.",
    image:
      "https://images.unsplash.com/photo-1484480974693-6ca0a78fb36b?auto=format&fit=crop&q=80&w=1200",
    tags: ["Android", "Flutter", "Firebase", "Rest API", "Dart"],
  },
];
</script>

<template>
  <section id="projects" class="projects-section">
    <div class="container">
      <h2 class="gradient-text">Featured Projects</h2>
      <div class="projects-grid">
        <div
          v-for="project in projects"
          :key="project.id"
          class="project-card glass glass-glow"
        >
          <div class="project-image">
            <div class="image-overlay"></div>
            <img :src="project.image" :alt="project.title" />
          </div>
          <div class="project-info">
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
            <div class="project-tags">
              <span v-for="tag in project.tags" :key="tag" class="tag">{{
                tag
              }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.project-card {
  border-radius: 1.5rem;
  overflow: hidden;
  transition:
    transform 0.4s ease,
    box-shadow 0.4s ease;
}

.project-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.2);
}

.projects-section {
  padding-top: 4rem; /* Reduced from default 8rem */
}

.projects-section h2 {
  margin-top: 0;
  margin-bottom: 3rem;
}

.project-image {
  height: 220px;
  overflow: hidden;
  position: relative;
  background: #1e293b;
}
.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(to bottom, transparent, rgba(15, 23, 42, 0.4));
  z-index: 1;
}

.project-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
  image-rendering: -webkit-optimize-contrast;
}

.project-card:hover .project-image img {
  transform: scale(1.1);
}

.project-info {
  padding: 1.5rem;
}

.project-info h3 {
  margin-bottom: 0.75rem;
}

.project-info p {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-bottom: 1.25rem;
}

.project-tags {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.tag {
  background: rgba(16, 185, 129, 0.1);
  color: var(--accent-primary);
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.8rem;
  font-weight: 500;
}
</style>
