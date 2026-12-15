<template>
  <section ref="sectionRef" id="about">
    <motion.div
      class="about-heading-row"
      :style="{ x: prefersReducedMotion ? 0 : headingX }"
      :variants="headingVariants"
      :initial="initialVariant"
      :whileInView="prefersReducedMotion ? false : 'visible'"
      :inViewOptions="{ once: true, amount: 0.2 }"
    >
      <h2 class="about-h">tech stack</h2>
      <div class="more">
        <a id="learn-more" href="#works">Learn More</a>
        <a
          class="learn-more-arrow"
          href="#works"
          aria-label="Ver projetos"
        >
          <i
            class="fa-solid fa-circle-arrow-right"
            id="learn-right"
            aria-hidden="true"
          ></i>
        </a>
      </div>
    </motion.div>
    <motion.p
      class="about-p"
      :style="{ x: prefersReducedMotion ? 0 : copyX }"
      :variants="copyVariants"
      :initial="initialVariant"
      :whileInView="prefersReducedMotion ? false : 'visible'"
      :inViewOptions="{ once: true, amount: 0.2 }"
    >
      To me, technology is all about finding the best way <br />
      to solve real problems and create great user experiences. <br />
      Over the years, I’ve built a toolkit of tools and frameworks <br />
      I trust to bring ideas to life smoothly and efficiently. <br />
      Here’s what I work with most often:
    </motion.p>
    <motion.div
      class="tech-gallery"
      :variants="galleryVariants"
      :initial="initialVariant"
      :whileInView="prefersReducedMotion ? false : 'visible'"
      :inViewOptions="{ once: true, amount: 0.2 }"
    >
      <button
        class="about-btn-1"
        aria-label="Imagem anterior"
        @click="prevImage"
      >
        <i
          class="fa-solid fa-circle-arrow-left"
          id="tech-left"
          aria-hidden="true"
        ></i>
      </button>

      <motion.div
        class="tech-image-stage"
        :style="{
          y: prefersReducedMotion ? 0 : galleryY,
          scale: prefersReducedMotion ? 1 : galleryScale,
        }"
      >
        <Transition name="fade">
          <img
            class="about-images"
            id="about-img"
            :src="images[selectedIndex]"
            :key="selectedIndex"
            alt="Ilustração da stack tecnológica"
          />
        </Transition>
      </motion.div>

      <button
        class="about-btn-2"
        aria-label="Próxima imagem"
        @click="nextImage"
      >
        <i
          class="fa-solid fa-circle-arrow-right"
          id="tech-right"
          aria-hidden="true"
        ></i>
      </button>
    </motion.div>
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
import img1 from "../../assets/1-removebg-preview.png";
import img2 from "../../assets/2-removebg-preview.png";
import img3 from "../../assets/3-removebg-preview.png";
import img4 from "../../assets/4-removebg-preview.png";
import img5 from "../../assets/5-removebg-preview.png";
import img6 from "../../assets/6-removebg-preview.png";
import img7 from "../../assets/7-removebg-preview.png";
import img8 from "../../assets/8-removebg-preview.png";
import img9 from "../../assets/9-removebg-preview.png";
import img10 from "../../assets/10-removebg-preview.png";

const images = [img1, img2, img3, img4, img5, img6, img7, img8, img9, img10];
const selectedIndex = ref(0);
const sectionRef = ref(null);
const prefersReducedMotion = useReducedMotion();
const initialVariant = computed(() =>
  prefersReducedMotion.value ? "visible" : "hidden",
);

const { scrollYProgress } = useScroll({
  target: sectionRef,
  offset: ["start end", "end start"],
});
const easedProgress = useSpring(scrollYProgress, {
  stiffness: 78,
  damping: 25,
  restDelta: 0.001,
});
const headingX = useTransform(easedProgress, [0, 1], [-22, 22]);
const copyX = useTransform(easedProgress, [0, 1], [20, -20]);
const galleryY = useTransform(easedProgress, [0, 1], [44, -44]);
const galleryScale = useTransform(easedProgress, [0, 0.5, 1], [0.94, 1, 0.96]);

const headingVariants = {
  hidden: { opacity: 0, y: 24, clipPath: "inset(0 0 0 16%)" },
  visible: {
    opacity: 1,
    y: 0,
    clipPath: "inset(0 0 0 0%)",
    transition: { duration: 0.7, ease: [0.22, 0.61, 0.36, 1] },
  },
};

const copyVariants = {
  hidden: { opacity: 0, y: 18 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.62, ease: "easeOut", delay: 0.08 },
  },
};

const galleryVariants = {
  hidden: { opacity: 0, clipPath: "inset(8% 0 8% round 48%)" },
  visible: {
    opacity: 1,
    clipPath: "inset(0% 0 0% round 0%)",
    transition: { duration: 0.85, ease: [0.22, 0.61, 0.36, 1] },
  },
};

function nextImage() {
  selectedIndex.value++;

  if (selectedIndex.value >= images.length) {
    selectedIndex.value = 0;
  }
}

function prevImage() {
  selectedIndex.value--;

  if (selectedIndex.value < 0) {
    selectedIndex.value = images.length - 1;
  }
}
</script>

<style scoped>
#about {
  width: 100%;
  min-height: 100vh;
  min-height: 100svh;
  box-sizing: border-box;
  background-color: var(--bg);
  display: flex;
  flex-direction: column;
  gap: 32px;
  margin-top: 28px;
  padding: 42px 8% 56px;
}

.about-heading-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.about-h {
  margin: 0;
  color: var(--accent);
  font-size: clamp(58px, 10vw, 132px);
}

.more {
  display: flex;
  align-items: center;
  flex-shrink: 0;
  gap: 12px;
}

#learn-more {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 5px 40px;
  border: 1px solid transparent;
  font-size: 18px;
  background-color: var(--accent);
  color: var(--bg);
  border-radius: 50px;
  cursor: pointer;
  font-family: var(--sans);
  text-decoration: none;
  transition:
    background-color 180ms ease,
    border-color 180ms ease,
    color 180ms ease,
    transform 180ms ease;
}

#learn-more:hover,
#learn-more:focus-visible {
  transform: translateY(-2px);
  border-color: var(--accent);
  background-color: transparent;
  color: var(--accent);
}

#learn-more:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}

#learn-right {
  display: inline-block;
  flex: 0 0 auto;
  font-size: 40px;
  color: var(--accent);
  cursor: pointer;
  transform: rotate(-45deg);
  transition: translate 180ms ease, scale 180ms ease;
}

.learn-more-arrow {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: var(--accent);
  text-decoration: none;
}

.learn-more-arrow:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
  border-radius: 50%;
}

#learn-right:hover,
.learn-more-arrow:focus-visible #learn-right {
  translate: 3px -3px;
  scale: 1.06;
}

.about-p {
  color: var(--accent);
  width: min(100%, 700px);
  margin: 0 0 0 auto;
  text-align: right;
  font-size: 20px;
}

.tech-gallery {
  display: grid;
  flex: 1;
  grid-template-columns: minmax(56px, 1fr) minmax(0, 400px) minmax(56px, 1fr);
  align-items: center;
  gap: 20px;
  width: min(100%, 900px);
  margin: 0 auto;
}

.about-images {
  display: block;
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.tech-image-stage {
  position: relative;
  grid-column: 2;
  width: 100%;
  aspect-ratio: 1;
}

.about-btn-1,
.about-btn-2 {
  display: grid;
  width: 56px;
  height: 56px;
  place-items: center;
  background-color: transparent;
  cursor: pointer;
  font-family: var(--sans);
  outline: none;
  border: none;
  color: var(--accent);
}

.about-btn-1:focus-visible,
.about-btn-2:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 3px;
  border-radius: 50%;
}

#tech-left,
#tech-right {
  font-size: 50px;
}

.about-btn-1 {
  grid-column: 1;
}

.about-btn-2 {
  grid-column: 3;
}

.fade-enter-from {
  opacity: 0;
}

.fade-enter-active {
  transition: opacity 0.35s ease;
}

.fade-enter-to {
  opacity: 1;
}

.fade-leave-from {
  opacity: 1;
}

.fade-leave-active {
  transition: opacity 0.35s ease;
}

.fade-leave-to {
  opacity: 0;
}

@media (max-width: 640px) {
  #about {
        gap: 24px;
        padding: 32px 7% 44px;
  }
  .about-heading-row {
        align-items: flex-start;
        flex-direction: column;
        gap: 12px;
  }
  .about-p br {
        display: none;
  }
  .about-p {
        font-size: 17px;
  }
  .tech-gallery {
        grid-template-columns: 44px minmax(0, 1fr) 44px;
        gap: 12px;
  }
  .tech-image-stage {
        max-width: 320px;
  }
}

@media (max-width: 760px) {
  .about-p br {
        display: none;
  }
  #about {
        padding-right: 7%;
        padding-left: 7%;
  }
  .about-heading-row {
        align-items: flex-start;
        flex-direction: column;
        gap: 12px;
  }
  .about-p {
        font-size: 18px;
  }
}

@media (max-width: 390px) {
  .tech-gallery {
        grid-template-columns: 44px minmax(0, 1fr) 44px;
  }
  #tech-left,
  #tech-right {
        font-size: 38px;
  }
}

@media (max-width: 760px) {
  #about {
        padding-bottom: 24px;
  }
  .about-heading-row {
        gap: 18px;
  }
  .about-p {
        margin-top: 8px;
  }
  .tech-gallery {
        grid-template-columns: 44px minmax(0, 1fr) 44px;
        gap: 12px;
  }
  .about-btn-1,
  .about-btn-2 {
        width: 44px;
        height: 44px;
  }
  #tech-left,
  #tech-right {
        font-size: 38px;
  }
}

@media (min-width: 761px) and (max-width: 1440px) and (any-pointer: coarse) {
  #about {
        min-height: auto;
        padding-bottom: 32px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .fade-enter-active,
  .fade-leave-active {
    transition: none;
  }

  #learn-more,
  #learn-right {
    transition: none;
  }

  #learn-right:hover,
  .learn-more-arrow:focus-visible #learn-right {
    translate: none;
    scale: 1;
  }
}
</style>
