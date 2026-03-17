<template>
  <div class="site-wrapper">
    <!-- Navbar -->
    <nav class="navbar" :class="{ scrolled: isScrolled }">
      <div class="navbar-inner">
        <div class="logo">
          <span class="logo-icon">⬡</span>
          <span class="logo-text">EduTech<em>Pro</em></span>
        </div>
        <ul class="nav-links">
          <li v-for="item in navItems" :key="item.key">
            <a
              :href="'#' + item.key"
              class="nav-link"
              @click.prevent="scrollTo(item.key)"
            >
              {{ item.label }}
            </a>
          </li>
        </ul>
        <el-button
          class="cta-nav-btn"
          type="primary"
          round
          @click="scrollTo('contact')"
        >
          联系我们
        </el-button>
        <button class="mobile-menu-btn" @click="mobileOpen = !mobileOpen">
          <span></span><span></span><span></span>
        </button>
      </div>
      <!-- Mobile drawer -->
      <div class="mobile-menu" :class="{ open: mobileOpen }">
        <a
          v-for="item in navItems"
          :key="item.key"
          :href="'#' + item.key"
          class="mobile-nav-link"
          @click.prevent="
            scrollTo(item.key)
            mobileOpen = false
          "
          >{{ item.label }}</a
        >
      </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
      <canvas ref="canvasRef" class="hero-canvas"></canvas>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <div class="hero-badge">
          <span class="badge-dot"></span>AI · 数字化 · 教育科技
        </div>
        <h1 class="hero-slogan">
          技术驱动教育创新<br />
          <span class="highlight">营销构建商业闭环</span>
        </h1>
        <p class="hero-subtitle">
          不止于代码。我们以顶尖 AI
          与数字化技术，为教育行业<strong>重塑分发链路</strong>，
          拦截隐形成本，驱动<strong>「高净值利润」</strong>的全面回归。
        </p>
        <div class="hero-actions">
          <el-button
            class="btn-primary-hero"
            size="large"
            round
            @click="scrollTo('contact')"
          >
            <span>获取专属商业增长方案</span>
            <span class="btn-arrow">→</span>
          </el-button>
          <el-button
            class="btn-secondary-hero"
            size="large"
            round
            @click="scrollTo('products')"
          >
            探索核心引擎
          </el-button>
        </div>
        <div class="hero-stats">
          <div v-for="stat in stats" :key="stat.label" class="stat-item">
            <span class="stat-value">{{ stat.value }}</span>
            <span class="stat-label">{{ stat.label }}</span>
          </div>
        </div>
      </div>
      <div class="scroll-hint" @click="scrollTo('about')">
        <span class="scroll-arrow"></span>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section about-section">
      <div class="container">
        <div class="section-label">关于我们</div>
        <h2 class="section-title">重新定义教育科技的价值边界</h2>
        <p class="section-desc">
          EduTechPro 是一家专注于高等教育行业的科技驱动型公司。我们深度整合 AI
          大模型、营销自动化与数据智能，
          帮助教育机构构建从流量获取到学员留存的完整商业闭环。
        </p>
        <div class="about-cards">
          <div v-for="card in aboutCards" :key="card.title" class="about-card">
            <div class="about-card-icon">{{ card.icon }}</div>
            <h3>{{ card.title }}</h3>
            <p>{{ card.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Products Section -->
    <section id="products" class="section products-section">
      <div class="container">
        <div class="section-label">核心商业引擎</div>
        <h2 class="section-title">驱动增长的底层技术架构</h2>
        <div class="products-grid">
          <div
            v-for="product in products"
            :key="product.name"
            class="product-card"
          >
            <div class="product-number">{{ product.num }}</div>
            <div class="product-icon">{{ product.icon }}</div>
            <h3 class="product-name">{{ product.name }}</h3>
            <p class="product-desc">{{ product.desc }}</p>
            <div class="product-tags">
              <span
                v-for="tag in product.tags"
                :key="tag"
                class="product-tag"
                >{{ tag }}</span
              >
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Solutions Section -->
    <section id="solutions" class="section solutions-section">
      <div class="container">
        <div class="section-label">高教行业解决方案</div>
        <h2 class="section-title">为高净值教育场景量身定制</h2>
        <div class="solutions-list">
          <div
            v-for="(sol, i) in solutions"
            :key="sol.title"
            class="solution-item"
          >
            <div class="solution-index">
              {{ String(i + 1).padStart(2, '0') }}
            </div>
            <div class="solution-content">
              <h3>{{ sol.title }}</h3>
              <p>{{ sol.desc }}</p>
            </div>
            <div class="solution-arrow">→</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Marketing Section -->
    <section id="marketing" class="section marketing-section">
      <div class="container">
        <div class="section-label">全链路营销闭环</div>
        <h2 class="section-title">让每一分营销预算都产生复利</h2>
        <div class="funnel-wrapper">
          <div
            v-for="(step, i) in funnelSteps"
            :key="step.label"
            class="funnel-step"
            :style="{ '--idx': i }"
          >
            <div class="funnel-icon">{{ step.icon }}</div>
            <div class="funnel-label">{{ step.label }}</div>
            <div class="funnel-desc">{{ step.desc }}</div>
            <div v-if="i < funnelSteps.length - 1" class="funnel-arrow">↓</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section contact-section">
      <div class="container">
        <div class="section-label">联系我们</div>
        <h2 class="section-title">开启您的专属增长之旅</h2>
        <p class="section-desc">
          填写下方表单，我们的顾问团队将在 24 小时内与您取得联系。
        </p>
        <div class="contact-wrapper">
          <el-form
            :model="contactForm"
            class="contact-form"
            label-position="top"
          >
            <el-form-item label="您的姓名">
              <el-input
                v-model="contactForm.name"
                placeholder="请输入您的姓名"
                size="large"
              />
            </el-form-item>
            <el-form-item label="联系电话">
              <el-input
                v-model="contactForm.phone"
                placeholder="请输入联系电话"
                size="large"
              />
            </el-form-item>
            <el-form-item label="机构名称">
              <el-input
                v-model="contactForm.org"
                placeholder="请输入机构名称"
                size="large"
              />
            </el-form-item>
            <el-form-item label="需求描述">
              <el-input
                v-model="contactForm.message"
                type="textarea"
                :rows="4"
                placeholder="请描述您的业务需求与期望目标"
                size="large"
              />
            </el-form-item>
            <el-button
              type="primary"
              size="large"
              class="submit-btn"
              round
              @click="handleSubmit"
            >
              提交需求，获取增长方案
            </el-button>
          </el-form>
          <div class="contact-info">
            <div
              v-for="info in contactInfoItems"
              :key="info.label"
              class="contact-info-item"
            >
              <span class="contact-info-icon">{{ info.icon }}</span>
              <div>
                <div class="contact-info-label">{{ info.label }}</div>
                <div class="contact-info-value">{{ info.value }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
      <div class="container">
        <div class="footer-top">
          <div class="footer-brand">
            <span class="logo-icon">⬡</span>
            <span class="logo-text">EduTech<em>Pro</em></span>
            <p>技术驱动教育创新 · 营销构建商业闭环</p>
          </div>
          <div class="footer-links">
            <a
              v-for="item in navItems"
              :key="item.key"
              :href="'#' + item.key"
              @click.prevent="scrollTo(item.key)"
            >
              {{ item.label }}
            </a>
          </div>
        </div>
        <div class="footer-bottom">
          <span>© 2025 EduTechPro. All rights reserved.</span>
          <span>技术驱动 · 数据赋能 · 利润回归</span>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { ElMessage } from 'element-plus'

// ── Navbar ──────────────────────────────────────────────────────────────────
const navItems = [
  { key: 'home', label: '首页' },
  { key: 'about', label: '关于我们' },
  { key: 'products', label: '核心商业引擎' },
  { key: 'solutions', label: '高教行业解决方案' },
  { key: 'marketing', label: '全链路营销闭环' },
  { key: 'contact', label: '联系我们' },
]

const isScrolled = ref(false)
const mobileOpen = ref(false)

function scrollTo(id: string) {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}

function onScroll() {
  isScrolled.value = window.scrollY > 60
}

// ── Hero Stats ───────────────────────────────────────────────────────────────
const stats = [
  { value: '200+', label: '合作教育机构' },
  { value: '98%', label: '客户续费率' },
  { value: '3.8×', label: '平均 ROI 提升' },
  { value: '¥2B+', label: '累计营销额' },
]

// ── About ────────────────────────────────────────────────────────────────────
const aboutCards = [
  {
    icon: '🧠',
    title: 'AI 驱动决策',
    desc: '基于大模型构建智能招生顾问与学员画像系统，让每次触达都精准命中高意向目标群体。',
  },
  {
    icon: '🔗',
    title: '全链路整合',
    desc: '从广告投放到成单转化，再到学员留存，一体化数据平台打通所有环节，消灭信息孤岛。',
  },
  {
    icon: '📈',
    title: '利润最大化',
    desc: '隐形成本识别与拦截系统，帮助机构降低获客成本 40%，同步提升 LTV 与复购率。',
  },
  {
    icon: '🛡️',
    title: '合规安全',
    desc: '符合教育行业监管要求，数据本地化部署方案，保障机构数据资产与学员隐私安全。',
  },
]

// ── Products ─────────────────────────────────────────────────────────────────
const products = [
  {
    num: '01',
    icon: '⚡',
    name: 'NexusAI 招生引擎',
    desc: '基于多模态大模型的智能招生系统，自动识别高意向学员，实时优化对话策略，将线索转化率提升至行业均值的 2.5 倍。',
    tags: ['LLM', '意图识别', '自动化外呼'],
  },
  {
    num: '02',
    icon: '🌐',
    name: 'DataFlow 营销中台',
    desc: '统一管理全渠道营销数据，支持抖音、百度、微信、小红书等 30+ 渠道归因分析，实时 ROI 看板，让预算花在刀刃上。',
    tags: ['多渠道归因', 'RTB 竞价', '智能预算'],
  },
  {
    num: '03',
    icon: '🎯',
    name: 'ProfitGuard 成本拦截器',
    desc: '通过行为指纹与异常流量检测，精准识别无效点击与僵尸流量，平均为客户节省 35% 的无效广告支出。',
    tags: ['反作弊', '流量质检', '实时告警'],
  },
  {
    num: '04',
    icon: '♾️',
    name: 'LoopCRM 留存系统',
    desc: '学员全生命周期管理平台，自动化课程推荐、续费提醒与口碑裂变机制，驱动高净值学员复购率显著增长。',
    tags: ['生命周期', '续费预测', '裂变增长'],
  },
]

// ── Solutions ─────────────────────────────────────────────────────────────────
const solutions = [
  {
    title: '本科 & 研究生申请机构',
    desc: '针对留学申请赛道的全链路数字化解决方案，覆盖家长触达、顾问转化与学员管理。',
  },
  {
    title: '职业技能培训平台',
    desc: '高频复购品类专属增长框架，结合短视频内容营销与私域运营，快速放大 GMV。',
  },
  {
    title: 'K12 素质教育机构',
    desc: '家长社群精细化运营 + 裂变工具，低成本获客同时保持口碑持续正向循环。',
  },
  {
    title: '高端 MBA / EMBA 课程',
    desc: '高净值人群定向触达策略，配合品牌内容营销，构建长效的高价值学员供给体系。',
  },
  {
    title: '在线教育 SaaS 平台',
    desc: 'B2B 销售加速引擎，智能线索评分 + 自动化 SDR 流程，缩短销售周期 60%。',
  },
]

// ── Marketing Funnel ──────────────────────────────────────────────────────────
const funnelSteps = [
  {
    icon: '📡',
    label: '全渠道流量聚合',
    desc: '抖音 · 百度 · 微信 · 小红书 · 知乎',
  },
  { icon: '🔍', label: '智能流量甄别', desc: '过滤无效流量，保留高意向线索' },
  { icon: '🤖', label: 'AI 个性化触达', desc: '大模型生成定制化沟通话术' },
  { icon: '💡', label: '顾问辅助转化', desc: '实时推荐话术，提升成单概率' },
  { icon: '🔄', label: '学员留存裂变', desc: 'LTV 最大化 + 口碑裂变闭环' },
]

// ── Contact ───────────────────────────────────────────────────────────────────
const contactForm = ref({ name: '', phone: '', org: '', message: '' })

const contactInfoItems = [
  { icon: '📍', label: '公司地址', value: '上海市浦东新区张江高科技园区' },
  { icon: '📞', label: '商务热线', value: '400-888-8888' },
  { icon: '✉️', label: '邮箱', value: 'business@edutechpro.com' },
  { icon: '⏰', label: '服务时间', value: '周一至周五 09:00 - 18:00' },
]

function handleSubmit() {
  if (!contactForm.value.name || !contactForm.value.phone) {
    ElMessage.warning('请填写姓名和联系电话')
    return
  }
  ElMessage.success('提交成功！我们将在 24 小时内与您联系。')
  contactForm.value = { name: '', phone: '', org: '', message: '' }
}

// ── Canvas Animation ──────────────────────────────────────────────────────────
const canvasRef = ref<HTMLCanvasElement | null>(null)
let animFrame = 0

interface Particle {
  x: number
  y: number
  vx: number
  vy: number
  r: number
  alpha: number
}

function initCanvas() {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return

  let W = (canvas.width = canvas.offsetWidth)
  let H = (canvas.height = canvas.offsetHeight)

  const NODE_COUNT = 80
  const nodes: Particle[] = Array.from({ length: NODE_COUNT }, () => ({
    x: Math.random() * W,
    y: Math.random() * H,
    vx: (Math.random() - 0.5) * 0.4,
    vy: (Math.random() - 0.5) * 0.4,
    r: Math.random() * 2 + 1,
    alpha: Math.random() * 0.6 + 0.2,
  }))

  function draw() {
    W = canvas!.width = canvas!.offsetWidth
    H = canvas!.height = canvas!.offsetHeight
    ctx!.clearRect(0, 0, W, H)

    // connections
    for (let i = 0; i < nodes.length; i++) {
      for (let j = i + 1; j < nodes.length; j++) {
        const dx = nodes[i].x - nodes[j].x
        const dy = nodes[i].y - nodes[j].y
        const dist = Math.sqrt(dx * dx + dy * dy)
        if (dist < 140) {
          ctx!.beginPath()
          ctx!.moveTo(nodes[i].x, nodes[i].y)
          ctx!.lineTo(nodes[j].x, nodes[j].y)
          ctx!.strokeStyle = `rgba(99,179,237,${(1 - dist / 140) * 0.25})`
          ctx!.lineWidth = 0.8
          ctx!.stroke()
        }
      }
    }

    // nodes
    nodes.forEach((n) => {
      ctx!.beginPath()
      ctx!.arc(n.x, n.y, n.r, 0, Math.PI * 2)
      ctx!.fillStyle = `rgba(147,210,255,${n.alpha})`
      ctx!.fill()

      n.x += n.vx
      n.y += n.vy
      if (n.x < 0 || n.x > W) n.vx *= -1
      if (n.y < 0 || n.y > H) n.vy *= -1
    })

    animFrame = requestAnimationFrame(draw)
  }

  draw()
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
  initCanvas()
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
  cancelAnimationFrame(animFrame)
})
</script>

<style lang="scss">
/* ── Reset & Base ────────────────────────────────────────────────────────── */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:root {
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --accent: #0ea5e9;
  --bg-dark: #060b18;
  --bg-section: #f8fafc;
  --bg-card: #ffffff;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #94a3b8;
  --border: #e2e8f0;
  --radius: 12px;
  --navbar-h: 72px;
  --font:
    'PingFang SC', 'Helvetica Neue', Helvetica, Arial, 'Microsoft YaHei',
    sans-serif;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: var(--font);
  color: var(--text-primary);
  background: #fff;
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

/* ── Navbar ───────────────────────────────────────────────────────────────── */
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 999;
  height: var(--navbar-h);
  background: transparent;
  transition:
    background 0.3s,
    box-shadow 0.3s;

  &.scrolled {
    background: rgba(6, 11, 24, 0.92);
    backdrop-filter: blur(12px);
    box-shadow: 0 1px 0 rgba(255, 255, 255, 0.08);
  }
}

.navbar-inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 32px;
  height: 100%;
  display: flex;
  align-items: center;
  gap: 40px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 8px;
  text-decoration: none;
  flex-shrink: 0;
}

.logo-icon {
  font-size: 24px;
  color: var(--accent);
}

.logo-text {
  font-size: 20px;
  font-weight: 700;
  color: #fff;
  letter-spacing: -0.02em;
  em {
    color: var(--accent);
    font-style: normal;
  }
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 4px;
  list-style: none;
  flex: 1;
}

.nav-link {
  display: block;
  padding: 6px 14px;
  font-size: 14px;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.75);
  text-decoration: none;
  border-radius: 6px;
  transition:
    color 0.2s,
    background 0.2s;
  white-space: nowrap;

  &:hover {
    color: #fff;
    background: rgba(255, 255, 255, 0.08);
  }
}

.cta-nav-btn {
  flex-shrink: 0;
  background: var(--primary) !important;
  border-color: var(--primary) !important;
  font-weight: 600 !important;
}

.mobile-menu-btn {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  margin-left: auto;

  span {
    display: block;
    width: 24px;
    height: 2px;
    background: #fff;
    border-radius: 2px;
  }
}

.mobile-menu {
  display: none;
  flex-direction: column;
  background: rgba(6, 11, 24, 0.97);
  padding: 12px 24px 20px;
  gap: 4px;

  &.open {
    display: flex;
  }
}

.mobile-nav-link {
  padding: 10px 0;
  color: rgba(255, 255, 255, 0.8);
  text-decoration: none;
  font-size: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}

/* ── Hero ─────────────────────────────────────────────────────────────────── */
.hero {
  position: relative;
  width: 100%;
  min-height: 100vh;
  background: var(--bg-dark);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.hero-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(
      ellipse 80% 60% at 50% 40%,
      rgba(37, 99, 235, 0.18) 0%,
      transparent 70%
    ),
    linear-gradient(180deg, rgba(6, 11, 24, 0.2) 0%, rgba(6, 11, 24, 0.7) 100%);
  pointer-events: none;
}

.hero-content {
  position: relative;
  z-index: 2;
  text-align: center;
  max-width: 860px;
  padding: 0 24px;
  padding-top: var(--navbar-h);
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  font-weight: 500;
  color: var(--accent);
  background: rgba(14, 165, 233, 0.1);
  border: 1px solid rgba(14, 165, 233, 0.25);
  padding: 6px 16px;
  border-radius: 999px;
  margin-bottom: 28px;
  letter-spacing: 0.06em;
}

.badge-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--accent);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%,
  100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.5;
    transform: scale(1.4);
  }
}

.hero-slogan {
  font-size: clamp(36px, 6vw, 72px);
  font-weight: 800;
  color: #fff;
  line-height: 1.15;
  letter-spacing: -0.025em;
  margin-bottom: 24px;

  .highlight {
    background: linear-gradient(90deg, #38bdf8, #6366f1);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.hero-subtitle {
  font-size: clamp(15px, 2vw, 18px);
  color: rgba(255, 255, 255, 0.65);
  max-width: 640px;
  margin: 0 auto 40px;
  line-height: 1.8;

  strong {
    color: rgba(255, 255, 255, 0.9);
  }
}

.hero-actions {
  display: flex;
  gap: 16px;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 56px;
}

.btn-primary-hero {
  background: var(--primary) !important;
  border-color: var(--primary) !important;
  color: #fff !important;
  font-size: 16px !important;
  font-weight: 600 !important;
  padding: 14px 32px !important;
  height: auto !important;
  display: inline-flex !important;
  gap: 8px !important;

  .btn-arrow {
    transition: transform 0.2s;
  }

  &:hover .btn-arrow {
    transform: translateX(4px);
  }
}

.btn-secondary-hero {
  background: transparent !important;
  border: 2px solid rgba(255, 255, 255, 0.3) !important;
  color: rgba(255, 255, 255, 0.85) !important;
  font-size: 16px !important;
  font-weight: 500 !important;
  padding: 14px 32px !important;
  height: auto !important;

  &:hover {
    border-color: rgba(255, 255, 255, 0.6) !important;
    color: #fff !important;
    background: rgba(255, 255, 255, 0.05) !important;
  }
}

.hero-stats {
  display: flex;
  gap: 48px;
  justify-content: center;
  flex-wrap: wrap;
  padding-top: 24px;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.stat-value {
  font-size: 28px;
  font-weight: 800;
  color: #fff;
  letter-spacing: -0.02em;
}

.stat-label {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.45);
  letter-spacing: 0.04em;
}

.scroll-hint {
  position: absolute;
  bottom: 32px;
  left: 50%;
  transform: translateX(-50%);
  cursor: pointer;
  z-index: 2;
}

.scroll-arrow {
  display: block;
  width: 20px;
  height: 20px;
  border-right: 2px solid rgba(255, 255, 255, 0.4);
  border-bottom: 2px solid rgba(255, 255, 255, 0.4);
  transform: rotate(45deg);
  animation: bounce 2s infinite;
  margin: auto;
}

@keyframes bounce {
  0%,
  100% {
    transform: rotate(45deg) translateY(0);
  }
  50% {
    transform: rotate(45deg) translateY(6px);
  }
}

/* ── Shared Section ──────────────────────────────────────────────────────── */
.section {
  padding: 96px 0;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 32px;
}

.section-label {
  font-size: 13px;
  font-weight: 600;
  color: var(--primary);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 12px;
}

.section-title {
  font-size: clamp(28px, 4vw, 44px);
  font-weight: 800;
  color: var(--text-primary);
  letter-spacing: -0.02em;
  line-height: 1.2;
  margin-bottom: 20px;
}

.section-desc {
  font-size: 17px;
  color: var(--text-secondary);
  max-width: 680px;
  line-height: 1.8;
  margin-bottom: 56px;
}

/* ── About ───────────────────────────────────────────────────────────────── */
.about-section {
  background: #fff;
}

.about-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 24px;
}

.about-card {
  background: var(--bg-section);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 32px 28px;
  transition:
    box-shadow 0.25s,
    transform 0.25s;

  &:hover {
    box-shadow: 0 8px 30px rgba(37, 99, 235, 0.08);
    transform: translateY(-3px);
  }
}

.about-card-icon {
  font-size: 32px;
  margin-bottom: 16px;
}

.about-card h3 {
  font-size: 18px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 10px;
}

.about-card p {
  font-size: 14px;
  color: var(--text-secondary);
  line-height: 1.7;
}

/* ── Products ────────────────────────────────────────────────────────────── */
.products-section {
  background: var(--bg-dark);

  .section-label {
    color: var(--accent);
  }
  .section-title {
    color: #fff;
  }
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 24px;
}

.product-card {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: var(--radius);
  padding: 32px 28px;
  transition:
    border-color 0.25s,
    background 0.25s;

  &:hover {
    border-color: rgba(37, 99, 235, 0.4);
    background: rgba(37, 99, 235, 0.06);
  }
}

.product-number {
  font-size: 12px;
  font-weight: 700;
  color: rgba(255, 255, 255, 0.2);
  letter-spacing: 0.1em;
  margin-bottom: 12px;
}

.product-icon {
  font-size: 28px;
  margin-bottom: 16px;
}

.product-name {
  font-size: 20px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 12px;
}

.product-desc {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.55);
  line-height: 1.7;
  margin-bottom: 20px;
}

.product-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.product-tag {
  font-size: 11px;
  font-weight: 600;
  color: var(--accent);
  background: rgba(14, 165, 233, 0.1);
  border: 1px solid rgba(14, 165, 233, 0.2);
  padding: 3px 10px;
  border-radius: 999px;
  letter-spacing: 0.04em;
}

/* ── Solutions ───────────────────────────────────────────────────────────── */
.solutions-section {
  background: var(--bg-section);
}

.solutions-list {
  display: flex;
  flex-direction: column;
  gap: 0;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
}

.solution-item {
  display: flex;
  align-items: center;
  gap: 24px;
  padding: 28px 32px;
  background: #fff;
  border-bottom: 1px solid var(--border);
  cursor: default;
  transition: background 0.2s;

  &:last-child {
    border-bottom: none;
  }
  &:hover {
    background: #f0f7ff;
  }
}

.solution-index {
  font-size: 13px;
  font-weight: 700;
  color: var(--primary);
  width: 28px;
  flex-shrink: 0;
}

.solution-content {
  flex: 1;
  h3 {
    font-size: 17px;
    font-weight: 700;
    color: var(--text-primary);
    margin-bottom: 4px;
  }
  p {
    font-size: 14px;
    color: var(--text-secondary);
    line-height: 1.6;
  }
}

.solution-arrow {
  font-size: 20px;
  color: var(--primary);
  flex-shrink: 0;
  opacity: 0;
  transition:
    opacity 0.2s,
    transform 0.2s;
  transform: translateX(-6px);
}

.solution-item:hover .solution-arrow {
  opacity: 1;
  transform: translateX(0);
}

/* ── Marketing Funnel ────────────────────────────────────────────────────── */
.marketing-section {
  background: #fff;
}

.funnel-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
  max-width: 560px;
  margin: 0 auto;
}

.funnel-step {
  width: 100%;
  background: linear-gradient(135deg, #eff6ff, #f0f9ff);
  border: 1px solid rgba(37, 99, 235, 0.12);
  border-radius: var(--radius);
  padding: 24px 32px;
  display: flex;
  align-items: center;
  gap: 20px;
  position: relative;
  transition: box-shadow 0.2s;

  &:hover {
    box-shadow: 0 4px 20px rgba(37, 99, 235, 0.1);
  }
}

.funnel-icon {
  font-size: 28px;
}

.funnel-label {
  font-size: 16px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 2px;
}

.funnel-desc {
  font-size: 13px;
  color: var(--text-secondary);
}

.funnel-arrow {
  position: absolute;
  bottom: -22px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 18px;
  color: var(--primary);
  z-index: 1;
  height: 24px;
  line-height: 24px;
}

.funnel-step + .funnel-step {
  margin-top: 24px;
}

/* ── Contact ─────────────────────────────────────────────────────────────── */
.contact-section {
  background: var(--bg-section);
}

.contact-wrapper {
  display: grid;
  grid-template-columns: 1fr 380px;
  gap: 64px;
  align-items: start;
}

.contact-form {
  background: #fff;
  padding: 40px;
  border-radius: var(--radius);
  border: 1px solid var(--border);

  .el-form-item__label {
    font-weight: 600;
    color: var(--text-primary);
  }
}

.submit-btn {
  width: 100% !important;
  background: var(--primary) !important;
  border-color: var(--primary) !important;
  font-size: 16px !important;
  font-weight: 600 !important;
  height: 52px !important;
  margin-top: 8px;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 28px;
  padding-top: 8px;
}

.contact-info-item {
  display: flex;
  gap: 16px;
  align-items: flex-start;
}

.contact-info-icon {
  font-size: 24px;
  width: 44px;
  height: 44px;
  background: rgba(37, 99, 235, 0.08);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.contact-info-label {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 4px;
}

.contact-info-value {
  font-size: 15px;
  font-weight: 500;
  color: var(--text-primary);
}

/* ── Footer ──────────────────────────────────────────────────────────────── */
.footer {
  background: var(--bg-dark);
  padding: 48px 0 24px;
}

.footer-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 40px;
  padding-bottom: 32px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.footer-brand {
  p {
    font-size: 13px;
    color: rgba(255, 255, 255, 0.35);
    margin-top: 8px;
  }
}

.footer-links {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
  a {
    font-size: 14px;
    color: rgba(255, 255, 255, 0.5);
    text-decoration: none;
    &:hover {
      color: rgba(255, 255, 255, 0.9);
    }
  }
}

.footer-bottom {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.25);
  flex-wrap: wrap;
  gap: 8px;
}

/* ── Responsive ──────────────────────────────────────────────────────────── */
@media (max-width: 900px) {
  .nav-links,
  .cta-nav-btn {
    display: none;
  }
  .mobile-menu-btn {
    display: flex;
  }

  .contact-wrapper {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}

@media (max-width: 600px) {
  .hero-stats {
    gap: 24px;
  }
  .stat-value {
    font-size: 22px;
  }
  .solution-item {
    padding: 20px 16px;
    gap: 12px;
  }
  .funnel-step {
    padding: 18px 20px;
  }
  .contact-form {
    padding: 24px;
  }
  .navbar-inner {
    padding: 0 16px;
  }
  .container {
    padding: 0 16px;
  }
  .footer-top {
    flex-direction: column;
  }
}
</style>
