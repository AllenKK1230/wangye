<template>
  <!-- 特性展示区域 -->
  <section id="features" class="py-24 bg-gray-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- 区域标题 -->
      <div class="text-center mb-16">
        <span class="inline-block px-4 py-2 bg-primary-100 text-primary-700 rounded-full text-sm font-medium mb-4">
          核心优势
        </span>
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">
          为什么选择我们
        </h2>
        <p class="text-gray-600 max-w-2xl mx-auto">
          我们提供全方位的数字化解决方案，帮助企业实现转型升级，提升竞争力
        </p>
      </div>

      <!-- 特性卡片网格 -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div 
          v-for="(feature, index) in features" 
          :key="feature.title"
          class="group bg-white rounded-2xl p-8 shadow-sm hover:shadow-xl transition-all duration-500 hover:-translate-y-2 cursor-pointer"
          :style="{ animationDelay: `${index * 0.1}s` }"
        >
          <!-- 图标容器 -->
          <div class="w-14 h-14 rounded-xl mb-6 flex items-center justify-center transition-transform duration-300 group-hover:scale-110 group-hover:rotate-3"
            :class="feature.bgColor">
            <component :is="feature.icon" class="w-7 h-7" :class="feature.iconColor" />
          </div>

          <!-- 标题 -->
          <h3 class="text-xl font-semibold text-gray-900 mb-3">
            {{ feature.title }}
          </h3>

          <!-- 描述 -->
          <p class="text-gray-600 mb-4">
            {{ feature.description }}
          </p>

          <!-- 了解更多链接 -->
          <a href="#" class="inline-flex items-center text-primary-600 font-medium hover:text-primary-700 transition-colors group/link">
            <span>了解更多</span>
            <svg class="w-5 h-5 ml-2 group-hover/link:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
            </svg>
          </a>
        </div>
      </div>

      <!-- 统计数据区域 -->
      <div class="mt-20 bg-gradient-to-r from-primary-600 to-primary-700 rounded-3xl p-8 md:p-12">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div v-for="stat in stats" :key="stat.label" class="text-white">
            <div class="text-4xl md:text-5xl font-bold mb-2">{{ stat.value }}</div>
            <div class="text-white/80">{{ stat.label }}</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { h } from 'vue'

// 特性数据接口
interface Feature {
  title: string
  description: string
  icon: () => ReturnType<typeof h>
  bgColor: string
  iconColor: string
}

// 特性数据
const features: Feature[] = [
  {
    title: '创新技术',
    description: '我们采用最前沿的技术栈，确保您的系统始终保持领先优势，满足未来发展需求。',
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M13 10V3L4 14h7v7l9-11h-7z' })
    ]),
    bgColor: 'bg-blue-100',
    iconColor: 'text-blue-600'
  },
  {
    title: '专业团队',
    description: '拥有十年以上行业经验的专业团队，为您提供最专业的咨询和技术服务。',
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z' })
    ]),
    bgColor: 'bg-purple-100',
    iconColor: 'text-purple-600'
  },
  {
    title: '定制方案',
    description: '根据您的业务需求，量身定制解决方案，确保最佳的业务匹配度和投资回报。',
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M4 5a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H5a1 1 0 01-1-1V5zM4 13a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H5a1 1 0 01-1-1v-6zM16 13a1 1 0 011-1h2a1 1 0 011 1v6a1 1 0 01-1 1h-2a1 1 0 01-1-1v-6z' })
    ]),
    bgColor: 'bg-green-100',
    iconColor: 'text-green-600'
  },
  {
    title: '安全可靠',
    description: '采用企业级安全架构，多层防护机制，确保您的数据和系统安全无忧。',
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z' })
    ]),
    bgColor: 'bg-red-100',
    iconColor: 'text-red-600'
  },
  {
    title: '持续支持',
    description: '提供7x24小时技术支持服务，确保您的业务运营不受任何影响。',
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z' })
    ]),
    bgColor: 'bg-yellow-100',
    iconColor: 'text-yellow-600'
  },
  {
    title: '快速交付',
    description: '高效的项目管理流程，确保项目按时、按质、按量交付，快速实现业务价值。',
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z' })
    ]),
    bgColor: 'bg-indigo-100',
    iconColor: 'text-indigo-600'
  }
]

// 统计数据
const stats = [
  { value: '500+', label: '服务客户' },
  { value: '1000+', label: '成功项目' },
  { value: '99.9%', label: '系统可用性' },
  { value: '24/7', label: '技术支持' }
]
</script>
