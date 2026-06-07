<template>
  <!-- 关于我们区域 -->
  <section id="about" class="py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-2 gap-16 items-center">
        <!-- 图片区域 -->
        <div class="relative">
          <!-- 主图片 -->
          <div class="relative z-10">
            <img 
              src="https://neeko-copilot.bytedance.net/api/text_to_image?prompt=modern%20office%20workspace%20with%20team%20collaboration%20professional%20environment%20clean%20design&image_size=portrait_4_3"
              alt="关于我们"
              class="w-full h-auto rounded-2xl shadow-xl"
            />
          </div>
          
          <!-- 装饰元素 -->
          <div class="absolute -bottom-8 -right-8 w-48 h-48 bg-accent-100 rounded-full -z-10"></div>
          <div class="absolute -top-8 -left-8 w-32 h-32 bg-primary-100 rounded-full -z-10"></div>

          <!-- 团队信息卡片 -->
          <div class="absolute -bottom-6 left-6 bg-white rounded-xl p-4 shadow-xl">
            <div class="flex items-center space-x-4">
              <div class="flex -space-x-3">
                <div class="w-10 h-10 rounded-full bg-gradient-to-br from-primary-400 to-primary-600 border-2 border-white"></div>
                <div class="w-10 h-10 rounded-full bg-gradient-to-br from-accent-400 to-accent-600 border-2 border-white"></div>
                <div class="w-10 h-10 rounded-full bg-gradient-to-br from-green-400 to-green-600 border-2 border-white"></div>
              </div>
              <div>
                <div class="text-sm font-semibold text-gray-800">50+ 专业团队</div>
                <div class="text-xs text-gray-500">平均10年行业经验</div>
              </div>
            </div>
          </div>
        </div>

        <!-- 文字内容区域 -->
        <div>
          <!-- 标签 -->
          <span class="inline-block px-4 py-2 bg-accent-100 text-accent-700 rounded-full text-sm font-medium mb-4">
            关于我们
          </span>

          <!-- 标题 -->
          <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6">
            致力于推动企业<br />数字化转型
          </h2>

          <!-- 描述 -->
          <p class="text-gray-600 mb-6 leading-relaxed">
            现代科技成立于2015年，是一家专注于企业数字化转型的科技服务公司。我们汇聚了行业顶尖的技术人才和管理专家，致力于为客户提供全方位的数字化解决方案。
          </p>
          <p class="text-gray-600 mb-8 leading-relaxed">
            十年来，我们已经服务了超过500家企业客户，涵盖金融、制造、零售、医疗等多个行业。我们深知每个企业都有独特的需求和挑战，因此我们提供定制化的解决方案，帮助客户实现业务增长和效率提升。
          </p>

          <!-- 核心价值观 -->
          <div class="grid grid-cols-2 gap-4 mb-8">
            <div v-for="value in coreValues" :key="value.title" class="flex items-start space-x-3">
              <div class="w-8 h-8 rounded-lg bg-primary-100 flex items-center justify-center flex-shrink-0">
                <svg class="w-4 h-4 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
              </div>
              <div>
                <div class="font-semibold text-gray-900 text-sm">{{ value.title }}</div>
                <div class="text-gray-500 text-xs">{{ value.description }}</div>
              </div>
            </div>
          </div>

          <!-- CTA按钮 -->
          <button class="px-8 py-4 bg-primary-600 text-white font-semibold rounded-full hover:bg-primary-700 transition-all duration-300 hover:scale-105 hover:shadow-lg flex items-center">
            <span>了解更多</span>
            <svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3" />
            </svg>
          </button>
        </div>
      </div>

      <!-- 合作伙伴区域 -->
      <div class="mt-24">
        <div class="text-center mb-12">
          <h3 class="text-xl font-semibold text-gray-900 mb-2">信赖我们的合作伙伴</h3>
          <p class="text-gray-500">众多知名企业选择与我们合作</p>
        </div>
        <div class="flex flex-wrap justify-center items-center gap-12 opacity-60 grayscale hover:grayscale-0 transition-all duration-300">
          <div v-for="partner in partners" :key="partner" class="text-2xl font-bold text-gray-400">
            {{ partner }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
// 核心价值观数据
const coreValues = [
  { title: '创新驱动', description: '持续创新' },
  { title: '客户至上', description: '客户优先' },
  { title: '专业服务', description: '卓越品质' },
  { title: '诚信合作', description: '诚实守信' }
]

// 合作伙伴数据
const partners = ['华为', '腾讯', '阿里巴巴', '百度', '京东', '小米']
</script>
