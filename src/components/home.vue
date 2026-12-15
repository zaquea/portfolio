<script setup>
import { motion, useReducedMotion, useScroll, useSpring } from "motion-v";
import HeroSection from "./sections/HeroSection.vue";
import AboutSection from "./sections/AboutSection.vue";
import TechStackSection from "./sections/TechStackSection.vue";
import ProjectsSection from "./sections/ProjectsSection.vue";
import CertificatesSection from "./sections/CertificatesSection.vue";
import FooterSection from "./sections/FooterSection.vue";

const prefersReducedMotion = useReducedMotion();
const { scrollYProgress } = useScroll();
const pageProgress = useSpring(scrollYProgress, {
  stiffness: 120,
  damping: 30,
  restDelta: 0.001,
});
</script>

<template>
  <motion.div
    v-if="!prefersReducedMotion"
    class="page-scroll-progress"
    aria-hidden="true"
    :style="{ scaleX: pageProgress }"
  />
  <main id="main-content">
    <HeroSection />
    <AboutSection />
    <TechStackSection />
    <ProjectsSection />
    <CertificatesSection />
  </main>
  <FooterSection />
</template>

<style scoped>
.page-scroll-progress {
  position: fixed;
  z-index: 20;
  top: 0;
  right: 0;
  left: 0;
  height: 3px;
  background: var(--accent);
  pointer-events: none;
  transform-origin: left center;
}
</style>
