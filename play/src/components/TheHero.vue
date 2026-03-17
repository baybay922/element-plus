<template>
  <section class="hero" id="home">
    <!-- Animated canvas background: global node-connection network -->
    <!-- Placeholder: replace canvas with a high-quality dark tech video/image -->
    <canvas ref="canvasRef" class="hero__canvas" aria-hidden="true" />

    <!-- Gradient overlay for readability -->
    <div class="hero__overlay" aria-hidden="true" />

    <!-- Content -->
    <div class="hero__content">
      <!-- Eyebrow tag -->
      <div class="hero__eyebrow">
        <span class="eyebrow-dot" />
        AI · 数字化 · 教育科技
      </div>

      <!-- Core slogan -->
      <h1 class="hero__slogan">
        技术驱动教育创新<br />
        <span class="slogan-highlight">营销构建商业闭环</span>
      </h1>

      <!-- Subtitle -->
      <p class="hero__subtitle">
        不止于代码。我们以顶尖 AI
        与数字化技术，为教育行业<strong>重塑分发链路</strong>，<br
          class="desktop-break"
        />
        拦截隐形成本，驱动<strong>「高净值利润」</strong>的全面回归。
      </p>

      <!-- CTA buttons -->
      <div class="hero__cta">
        <button class="cta-btn cta-btn--primary" @click="onPrimaryCta">
          <span class="cta-btn__text">获取专属商业增长方案</span>
          <span class="cta-btn__arrow">→</span>
        </button>
        <button class="cta-btn cta-btn--secondary" @click="onSecondaryCta">
          <span class="cta-btn__icon">▶</span>
          探索核心引擎
        </button>
      </div>

      <!-- Stats row -->
      <div class="hero__stats">
        <div v-for="stat in stats" :key="stat.label" class="stat-item">
          <span class="stat-value">{{ stat.value }}</span>
          <span class="stat-label">{{ stat.label }}</span>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="hero__scroll-indicator" aria-hidden="true">
      <div class="scroll-arrow" />
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'

/* ──────────────────────────────────────────────
   Stats
────────────────────────────────────────────── */
interface Stat {
  value: string
  label: string
}

const stats: Stat[] = [
  { value: '500+', label: '合作高校' },
  { value: '98%', label: '客户留存率' },
  { value: '3×', label: '平均ROI增幅' },
  { value: '12年', label: '深耕高教行业' },
]

function onPrimaryCta() {
  document.getElementById('contact')?.scrollIntoView({ behavior: 'smooth' })
}

function onSecondaryCta() {
  document.getElementById('products')?.scrollIntoView({ behavior: 'smooth' })
}

/* ──────────────────────────────────────────────
   Canvas particle / node-connection animation
────────────────────────────────────────────── */
const canvasRef = ref<HTMLCanvasElement | null>(null)

interface Particle {
  x: number
  y: number
  vx: number
  vy: number
  radius: number
  opacity: number
  pulseOffset: number
}

let animationId = 0
let ctx: CanvasRenderingContext2D | null = null
let particles: Particle[] = []
const MAX_DISTANCE = 160
const PARTICLE_COUNT_BASE = 80

function createParticles(w: number, h: number): Particle[] {
  const count = Math.min(PARTICLE_COUNT_BASE, Math.floor((w * h) / 10000))
  return Array.from({ length: count }, () => ({
    x: Math.random() * w,
    y: Math.random() * h,
    vx: (Math.random() - 0.5) * 0.4,
    vy: (Math.random() - 0.5) * 0.4,
    radius: Math.random() * 1.5 + 0.5,
    opacity: Math.random() * 0.5 + 0.3,
    pulseOffset: Math.random() * Math.PI * 2,
  }))
}

function resize() {
  const canvas = canvasRef.value
  if (!canvas) return
  canvas.width = canvas.offsetWidth
  canvas.height = canvas.offsetHeight
  particles = createParticles(canvas.width, canvas.height)
}

function draw(timestamp: number) {
  const canvas = canvasRef.value
  if (!canvas || !ctx) return

  const w = canvas.width
  const h = canvas.height

  ctx.clearRect(0, 0, w, h)

  // Update + draw particles
  for (const p of particles) {
    p.x += p.vx
    p.y += p.vy

    if (p.x < 0) p.x = w
    if (p.x > w) p.x = 0
    if (p.y < 0) p.y = h
    if (p.y > h) p.y = 0

    // Pulsing glow
    const pulse = 0.6 + 0.4 * Math.sin(timestamp * 0.001 + p.pulseOffset)
    const r = p.radius * pulse

    ctx.beginPath()
    ctx.arc(p.x, p.y, r + 2, 0, Math.PI * 2)
    ctx.fillStyle = `rgba(0,210,255,${p.opacity * 0.15 * pulse})`
    ctx.fill()

    ctx.beginPath()
    ctx.arc(p.x, p.y, r, 0, Math.PI * 2)
    ctx.fillStyle = `rgba(0,210,255,${p.opacity * pulse})`
    ctx.fill()
  }

  // Draw edges
  for (let i = 0; i < particles.length; i++) {
    for (let j = i + 1; j < particles.length; j++) {
      const a = particles[i]
      const b = particles[j]
      const dx = a.x - b.x
      const dy = a.y - b.y
      const dist = Math.sqrt(dx * dx + dy * dy)

      if (dist < MAX_DISTANCE) {
        const alpha = (1 - dist / MAX_DISTANCE) * 0.35
        ctx.beginPath()
        ctx.moveTo(a.x, a.y)
        ctx.lineTo(b.x, b.y)
        // gradient line: cyan → purple
        const grad = ctx.createLinearGradient(a.x, a.y, b.x, b.y)
        grad.addColorStop(0, `rgba(0,210,255,${alpha})`)
        grad.addColorStop(1, `rgba(123,47,247,${alpha})`)
        ctx.strokeStyle = grad
        ctx.lineWidth = 0.8
        ctx.stroke()
      }
    }
  }

  animationId = requestAnimationFrame(draw)
}

onMounted(() => {
  const canvas = canvasRef.value
  if (!canvas) return
  ctx = canvas.getContext('2d')
  resize()
  animationId = requestAnimationFrame(draw)
  window.addEventListener('resize', resize, { passive: true })
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('resize', resize)
})
</script>

<style lang="scss">
.hero {
  position: relative;
  width: 100%;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background:
    radial-gradient(
      ellipse 80% 60% at 50% -10%,
      rgba(0, 100, 180, 0.25) 0%,
      transparent 70%
    ),
    radial-gradient(
      ellipse 60% 50% at 80% 80%,
      rgba(123, 47, 247, 0.15) 0%,
      transparent 60%
    ),
    #06091a;

  &__canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    /* NOTE: Replace this canvas with a high-quality dark tech video/image.
       Example: <video autoplay muted loop playsinline src="./assets/bg-tech.mp4" /> */
  }

  &__overlay {
    position: absolute;
    inset: 0;
    background: radial-gradient(
      ellipse 100% 80% at 50% 50%,
      rgba(6, 9, 26, 0.2) 0%,
      rgba(6, 9, 26, 0.65) 100%
    );
    pointer-events: none;
  }

  &__content {
    position: relative;
    z-index: 10;
    text-align: center;
    padding: 120px 24px 80px;
    max-width: 900px;
    width: 100%;
  }

  &__eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #00d2ff;
    background: rgba(0, 210, 255, 0.08);
    border: 1px solid rgba(0, 210, 255, 0.25);
    border-radius: 20px;
    padding: 6px 16px;
    margin-bottom: 28px;

    .eyebrow-dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #00d2ff;
      box-shadow: 0 0 8px #00d2ff;
      animation: pulse-dot 2s ease-in-out infinite;
    }
  }

  &__slogan {
    font-family: 'PingFang SC', 'Helvetica Neue', Helvetica, Arial, sans-serif;
    font-size: clamp(32px, 5.5vw, 64px);
    font-weight: 800;
    line-height: 1.2;
    color: #fff;
    margin: 0 0 24px;
    letter-spacing: -0.01em;
    text-shadow: 0 0 40px rgba(0, 210, 255, 0.15);

    .slogan-highlight {
      background: linear-gradient(
        120deg,
        #00d2ff 0%,
        #7b2ff7 50%,
        #ff6b9d 100%
      );
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      position: relative;
    }
  }

  &__subtitle {
    font-family: 'PingFang SC', 'Helvetica Neue', Helvetica, Arial, sans-serif;
    font-size: clamp(15px, 2vw, 18px);
    line-height: 1.8;
    color: rgba(255, 255, 255, 0.7);
    max-width: 720px;
    margin: 0 auto 40px;

    strong {
      color: rgba(255, 255, 255, 0.95);
      font-weight: 600;
    }

    .desktop-break {
      @media (max-width: 640px) {
        display: none;
      }
    }
  }

  &__cta {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 16px;
    flex-wrap: wrap;
    margin-bottom: 64px;
  }

  &__stats {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0;
    flex-wrap: wrap;

    .stat-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 16px 32px;
      border-right: 1px solid rgba(255, 255, 255, 0.1);

      &:last-child {
        border-right: none;
      }

      @media (max-width: 640px) {
        padding: 12px 20px;
        border-right: none;
        border-bottom: 1px solid rgba(255, 255, 255, 0.07);

        &:last-child {
          border-bottom: none;
        }
      }
    }

    .stat-value {
      font-size: clamp(24px, 3.5vw, 36px);
      font-weight: 800;
      background: linear-gradient(135deg, #ffffff 0%, #00d2ff 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      line-height: 1;
      margin-bottom: 4px;
    }

    .stat-label {
      font-size: 13px;
      color: rgba(255, 255, 255, 0.5);
      letter-spacing: 0.04em;
    }
  }

  &__scroll-indicator {
    position: absolute;
    bottom: 32px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 10;
    animation: bounce 2s ease-in-out infinite;

    .scroll-arrow {
      width: 28px;
      height: 28px;
      border-right: 2px solid rgba(0, 210, 255, 0.5);
      border-bottom: 2px solid rgba(0, 210, 255, 0.5);
      transform: rotate(45deg);
    }
  }
}

/* ── CTA Buttons ── */
.cta-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 14px 28px;
  border-radius: 40px;
  font-family: 'PingFang SC', 'Helvetica Neue', Helvetica, Arial, sans-serif;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 0.03em;
  cursor: pointer;
  border: none;
  outline: none;
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;

  &::before {
    content: '';
    position: absolute;
    inset: 0;
    background: rgba(255, 255, 255, 0.12);
    opacity: 0;
    transition: opacity 0.3s ease;
    border-radius: inherit;
  }

  &:hover::before {
    opacity: 1;
  }

  &--primary {
    background: linear-gradient(135deg, #0090e0 0%, #00d2ff 40%, #7b2ff7 100%);
    color: #fff;
    box-shadow:
      0 0 20px rgba(0, 210, 255, 0.4),
      0 4px 24px rgba(0, 0, 0, 0.3);

    &:hover {
      transform: translateY(-2px);
      box-shadow:
        0 0 36px rgba(0, 210, 255, 0.65),
        0 8px 32px rgba(0, 0, 0, 0.4);
    }

    &:active {
      transform: translateY(0);
    }

    .cta-btn__arrow {
      font-size: 18px;
      transition: transform 0.3s ease;
    }

    &:hover .cta-btn__arrow {
      transform: translateX(4px);
    }
  }

  &--secondary {
    background: transparent;
    color: rgba(255, 255, 255, 0.9);
    border: 1.5px solid rgba(0, 210, 255, 0.4);
    box-shadow:
      0 0 12px rgba(0, 210, 255, 0.1),
      inset 0 0 12px rgba(0, 210, 255, 0.04);

    &:hover {
      color: #00d2ff;
      border-color: #00d2ff;
      box-shadow:
        0 0 20px rgba(0, 210, 255, 0.35),
        inset 0 0 20px rgba(0, 210, 255, 0.06);
      transform: translateY(-2px);
    }

    .cta-btn__icon {
      font-size: 11px;
      color: #00d2ff;
    }
  }
}

/* ── Animations ── */
@keyframes pulse-dot {
  0%,
  100% {
    box-shadow: 0 0 4px #00d2ff;
    opacity: 1;
  }
  50% {
    box-shadow:
      0 0 12px #00d2ff,
      0 0 24px rgba(0, 210, 255, 0.5);
    opacity: 0.7;
  }
}

@keyframes bounce {
  0%,
  100% {
    transform: translateX(-50%) translateY(0);
    opacity: 0.6;
  }
  50% {
    transform: translateX(-50%) translateY(10px);
    opacity: 1;
  }
}
</style>
