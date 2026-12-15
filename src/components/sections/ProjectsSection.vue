<template>
  <section ref="projectsRef" id="works">
    <motion.h2
      class="works-h"
      :style="{ x: prefersReducedMotion ? 0 : headingX }"
      :variants="headingVariants"
      :initial="initialVariant"
      :whileInView="prefersReducedMotion ? false : 'visible'"
      :inViewOptions="{ once: true, amount: 0.25 }"
    >projects</motion.h2>
    <motion.p
      class="works-hero-p"
      :style="{ x: prefersReducedMotion ? 0 : introX }"
      :variants="introVariants"
      :initial="initialVariant"
      :whileInView="prefersReducedMotion ? false : 'visible'"
      :inViewOptions="{ once: true, amount: 0.25 }"
    >
      Some of the things I've built while learning, experimenting, and <br />
      putting my ideas into practice. Each project has taught <br />
      me something new and helped me become a better developer.
    </motion.p>
    <motion.div
      class="view-all"
      :variants="ctaVariants"
      :initial="initialVariant"
      :whileInView="prefersReducedMotion ? false : 'visible'"
      :inViewOptions="{ once: true, amount: 0.3 }"
    >
      <button
        id="view-more"
        type="button"
        @click="openLink('https://github.com/zaquea?tab=repositories')"
      >
        View All
      </button>
      <a
        href="https://github.com/zaquea?tab=repositories"
        target="_blank"
        rel="noopener noreferrer"
        aria-label="Ver todos os projetos no GitHub"
      >
        <i
          class="fa-solid fa-circle-arrow-right fa-rotate-by"
          id="works-right"
          style="color: #6269ed; --fa-rotate-angle: -40deg"
          aria-hidden="true"
        ></i>
      </a>
    </motion.div>
    <div class="projects-summary">
      <motion.div
        class="project-item"
        :style="{ x: prefersReducedMotion ? 0 : rowOffsets[0] }"
        :variants="projectVariants"
        :custom="0"
        :initial="initialVariant"
        :whileInView="prefersReducedMotion ? false : 'visible'"
        :inViewOptions="{ once: true, amount: 0.14 }"
      >
        <span class="project-year">2026</span>

        <div class="project-info">
          <h3>My first project: Bible</h3>
          <p>
            A Bible-centered web project that gave me hands-on front-end
            experience and helped turn an idea into a usable digital product.
          </p>
        </div>

        <button
          class="project-btn"
          type="button"
          @click="openLink('https://github.com/zaquea/Bible')"
        >
          Discover
        </button>
      </motion.div>

      <motion.div
        class="project-item featured"
        :style="{ x: prefersReducedMotion ? 0 : rowOffsets[1] }"
        :variants="projectVariants"
        :custom="1"
        :initial="initialVariant"
        :whileInView="prefersReducedMotion ? false : 'visible'"
        :inViewOptions="{ once: true, amount: 0.14 }"
      >
        <span class="project-year">2026</span>

        <div class="project-info">
          <h3>This portfolio</h3>
          <p>
            My portfolio brings together selected work and the skills I’m
            developing in Linux system administration, cloud security, and
            front-end development.
          </p>
        </div>

        <button
          class="project-btn"
          type="button"
          @click="openLink('https://github.com/zaquea/portfolio')"
        >
          Discover
        </button>
      </motion.div>

      <motion.div
        class="project-item"
        :style="{ x: prefersReducedMotion ? 0 : rowOffsets[2] }"
        :variants="projectVariants"
        :custom="2"
        :initial="initialVariant"
        :whileInView="prefersReducedMotion ? false : 'visible'"
        :inViewOptions="{ once: true, amount: 0.14 }"
      >
        <span class="project-year">2026</span>

        <div class="project-info">
          <h3>Server status project</h3>
          <p>
            A hands-on Linux and Bash project focused on checking server status
            and applying practical system-administration concepts.
          </p>
        </div>

        <button
          class="project-btn"
          type="button"
          @click="openLink('https://github.com/zaquea/server_status')"
        >
          Discover
        </button>
      </motion.div>
    </div>
  </section>
</template>

<script setup>
import { computed, ref } from "vue";
import {
  motion,
  useReducedMotion,
  useScroll,
  useSpring,
  useTransform,
} from "motion-v";

const projectsRef = ref(null);
const prefersReducedMotion = useReducedMotion();
const initialVariant = computed(() =>
  prefersReducedMotion.value ? "visible" : "hidden",
);

const { scrollYProgress } = useScroll({
  target: projectsRef,
  offset: ["start end", "end start"],
});
const easedProgress = useSpring(scrollYProgress, {
  stiffness: 82,
  damping: 27,
  restDelta: 0.001,
});
const headingX = useTransform(easedProgress, [0, 1], [22, -22]);
const introX = useTransform(easedProgress, [0, 1], [-18, 18]);
const rowOffsets = [
  useSpring(useTransform(easedProgress, [0, 1], [-20, 20]), {
    stiffness: 75,
    damping: 24,
    restDelta: 0.001,
  }),
  useSpring(useTransform(easedProgress, [0, 1], [20, -20]), {
    stiffness: 75,
    damping: 24,
    restDelta: 0.001,
  }),
  useSpring(useTransform(easedProgress, [0, 1], [-16, 16]), {
    stiffness: 75,
    damping: 24,
    restDelta: 0.001,
  }),
];

const headingVariants = {
  hidden: { opacity: 0, y: 28, clipPath: "inset(0 18% 0 0)" },
  visible: {
    opacity: 1,
    y: 0,
    clipPath: "inset(0 0% 0 0)",
    transition: { duration: 0.72, ease: [0.22, 0.61, 0.36, 1] },
  },
};

const introVariants = {
  hidden: { opacity: 0, y: 18 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.64, ease: "easeOut", delay: 0.08 },
  },
};

const ctaVariants = {
  hidden: { opacity: 0, scale: 0.94 },
  visible: {
    opacity: 1,
    scale: 1,
    transition: { type: "spring", stiffness: 170, damping: 19 },
  },
};

const projectVariants = {
  hidden: (index) => ({
    opacity: 0,
    y: index === 1 ? 34 : 26,
    scale: index === 1 ? 0.97 : 0.99,
  }),
  visible: (index) => ({
    opacity: 1,
    y: 0,
    scale: 1,
    transition: {
      duration: 0.64,
      delay: index * 0.09,
      ease: [0.22, 0.61, 0.36, 1],
    },
  }),
};

function openLink(url) {
  window.open(url, "_blank", "noopener,noreferrer");
}
</script>

<style scoped>
#works {
  width: 100%;
  min-height: 100vh;
  min-height: 100svh;
  box-sizing: border-box;
  background-color: var(--bg);
  margin-top: 28px;
  padding: 64px 8% 72px;
}

.works-h {
  margin: 0 0 12px;
  color: var(--accent);
  font-size: clamp(64px, 12vw, 140px);
  text-align: right;
}

.works-hero-p {
  width: min(100%, 700px);
  margin: 0 0 30px auto;
  margin-top: 24px;
  text-align: right;
  font-size: 20px;
  color: var(--accent);
}

.view-all {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 0 0 28px;
}

#view-more {
  padding: 5px 40px;
  border: 1px solid transparent;
  font-size: 18px;
  background-color: var(--accent);
  color: var(--bg);
  border-radius: 50px;
  cursor: pointer;
  font-family: var(--sans);
  outline: none;
  transition:
    background-color 180ms ease,
    border-color 180ms ease,
    color 180ms ease,
    transform 180ms ease;
}

#view-more:hover,
#view-more:focus-visible {
  transform: translateY(-2px);
  border-color: var(--accent);
  background-color: transparent;
  color: var(--accent);
}

#view-more:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}

#works-right {
  font-size: 40px;
  cursor: pointer;
  transition: translate 180ms ease, scale 180ms ease;
}

#works-right:hover,
.view-all > a:focus-visible #works-right {
  translate: 3px -3px;
  scale: 1.06;
}

.view-all > a:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
  border-radius: 50%;
}

.projects-summary {
  display: flex;
  flex-direction: column;
  max-width: 1100px;
  width: 100%;
  margin: 0 auto;
}

.project-item {
  display: grid;
  grid-template-columns: 90px 1fr 110px;
  align-items: center;
  gap: 30px;
  padding: 32px 16px;
  border-top: 1px solid rgba(220, 255, 150, 0.35);
  transition: background-color 220ms ease;
}

.project-item:not(.featured):hover,
.project-item:not(.featured):focus-within {
  background-color: rgba(98, 105, 237, 0.08);
}

.project-item:last-child {
  border-bottom: 1px solid rgba(220, 255, 150, 0.35);
}

.project-year {
  color: var(--accent);
  font-family: var(--mono);
}

.project-info {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.project-info h3 {
  color: var(--accent);
  margin: 0;
  font-size: 16px;
  text-align: left;
}

.project-info p {
  color: var(--accent);
  text-align: left;
  max-width: 520px;
  margin: 0;
  font-size: 13px;
  line-height: 1.4;
}

.project-btn {
  width: 90px;
  height: 30px;
  border: 1px solid rgba(220, 255, 150, 0.5);
  border-radius: 999px;
  background: transparent;
  color: var(--accent);
  font-size: 12px;
  cursor: pointer;
  transition:
    background-color 180ms ease,
    border-color 180ms ease,
    color 180ms ease,
    transform 180ms ease;
}

.project-btn:hover,
.project-btn:focus-visible {
  transform: translateY(-2px);
  border-color: var(--accent);
}

.project-btn:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}

.project-item.featured .project-btn:hover,
.project-item.featured .project-btn:focus-visible {
  background: transparent;
  color: var(--bg);
  border: 1px solid var(--bg);
}

.project-item.featured {
  margin: 0;
  padding: 32px 16px;
  border: none;
  border-radius: 24px;
  background: var(--accent);
  color: var(--bg);
}

.project-item.featured .project-btn {
  background: var(--bg);
  color: var(--accent);
  border: none;
  outline: none;
}

.project-item.featured h3 {
  color: var(--bg);
}

.project-item.featured p {
  color: var(--bg);
}

.project-item.featured .project-year {
  color: var(--bg);
}

@media (max-width: 640px) {
  #works {
    padding: 48px 7%;
  }
  .works-hero-p br {
    display: none;
  }
  .project-item {
    grid-template-columns: 55px minmax(0, 1fr);
    gap: 14px;
    padding: 24px 8px;
  }
  .project-btn {
    grid-column: 2;
  }
}

@media (max-width: 760px) {
  .works-hero-p br {
    display: none;
  }
  #works {
    padding-right: 7%;
    padding-left: 7%;
  }
  .works-hero-p {
    font-size: 18px;
  }
}

@media (max-width: 390px) {
  .project-item {
    grid-template-columns: 46px minmax(0, 1fr);
    gap: 10px;
    padding-right: 0;
    padding-left: 0;
  }
  .project-info h3 {
    font-size: 15px;
  }
  .project-btn {
    width: 82px;
  }
}

@media (max-width: 760px) {
  #works {
    margin-top: 18px;
  }
}

@media (min-width: 761px) and (max-width: 1440px) and (any-pointer: coarse) {
  #works {
    margin-top: 24px;
  }
}

@media (prefers-reduced-motion: reduce) {
  #view-more,
  #works-right,
  .project-item,
  .project-btn {
    transition: none;
  }

  #works-right:hover,
  .view-all > a:focus-visible #works-right,
  .project-btn:hover,
  .project-btn:focus-visible {
    translate: none;
    transform: none;
    scale: 1;
  }
}
</style>
