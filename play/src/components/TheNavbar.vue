<template>
  <header class="navbar" :class="{ 'navbar--scrolled': isScrolled }">
    <div class="navbar__container">
      <!-- Brand logo -->
      <a href="/" class="navbar__brand">
        <span class="brand-icon">⬡</span>
        <span class="brand-name">TechEdu</span>
      </a>

      <!-- Desktop navigation -->
      <nav class="navbar__menu" aria-label="主导航">
        <a
          v-for="item in menuItems"
          :key="item.key"
          :href="item.href"
          class="navbar__menu-item"
          :class="{ active: activeMenu === item.key }"
          @click.prevent="activeMenu = item.key"
        >
          {{ item.label }}
        </a>
      </nav>

      <!-- Desktop CTA -->
      <div class="navbar__actions">
        <el-button type="primary" size="small" class="navbar__cta">
          立即咨询
        </el-button>
      </div>

      <!-- Mobile hamburger -->
      <button
        class="navbar__hamburger"
        :class="{ open: drawerVisible }"
        :aria-label="drawerVisible ? '关闭菜单' : '打开菜单'"
        :aria-expanded="drawerVisible"
        @click="drawerVisible = true"
      >
        <span /><span /><span />
      </button>
    </div>

    <!-- Mobile drawer -->
    <el-drawer
      v-model="drawerVisible"
      direction="ltr"
      :size="280"
      class="mobile-drawer"
      title=""
      :with-header="false"
    >
      <div class="mobile-drawer__inner">
        <div class="mobile-drawer__brand">
          <span class="brand-icon">⬡</span>
          <span class="brand-name">TechEdu</span>
        </div>
        <nav class="mobile-nav" aria-label="移动导航">
          <a
            v-for="item in menuItems"
            :key="item.key"
            :href="item.href"
            class="mobile-nav__item"
            :class="{ active: activeMenu === item.key }"
            @click.prevent="onMobileItemClick(item.key)"
          >
            <span class="mobile-nav__icon">{{ item.icon }}</span>
            {{ item.label }}
          </a>
        </nav>
        <div class="mobile-drawer__footer">
          <el-button type="primary" class="mobile-cta" block
            >立即咨询</el-button
          >
        </div>
      </div>
    </el-drawer>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'

interface MenuItem {
  key: string
  label: string
  href: string
  icon: string
}

const menuItems: MenuItem[] = [
  { key: 'home', label: '首页', href: '#home', icon: '⌂' },
  { key: 'about', label: '关于我们', href: '#about', icon: '◈' },
  { key: 'products', label: '核心商业引擎', href: '#products', icon: '⚙' },
  {
    key: 'solutions',
    label: '高教行业解决方案',
    href: '#solutions',
    icon: '◉',
  },
  { key: 'marketing', label: '全链路营销闭环', href: '#marketing', icon: '⟳' },
  { key: 'contact', label: '联系我们', href: '#contact', icon: '✉' },
]

const activeMenu = ref<string>('home')
const drawerVisible = ref<boolean>(false)
const isScrolled = ref<boolean>(false)

function onMobileItemClick(key: string) {
  activeMenu.value = key
  drawerVisible.value = false
}

function onScroll() {
  isScrolled.value = window.scrollY > 20
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
})
</script>

<style lang="scss">
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: rgba(6, 9, 26, 0.75);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  border-bottom: 1px solid rgba(0, 210, 255, 0.1);
  transition:
    background 0.3s ease,
    box-shadow 0.3s ease;

  &--scrolled {
    background: rgba(6, 9, 26, 0.95);
    box-shadow: 0 2px 24px rgba(0, 210, 255, 0.12);
  }

  &__container {
    max-width: 1280px;
    margin: 0 auto;
    height: 72px;
    padding: 0 32px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
  }

  &__brand {
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
    flex-shrink: 0;

    .brand-icon {
      font-size: 28px;
      color: #00d2ff;
      filter: drop-shadow(0 0 8px rgba(0, 210, 255, 0.7));
      line-height: 1;
    }

    .brand-name {
      font-family:
        'PingFang SC', 'Helvetica Neue', Helvetica, Arial, sans-serif;
      font-size: 20px;
      font-weight: 700;
      letter-spacing: 0.04em;
      color: #fff;
      background: linear-gradient(90deg, #ffffff 0%, #00d2ff 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
  }

  &__menu {
    display: flex;
    align-items: center;
    gap: 4px;
    flex: 1;
    justify-content: center;

    @media (max-width: 900px) {
      display: none;
    }
  }

  &__menu-item {
    font-family: 'PingFang SC', 'Helvetica Neue', Helvetica, Arial, sans-serif;
    font-size: 14px;
    font-weight: 500;
    color: rgba(255, 255, 255, 0.75);
    text-decoration: none;
    padding: 6px 12px;
    border-radius: 6px;
    position: relative;
    transition:
      color 0.25s ease,
      background 0.25s ease;
    white-space: nowrap;
    letter-spacing: 0.02em;

    &::after {
      content: '';
      position: absolute;
      bottom: 2px;
      left: 50%;
      transform: translateX(-50%) scaleX(0);
      width: 60%;
      height: 2px;
      background: linear-gradient(90deg, #00d2ff, #7b2ff7);
      border-radius: 2px;
      transition: transform 0.3s ease;
    }

    &:hover,
    &.active {
      color: #00d2ff;
      background: rgba(0, 210, 255, 0.08);

      &::after {
        transform: translateX(-50%) scaleX(1);
      }
    }
  }

  &__actions {
    flex-shrink: 0;

    @media (max-width: 900px) {
      display: none;
    }

    .navbar__cta.el-button {
      background: linear-gradient(135deg, #00d2ff 0%, #7b2ff7 100%);
      border: none;
      color: #fff;
      font-weight: 600;
      padding: 8px 20px;
      border-radius: 20px;
      box-shadow: 0 0 14px rgba(0, 210, 255, 0.4);
      transition:
        box-shadow 0.3s ease,
        transform 0.2s ease;

      &:hover {
        box-shadow: 0 0 24px rgba(0, 210, 255, 0.7);
        transform: translateY(-1px);
      }
    }
  }

  &__hamburger {
    display: none;
    flex-direction: column;
    justify-content: center;
    gap: 5px;
    width: 38px;
    height: 38px;
    padding: 6px;
    background: rgba(0, 210, 255, 0.08);
    border: 1px solid rgba(0, 210, 255, 0.2);
    border-radius: 8px;
    cursor: pointer;
    transition: background 0.2s ease;

    @media (max-width: 900px) {
      display: flex;
    }

    span {
      display: block;
      width: 100%;
      height: 2px;
      background: #00d2ff;
      border-radius: 2px;
      transition:
        transform 0.3s ease,
        opacity 0.3s ease;
    }

    &.open {
      span:nth-child(1) {
        transform: rotate(45deg) translate(5px, 5px);
      }
      span:nth-child(2) {
        opacity: 0;
      }
      span:nth-child(3) {
        transform: rotate(-45deg) translate(5px, -5px);
      }
    }
  }
}

/* Mobile drawer overrides */
.mobile-drawer {
  .el-drawer {
    background: #06091a !important;
    border-right: 1px solid rgba(0, 210, 255, 0.15) !important;
  }

  .el-drawer__body {
    padding: 0 !important;
  }
}

.mobile-drawer__inner {
  height: 100%;
  display: flex;
  flex-direction: column;
  padding: 24px 20px;
}

.mobile-drawer__brand {
  display: flex;
  align-items: center;
  gap: 10px;
  padding-bottom: 24px;
  border-bottom: 1px solid rgba(0, 210, 255, 0.1);
  margin-bottom: 20px;

  .brand-icon {
    font-size: 28px;
    color: #00d2ff;
    filter: drop-shadow(0 0 8px rgba(0, 210, 255, 0.7));
  }

  .brand-name {
    font-size: 20px;
    font-weight: 700;
    background: linear-gradient(90deg, #ffffff 0%, #00d2ff 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.mobile-nav {
  display: flex;
  flex-direction: column;
  gap: 4px;
  flex: 1;

  &__item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px 16px;
    color: rgba(255, 255, 255, 0.75);
    text-decoration: none;
    font-size: 15px;
    font-weight: 500;
    border-radius: 10px;
    transition: all 0.2s ease;
    letter-spacing: 0.02em;

    &:hover,
    &.active {
      color: #00d2ff;
      background: rgba(0, 210, 255, 0.1);
    }
  }

  &__icon {
    font-size: 18px;
    width: 24px;
    text-align: center;
    color: #00d2ff;
    opacity: 0.7;
  }
}

.mobile-drawer__footer {
  padding-top: 20px;
  border-top: 1px solid rgba(0, 210, 255, 0.1);

  .mobile-cta.el-button {
    width: 100%;
    background: linear-gradient(135deg, #00d2ff 0%, #7b2ff7 100%);
    border: none;
    color: #fff;
    font-weight: 600;
    height: 46px;
    border-radius: 10px;
    font-size: 15px;
    box-shadow: 0 0 20px rgba(0, 210, 255, 0.3);
  }
}
</style>
