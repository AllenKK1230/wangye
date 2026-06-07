<template>
  <!-- Hero主视觉区域 -->
  <section id="hero" class="relative min-h-screen flex items-center overflow-hidden">
    <!-- 背景渐变层 -->
    <div class="absolute inset-0 bg-gradient-to-br from-primary-900 via-primary-700 to-primary-800"></div>
    
    <!-- 动态背景装饰 -->
    <div class="absolute inset-0 overflow-hidden">
      <div class="absolute top-1/4 -left-20 w-72 h-72 bg-accent-500/20 rounded-full blur-3xl animate-pulse"></div>
      <div class="absolute bottom-1/4 -right-20 w-96 h-96 bg-primary-400/20 rounded-full blur-3xl animate-pulse" style="animation-delay: 1s;"></div>
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] bg-primary-500/10 rounded-full blur-3xl"></div>
    </div>

    <!-- 网格背景 -->
    <div class="absolute inset-0 opacity-10">
      <div class="w-full h-full" style="background-image: linear-gradient(rgba(255,255,255,.1) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,.1) 1px, transparent 1px); background-size: 50px 50px;"></div>
    </div>

    <!-- 主要内容 -->
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-32">
      <div class="grid lg:grid-cols-2 gap-12 items-center">
        <!-- 文字内容 -->
        <div class="text-center lg:text-left">
          <!-- 标签 -->
          <div 
            class="inline-flex items-center px-4 py-2 bg-white/10 backdrop-blur-sm rounded-full text-white/90 text-sm font-medium mb-6"
            :class="{ 'animate-fade-in': isVisible }"
          >
            <span class="w-2 h-2 bg-accent-400 rounded-full mr-2 animate-pulse"></span>
            领先的科技创新企业
          </div>

          <!-- 标题 -->
          <h1 
            class="text-4xl sm:text-5xl lg:text-6xl font-bold text-white leading-tight mb-6"
            :class="{ 'animate-slide-up': isVisible }"
          >
            推动数字化转型<br />
            <span class="bg-gradient-to-r from-accent-400 to-accent-300 bg-clip-text text-transparent">
              引领未来科技
            </span>
          </h1>

          <!-- 副标题 -->
          <p 
            class="text-lg text-white/80 mb-8 max-w-xl mx-auto lg:mx-0"
            :class="{ 'animate-slide-up': isVisible }"
            style="animation-delay: 0.2s;"
          >
            我们专注于为企业提供创新的数字化解决方案，助力您的业务腾飞。
            通过前沿技术和卓越服务，我们帮助客户在数字时代保持竞争优势。
          </p>

          <!-- CTA按钮 -->
          <div 
            class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start"
            :class="{ 'animate-slide-up': isVisible }"
            style="animation-delay: 0.4s;"
          >
            <button class="group px-8 py-4 bg-accent-500 text-white font-semibold rounded-full hover:bg-accent-600 transition-all duration-300 hover:scale-105 hover:shadow-xl flex items-center justify-center">
              <span>开始探索</span>
              <svg class="w-5 h-5 ml-2 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
              </svg>
            </button>
            <button class="px-8 py-4 bg-white/10 backdrop-blur-sm text-white font-semibold rounded-full hover:bg-white/20 transition-all duration-300 border border-white/20">
              了解更多
            </button>
          </div>

          <!-- 统计数据 -->
          <div 
            class="grid grid-cols-3 gap-6 mt-12 pt-12 border-t border-white/10"
            :class="{ 'animate-fade-in': isVisible }"
            style="animation-delay: 0.6s;"
          >
            <div class="text-center">
              <div class="text-3xl font-bold text-white">500+</div>
              <div class="text-sm text-white/60 mt-1">服务客户</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-white">10年</div>
              <div class="text-sm text-white/60 mt-1">行业经验</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-white">98%</div>
              <div class="text-sm text-white/60 mt-1">客户满意度</div>
            </div>
          </div>
        </div>

        <!-- 图片展示区域 -->
        <div 
          class="relative"
          :class="{ 'animate-fade-in': isVisible }"
          style="animation-delay: 0.3s;"
        >
          <div class="relative z-10">
            <img 
              src="https://neeko-copilot.bytedance.net/api/text_to_image?prompt=modern%20technology%20concept%20with%20digital%20data%20flow%20and%20abstract%20geometric%20shapes%20in%20blue%20and%20orange%20colors%20professional%20clean%20design&image_size=landscape_16_9"
              alt="科技创新"
              class="w-full h-auto rounded-2xl shadow-2xl"
            />
          </div>
          <!-- 浮动卡片 -->
          <div class="absolute -bottom-6 -left-6 bg-white rounded-xl p-4 shadow-xl animate-bounce-slow">
            <div class="flex items-center space-x-3">
              <div class="w-10 h-10 bg-green-100 rounded-full flex items-center justify-center">
                <svg class="w-5 h-5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
              </div>
              <div>
                <div class="text-sm font-semibold text-gray-800">项目完成</div>
                <div class="text-xs text-gray-500">刚刚完成第500个项目</div>
              </div>
            </div>
          </div>
          <!-- 进度卡片 -->
          <div class="absolute -top-4 -right-4 bg-white rounded-xl p-4 shadow-xl">
            <div class="text-sm text-gray-500 mb-2">项目进度</div>
            <div class="w-32 h-2 bg-gray-100 rounded-full overflow-hidden">
              <div class="h-full bg-gradient-to-r from-primary-500 to-accent-500 rounded-full" style="width: 85%;"></div>
            </div>
            <div class="text-xs text-gray-500 mt-1">85% 完成</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 向下滚动指示 -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 animate-bounce">
      <a href="#features" class="flex flex-col items-center text-white/60 hover:text-white transition-colors">
        <span class="text-sm mb-2">向下滚动</span>
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
        </svg>
      </a>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

// 可见性状态，用于触发动画
const isVisible = ref(false)

// 组件挂载后显示动画
onMounted(() => {
  setTimeout(() => {
    isVisible.value = true
  }, 100)
})
</script>
