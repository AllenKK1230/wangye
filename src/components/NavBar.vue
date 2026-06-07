<template>
  <!-- 导航栏组件 -->
  <nav 
    class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
    :class="isScrolled ? 'bg-white/95 shadow-lg backdrop-blur-sm' : 'bg-transparent'"
  >
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 md:h-20">
        <!-- Logo区域 -->
        <div class="flex items-center space-x-2">
          <div class="w-10 h-10 bg-gradient-to-br from-primary-500 to-accent-500 rounded-xl flex items-center justify-center">
            <span class="text-white font-bold text-xl">M</span>
          </div>
          <span 
            class="text-xl font-bold transition-colors duration-300"
            :class="isScrolled ? 'text-primary-700' : 'text-white'"
          >
            现代科技
          </span>
        </div>

        <!-- 桌面端导航链接 -->
        <div class="hidden md:flex items-center space-x-8">
          <a 
            v-for="item in navItems" 
            :key="item.href"
            :href="item.href"
            class="text-sm font-medium transition-all duration-300 hover:scale-105"
            :class="isScrolled ? 'text-gray-700 hover:text-primary-600' : 'text-white/90 hover:text-white'"
          >
            {{ item.label }}
          </a>
        </div>

        <!-- 桌面端CTA按钮 -->
        <div class="hidden md:block">
          <button class="px-6 py-2.5 bg-accent-500 text-white font-medium rounded-full hover:bg-accent-600 transition-all duration-300 hover:scale-105 hover:shadow-lg">
            立即联系
          </button>
        </div>

        <!-- 移动端菜单按钮 -->
        <button 
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          class="md:hidden p-2 rounded-lg transition-colors"
          :class="isScrolled ? 'text-gray-700 hover:bg-gray-100' : 'text-white hover:bg-white/10'"
        >
          <svg v-if="!isMobileMenuOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- 移动端菜单 -->
    <div 
      v-show="isMobileMenuOpen"
      class="md:hidden bg-white border-t border-gray-100 shadow-lg"
    >
      <div class="px-4 py-4 space-y-3">
        <a 
          v-for="item in navItems" 
          :key="item.href"
          :href="item.href"
          @click="isMobileMenuOpen = false"
          class="block px-4 py-3 text-gray-700 font-medium rounded-lg hover:bg-gray-50 transition-colors"
        >
          {{ item.label }}
        </a>
        <button class="w-full px-4 py-3 bg-accent-500 text-white font-medium rounded-lg hover:bg-accent-600 transition-colors">
          立即联系
        </button>
      </div>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

// 导航栏状态
const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

// 导航链接数据
const navItems = [
  { label: '首页', href: '#hero' },
  { label: '特性', href: '#features' },
  { label: '关于我们', href: '#about' },
  { label: '联系我们', href: '#contact' },
]

// 监听滚动事件，改变导航栏样式
const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

// 组件挂载时添加滚动监听
onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

// 组件卸载时移除滚动监听
onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>
