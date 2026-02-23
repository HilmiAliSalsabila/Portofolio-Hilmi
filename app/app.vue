<script setup>
import { onMounted } from "vue";

useHead({
  title: "Hilmi Ali Salsabila | Mobile & Web Developer",
  meta: [
    {
      name: "description",
      content:
        "Portfolio of Hilmi Ali Salsabila, a Fullstack & Mobile Application Developer at KCIC specializing in Android, Nuxt, and Vue.",
    },
  ],
});

onMounted(() => {
  const observerOptions = {
    threshold: 0.1,
  };

  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add("active");
      }
    });
  }, observerOptions);

  document.querySelectorAll(".reveal").forEach((el) => observer.observe(el));
});
</script>

<template>
  <div class="app-container">
    <div class="bg-mesh"></div>
    <div class="blob" style="top: 10%; left: -5%"></div>
    <div
      class="blob"
      style="top: 60%; right: -5%; width: 400px; height: 400px"
    ></div>

    <AppHeader />
    <main>
      <HeroSection class="reveal" />
      <ExperienceTimeline class="reveal" />
      <ProjectGallery class="reveal" />
      <AboutBio class="reveal" />
      <ContactInfo class="reveal" />
    </main>
  </div>
</template>

<style>
@import "@/assets/css/main.css";

.app-container {
  position: relative;
  min-height: 100vh;
}

/* Custom selection color */
::selection {
  background: var(--accent-primary);
  color: white;
}
</style>
