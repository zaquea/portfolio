<template>
  <section
    ref="heroRef"
    class="accent"
    aria-labelledby="hero-title"
    @pointermove="handleCatPointerMove"
    @pointerleave="resetCatPointer"
  >
    <motion.div
      class="content"
      :variants="heroSequence"
      :initial="initialVariant"
      animate="visible"
    >
      <motion.h1
        id="hero-title"
        class="hero-title"
        :variants="titleVariants"
        :style="{ x: prefersReducedMotion ? 0 : titleX }"
      >
        ZAQUE<br class="mobile-break"> DEV
      </motion.h1>

      <motion.div
        class="cat-stage"
        :variants="catVariants"
        :style="{
          x: prefersReducedMotion ? 0 : catPointerX,
          y: prefersReducedMotion ? 0 : catPointerY,
        }"
      >
        <motion.img
          class="cat-top"
          :src="catImage"
          alt="A cat jumping"
          :style="{
            y: prefersReducedMotion ? 0 : catY,
            scale: prefersReducedMotion ? 1 : catScale,
          }"
        />
      </motion.div>

      <div class="text-container">
        <motion.div
          class="copy-side left-copy"
          :variants="copyVariants"
          :style="{ x: prefersReducedMotion ? 0 : leftCopyX }"
        >
          <p class="left-text">
            Hi, I'm Zaque.<br />
            Linux System Administrator
          </p>
        </motion.div>

        <motion.div
          class="copy-side right-copy"
          :variants="copyVariants"
          :style="{ x: prefersReducedMotion ? 0 : rightCopyX }"
        >
          <p class="right-text">
            Focused on cloud security,<br />
            with front-end development as<br />
            a complementary skill.
          </p>
        </motion.div>
      </div>

      <motion.nav
        class="social-links"
        aria-label="Redes sociais"
        :variants="socialVariants"
      >
        <a
          class="social-link"
          href="https://github.com/zaquea"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="GitHub"
        >
          <i class="fa-brands fa-square-github" aria-hidden="true"></i>
        </a>
        <a
          class="social-link"
          href="https://www.linkedin.com/in/zaque-a-52262341b/"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="LinkedIn"
        >
          <i class="fa-brands fa-square-linkedin" aria-hidden="true"></i>
        </a>
        <a
          class="social-link"
          href="https://instagram.com/zaquedev"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="Instagram"
        >
          <i class="fa-brands fa-square-instagram" aria-hidden="true"></i>
        </a>
        <a
          class="social-link"
          href="https://x.com/zaquedev"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="X (Twitter)"
        >
          <i class="fa-brands fa-square-x-twitter" aria-hidden="true"></i>
        </a>
      </motion.nav>

      <motion.a
        href="#about-me"
        id="hero-down"
        aria-label="Ir para a seção About Me"
        :variants="arrowVariants"
      >
        <i class="fa-solid fa-circle-arrow-down" aria-hidden="true"></i>
      </motion.a>
    </motion.div>

  </section>
</template>

<script setup>
import { computed, ref } from "vue";
import {
  motion,
  stagger,
  useReducedMotion,
  useMotionValue,
  useScroll,
  useSpring,
  useTransform,
} from "motion-v";
import catImage from "../../assets/cat.png";

const heroRef = ref(null);
const prefersReducedMotion = useReducedMotion();
const initialVariant = computed(() =>
  prefersReducedMotion.value ? "visible" : "hidden",
);

const { scrollYProgress } = useScroll({
  target: heroRef,
  offset: ["start start", "end start"],
});
const easedProgress = useSpring(scrollYProgress, {
  stiffness: 90,
  damping: 26,
  restDelta: 0.001,
});

const catY = useTransform(easedProgress, [0, 1], [0, 42]);
const catScale = useTransform(easedProgress, [0, 1], [1, 0.94]);
const titleX = useTransform(easedProgress, [0, 1], [0, -16]);
const leftCopyX = useTransform(easedProgress, [0, 1], [-20, 20]);
const rightCopyX = useTransform(easedProgress, [0, 1], [20, -20]);
const catPointerTargetX = useMotionValue(0);
const catPointerTargetY = useMotionValue(0);
const pointerSpring = { stiffness: 180, damping: 26, mass: 0.45 };
const catPointerX = useSpring(catPointerTargetX, pointerSpring);
const catPointerY = useSpring(catPointerTargetY, pointerSpring);

function handleCatPointerMove(event) {
  if (
    prefersReducedMotion.value ||
    (event.pointerType !== "mouse" && event.pointerType !== "pen")
  ) {
    return;
  }

  const bounds = heroRef.value?.getBoundingClientRect();
  if (!bounds) return;

  const pointerX = ((event.clientX - bounds.left) / bounds.width - 0.5) * 2;
  const pointerY = ((event.clientY - bounds.top) / bounds.height - 0.5) * 2;
  const maxX = Math.min(42, bounds.width * 0.025);
  const maxY = Math.min(24, bounds.height * 0.025);

  catPointerTargetX.set(Math.max(-1, Math.min(1, pointerX)) * maxX);
  catPointerTargetY.set(Math.max(-1, Math.min(1, pointerY)) * maxY);
}

function resetCatPointer() {
  catPointerTargetX.set(0);
  catPointerTargetY.set(0);
}

const heroSequence = {
  hidden: { opacity: 1 },
  visible: {
    opacity: 1,
    transition: { delayChildren: stagger(0.12) },
  },
};

const titleVariants = {
  hidden: { opacity: 0, y: 24, clipPath: "inset(0 100% 0 0)" },
  visible: {
    opacity: 1,
    y: 0,
    clipPath: "inset(0 0% 0 0)",
    transition: { duration: 0.72, ease: [0.22, 0.61, 0.36, 1] },
  },
};

const catVariants = {
  hidden: {
    opacity: 0,
    scale: 0.76,
    clipPath: "inset(0 48% 0 48% round 28px)",
  },
  visible: {
    opacity: 1,
    scale: 1,
    clipPath: "inset(0 0% 0 0% round 0px)",
    transition: {
      duration: 0.88,
      ease: [0.22, 0.61, 0.36, 1],
      opacity: { duration: 0.42 },
    },
  },
};

const copyVariants = {
  hidden: { opacity: 0, y: 18 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.6, ease: [0.22, 0.61, 0.36, 1] },
  },
};

const socialVariants = {
  hidden: { opacity: 0, y: 16 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.5, ease: "easeOut" },
  },
};

const arrowVariants = {
  hidden: { opacity: 0, rotate: -35, scale: 0.82 },
  visible: {
    opacity: 1,
    rotate: 0,
    scale: 1,
    transition: { type: "spring", stiffness: 180, damping: 18 },
  },
};
</script>

<style scoped>
.accent {
  position: relative;
  display: flex;
  width: 100%;
  min-height: calc(100vh - 14px);
  min-height: calc(100svh - 14px);
  box-sizing: border-box;
  overflow: hidden;
  border-radius: clamp(28px, 4vw, 50px);
  background:
    radial-gradient(circle at 50% 46%, color-mix(in srgb, var(--accent) 92%, white 8%), transparent 58%),
    var(--accent);
}

.content {
  position: relative;
  width: 100%;
  min-height: inherit;
}

.hero-title {
  position: absolute;
  z-index: 1;
  top: clamp(18px, 3.5vh, 38px);
  left: 50%;
  width: max-content;
  max-width: 100%;
  margin: 0;
  color: var(--text-h);
  font-size: clamp(100px, 18vw, 220px);
  line-height: 0.86;
  letter-spacing: -0.055em;
  text-align: center;
  translate: -50% 0;
  white-space: nowrap;
}

.mobile-break {
  display: none;
}

.cat-stage {
  position: absolute;
  z-index: 2;
  top: clamp(66px, 11vh, 104px);
  left: 50%;
  width: min(80vw, 92vh, 820px);
  aspect-ratio: 1;
  pointer-events: none;
  translate: -50% 0;
}

.cat-top {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.text-container {
  position: absolute;
  z-index: 3;
  top: 50%;
  right: 0;
  left: 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-sizing: border-box;
  padding: 0 clamp(24px, 3.8vw, 52px);
  pointer-events: none;
}

.copy-side {
  width: clamp(170px, 22vw, 280px);
}

.left-text,
.right-text {
  margin: 0;
  color: var(--text-h);
  font-size: clamp(16px, 1.4vw, 19px);
  line-height: 1.35;
}

.left-text {
  text-align: left;
}

.right-copy {
  text-align: right;
}

.right-text {
  text-align: right;
}

.social-links {
  position: absolute;
  z-index: 4;
  bottom: clamp(24px, 4vh, 40px);
  left: clamp(24px, 3.8vw, 52px);
  display: flex;
  width: max-content;
  align-items: center;
  gap: 6px;
}

.social-link {
  display: grid;
  width: 10px;
  height: 44px;
  flex: 0 0 44px;
  place-items: center;
  color: var(--text-h);
  font-size: 40px;
  line-height: 1;
  text-decoration: none;
  transition: transform 220ms ease;
}

.social-link:hover,
.social-link:focus-visible {
  transform: translateY(-5px);
}

.social-link:focus-visible,
#hero-down:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 4px;
}

#hero-down {
  position: absolute;
  z-index: 4;
  right: clamp(24px, 3.8vw, 52px);
  bottom: clamp(24px, 4vh, 40px);
  display: grid;
  width: 44px;
  height: 44px;
  place-items: center;
  color: var(--text-h);
  font-size: 40px;
  text-decoration: none;
}

@media (min-width: 1200px) {
  .hero-title {
    font-size: clamp(140px, 20vw, 280px);
  }

  .copy-side {
    width: clamp(300px, 22vw, 420px);
  }

  .left-text,
  .right-text {
    font-size: clamp(24px, 1.75vw, 28px);
    line-height: 1.32;
  }

  .social-links {
    gap: 8px;
  }

  .social-link {
    width: 68px;
    height: 68px;
    flex-basis: 68px;
    font-size: 68px;
  }

  #hero-down {
    width: 52px;
    height: 52px;
    font-size: 48px;
  }
}

@media (max-width: 900px) {
  .accent {
    min-height: calc(100vh - 14px);
    min-height: calc(100svh - 14px);
  }

  .content {
    display: grid;
    grid-template-rows: auto minmax(0, 1fr) auto auto;
    gap: clamp(14px, 2.5vh, 26px);
    box-sizing: border-box;
    padding: clamp(22px, 3vh, 32px) 0 24px;
  }

  .hero-title {
    position: relative;
    top: auto;
    left: auto;
    grid-row: 1;
    width: 100%;
    margin: 0;
    font-size: clamp(72px, 12.6vw, 122px);
    translate: none;
  }

  .cat-stage {
    position: relative;
    top: auto;
    left: auto;
    grid-row: 2;
    align-self: center;
    justify-self: center;
    width: min(82vw, 58vh, 580px);
    translate: none;
  }

  .text-container {
    position: relative;
    top: auto;
    right: auto;
    left: auto;
    grid-row: 3;
    gap: 24px;
    align-items: start;
    padding: 0 clamp(26px, 7vw, 56px);
  }

  .copy-side {
    width: 42%;
  }

  .right-copy {
    margin-left: auto;
  }

  .social-links {
    position: relative;
    bottom: auto;
    left: auto;
    grid-row: 4;
    align-self: end;
    margin-left: clamp(26px, 7vw, 56px);
  }

  #hero-down {
    right: clamp(26px, 7vw, 56px);
    bottom: 24px;
  }
}

@media (max-width: 640px) {
  .content {
    gap: 14px;
    padding-top: 0px;
    padding-bottom: 22px;
  }

  .hero-title {
    width: 100%;
    top: clamp(24px, 4vh, 42px);
    box-sizing: border-box;
    font-size: clamp(80px, 26vw, 120px);
    letter-spacing: -0.06em;
  }

  .mobile-break {
    display: block;
  }

  .cat-stage {
    width: min(120%, 460px);
    margin-left: clamp(12%, 7vw, 28px);
    bottom: clamp(42px, 6vh, 72px);
  }

  .text-container {
    flex-direction: column;
    gap: 22px;
    margin-top: 0;
    transform: translateY(-30px);
  }

  .copy-side {
    width: 100%;
    max-width: 34rem;
  }

  .right-copy {
    align-self: flex-end;
    width: 86%;
    margin-right: clamp(18px, 5vw, 24px);
  }

  .left-text,
  .right-text {
    font-size: 18px;
  }

  .social-links {
    gap: 6px;
    margin-left: 7%;
  }

  .social-link {
    width: 38px;
    height: 38px;
    flex-basis: 38px;
    font-size: 34px;
  }

  #hero-down {
    right: 7%;
    bottom: 22px;
    width: 40px;
    height: 40px;
    font-size: 34px;
  }
}

@media (max-height: 500px) and (orientation: landscape) and (max-width: 900px) {
  .accent {
    min-height: max(440px, calc(100svh - 14px));
  }

  .content {
    grid-template-rows: auto minmax(200px, 1fr) auto;
    gap: 12px;
  }

  .hero-title {
    font-size: clamp(56px, 11vw, 96px);
  }

  .cat-stage {
    width: min(48vw, 45vh, 320px);
  }

  .social-links {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .social-link {
    transition: none;
  }

  .social-link:hover,
  .social-link:focus-visible {
    transform: none;
  }
}
</style>
