<template>
  <section
    ref="projectsRef"
    id="works"
    :class="{ 'is-static': isStatic }"
    :style="sectionStyle"
  >
    <div class="works-stage">
      <div class="works-intro">
        <motion.h2
          class="works-h"
          :variants="headingVariants"
          :initial="initialVariant"
          :whileInView="prefersReducedMotion ? false : 'visible'"
          :inViewOptions="{ once: true, amount: 0.25 }"
        >projects</motion.h2>
        <motion.p
          class="works-hero-p"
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
      </div>
      <div
        ref="projectsViewportRef"
        class="projects-viewport"
        @focusin="revealFocusedProject"
      >
        <motion.div
          ref="projectsTrackRef"
          class="projects-summary"
          role="list"
          aria-label="Selected projects"
          :style="{ x: isStatic ? 0 : horizontalX }"
        >
          <motion.div
            class="project-item"
            role="listitem"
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
            role="listitem"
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
            role="listitem"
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
                A hands-on Linux and Bash project focused on checking server
                status and applying practical system-administration concepts.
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
        </motion.div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from "vue";
import { motion, useReducedMotion, useScroll, useTransform } from "motion-v";

const projectsRef = ref(null);
const projectsViewportRef = ref(null);
const projectsTrackRef = ref(null);
const prefersReducedMotion = useReducedMotion();
const isCompact = ref(false);
const viewportHeight = ref(0);
const scrollDistance = ref(0);
const isStatic = computed(
  () => prefersReducedMotion.value || isCompact.value,
);
const initialVariant = computed(() =>
  prefersReducedMotion.value ? "visible" : "hidden",
);
const sectionStyle = computed(() => ({
  "--viewport-height": viewportHeight.value
    ? `${viewportHeight.value}px`
    : "100svh",
  "--scroll-distance": `${isStatic.value ? 0 : scrollDistance.value}px`,
}));

const { scrollYProgress } = useScroll({
  target: projectsRef,
  offset: ["start start", "end end"],
});
const horizontalX = useTransform(
  scrollYProgress,
  (progress) => -progress * scrollDistance.value,
);

let resizeObserver;

function measureHorizontalTrack() {
  if (typeof window === "undefined") return;

  isCompact.value = window.matchMedia("(max-width: 760px)").matches;
  viewportHeight.value = window.innerHeight;

  const viewport = projectsViewportRef.value;
  const track = projectsTrackRef.value?.$el ?? projectsTrackRef.value;

  if (isStatic.value || !viewport || !track) {
    scrollDistance.value = 0;
    return;
  }

  scrollDistance.value = Math.max(0, track.scrollWidth - viewport.clientWidth);
}

function revealFocusedProject(event) {
  if (isStatic.value || !event.target.matches(":focus-visible")) return;

  const viewport = projectsViewportRef.value;
  const project = event.target.closest(".project-item");
  if (!viewport || !project) return;
  viewport.scrollLeft = 0;

  const viewportRect = viewport.getBoundingClientRect();
  const projectRect = project.getBoundingClientRect();
  if (
    projectRect.left >= viewportRect.left &&
    projectRect.right <= viewportRect.right
  ) {
    return;
  }

  const targetX = Math.max(
    0,
    Math.min(
      scrollDistance.value,
      project.offsetLeft + project.offsetWidth / 2 - viewport.clientWidth / 2,
    ),
  );
  const sectionTop = projectsRef.value.getBoundingClientRect().top + window.scrollY;

  window.scrollTo({
    top: sectionTop + targetX,
    behavior: prefersReducedMotion.value ? "auto" : "smooth",
  });
}

onMounted(() => {
  measureHorizontalTrack();
  window.addEventListener("resize", measureHorizontalTrack, { passive: true });

  if (typeof ResizeObserver !== "undefined") {
    resizeObserver = new ResizeObserver(measureHorizontalTrack);
    if (projectsViewportRef.value) {
      resizeObserver.observe(projectsViewportRef.value);
    }
    const track = projectsTrackRef.value?.$el ?? projectsTrackRef.value;
    if (track) resizeObserver.observe(track);
  }
});

watch(prefersReducedMotion, measureHorizontalTrack);

onBeforeUnmount(() => {
  window.removeEventListener("resize", measureHorizontalTrack);
  resizeObserver?.disconnect();
});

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
  height: calc(var(--viewport-height, 100svh) + var(--scroll-distance, 0px));
  box-sizing: border-box;
  background-color: var(--bg);
  margin-top: 28px;
  padding: 0;
}

#works.is-static {
  height: auto;
  min-height: 100svh;
}

.works-stage {
  position: sticky;
  top: 0;
  display: flex;
  height: var(--viewport-height, 100svh);
  box-sizing: border-box;
  flex-direction: column;
  padding: clamp(26px, 4.5vh, 46px) 8% clamp(26px, 4vh, 42px);
}

#works.is-static .works-stage {
  position: relative;
  height: auto;
  min-height: 100svh;
  padding: 64px 8% 72px;
}

.works-intro {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 0.95fr);
  align-items: end;
  column-gap: clamp(20px, 3vw, 44px);
  row-gap: 12px;
  margin-bottom: clamp(16px, 2.5vh, 26px);
}

.works-h {
  grid-column: 1;
  grid-row: 1;
  margin: 0;
  color: var(--accent);
  font-size: clamp(64px, 9vw, 124px);
  line-height: 0.95;
  text-align: left;
}

.works-hero-p {
  grid-column: 2;
  grid-row: 1;
  width: min(100%, 620px);
  margin: 0 0 3px;
  text-align: left;
  font-size: clamp(15px, 1.35vw, 19px);
  line-height: 1.45;
  color: var(--accent);
}

.view-all {
  grid-column: 1 / -1;
  grid-row: 2;
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 0;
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
  align-items: center;
  gap: clamp(18px, 2.8vw, 40px);
  width: max-content;
  height: 100%;
  will-change: transform;
}

.projects-viewport {
  position: relative;
  width: 100%;
  min-height: 0;
  flex: 1;
  overflow: clip;
}

#works.is-static .projects-viewport {
  flex: none;
  height: auto;
  overflow: visible;
}

#works.is-static .projects-summary {
  flex-direction: column;
  gap: 0;
  width: 100%;
  height: auto;
  transform: none !important;
  will-change: auto;
}

#works.is-static .project-item {
  flex: none;
  width: 100%;
  height: auto;
  min-height: 0;
  grid-template-columns: 90px minmax(0, 1fr) 110px;
  padding: 32px 16px;
  border-radius: 24px;
}

.project-item {
  display: grid;
  flex: 0 0 min(78vw, 1000px);
  height: min(50svh, 490px);
  min-height: 300px;
  box-sizing: border-box;
  grid-template-columns: 90px minmax(0, 1fr) 110px;
  align-items: center;
  gap: clamp(18px, 3vw, 40px);
  padding: clamp(28px, 4vw, 56px);
  border: 1px solid rgba(220, 255, 150, 0.35);
  border-radius: 32px;
  background: rgba(98, 105, 237, 0.055);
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
  font-size: clamp(22px, 2.8vw, 38px);
  line-height: 1.12;
  text-align: left;
}

.project-info p {
  color: var(--accent);
  text-align: left;
  max-width: 48ch;
  margin: 0;
  font-size: clamp(14px, 1.2vw, 18px);
  line-height: 1.55;
}

.project-btn {
  width: 110px;
  min-height: 42px;
  border: 1px solid rgba(220, 255, 150, 0.5);
  border-radius: 999px;
  background: transparent;
  color: var(--accent);
  font-size: 14px;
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
  border: 1px solid transparent;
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

@media (max-width: 760px) {
  .works-hero-p br {
    display: none;
  }
  #works { height: auto; }
  .works-stage {
    position: relative;
    height: auto;
    min-height: 0;
    padding: 48px 7%;
  }
  .works-intro { display: block; margin-bottom: 24px; }
  .works-h {
    font-size: clamp(58px, 12vw, 86px);
    text-align: right;
  }
  .works-hero-p {
    width: 100%;
    margin: 20px 0 24px;
    font-size: 18px;
    text-align: right;
  }
  .view-all { margin-bottom: 24px; }
  .projects-viewport {
    flex: none;
    height: auto;
    overflow: visible;
  }
  .projects-summary {
    display: flex;
    flex-direction: column;
    align-items: stretch;
    gap: 0;
    width: 100%;
    height: auto;
    transform: none !important;
  }
  .project-item {
    flex: none;
    width: 100%;
    height: auto;
    min-height: 0;
    grid-template-columns: 55px minmax(0, 1fr);
    gap: 14px;
    padding: 24px 8px;
    border: 0;
    border-top: 1px solid rgba(220, 255, 150, 0.35);
    border-radius: 0;
    background: transparent;
  }
  #works.is-static .project-item {
    grid-template-columns: 55px minmax(0, 1fr);
    padding: 24px 8px;
    border-radius: 0;
  }
  .project-item:last-child {
    border-bottom: 1px solid rgba(220, 255, 150, 0.35);
  }
  .project-item.featured {
    padding: 24px 8px;
    border: 0;
    border-radius: 16px;
  }
  #works.is-static .project-item.featured {
    padding: 24px 8px;
    border-radius: 16px;
  }
  .project-info h3 { font-size: 16px; }
  .project-info p { font-size: 13px; }
  .project-btn {
    grid-column: 2;
    width: 90px;
    min-height: 36px;
  }
}

@media (max-width: 390px) {
  .project-item {
    grid-template-columns: 46px minmax(0, 1fr);
    gap: 10px;
    padding-right: 0;
    padding-left: 0;
  }
  #works.is-static .project-item {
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
