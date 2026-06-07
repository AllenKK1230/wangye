<template>
  <!-- 联系我们区域 -->
  <section id="contact" class="py-24 bg-gray-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- 区域标题 -->
      <div class="text-center mb-16">
        <span class="inline-block px-4 py-2 bg-primary-100 text-primary-700 rounded-full text-sm font-medium mb-4">
          联系我们
        </span>
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">
          与我们取得联系
        </h2>
        <p class="text-gray-600 max-w-2xl mx-auto">
          无论您有任何问题或需求，我们都随时准备为您提供帮助
        </p>
      </div>

      <div class="grid lg:grid-cols-5 gap-12">
        <!-- 联系信息 -->
        <div class="lg:col-span-2 space-y-8">
          <!-- 公司信息卡片 -->
          <div class="bg-white rounded-2xl p-8 shadow-sm">
            <h3 class="text-xl font-semibold text-gray-900 mb-6">联系信息</h3>
            
            <div class="space-y-6">
              <!-- 地址 -->
              <div class="flex items-start space-x-4">
                <div class="w-10 h-10 rounded-lg bg-primary-100 flex items-center justify-center flex-shrink-0">
                  <svg class="w-5 h-5 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                </div>
                <div>
                  <div class="font-medium text-gray-900">地址</div>
                  <div class="text-gray-500">北京市朝阳区科技园区创新大厦A座18层</div>
                </div>
              </div>

              <!-- 电话 -->
              <div class="flex items-start space-x-4">
                <div class="w-10 h-10 rounded-lg bg-accent-100 flex items-center justify-center flex-shrink-0">
                  <svg class="w-5 h-5 text-accent-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                  </svg>
                </div>
                <div>
                  <div class="font-medium text-gray-900">电话</div>
                  <div class="text-gray-500">400-888-8888</div>
                </div>
              </div>

              <!-- 邮箱 -->
              <div class="flex items-start space-x-4">
                <div class="w-10 h-10 rounded-lg bg-green-100 flex items-center justify-center flex-shrink-0">
                  <svg class="w-5 h-5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                </div>
                <div>
                  <div class="font-medium text-gray-900">邮箱</div>
                  <div class="text-gray-500">contact@xiandaikeji.com</div>
                </div>
              </div>

              <!-- 工作时间 -->
              <div class="flex items-start space-x-4">
                <div class="w-10 h-10 rounded-lg bg-purple-100 flex items-center justify-center flex-shrink-0">
                  <svg class="w-5 h-5 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
                <div>
                  <div class="font-medium text-gray-900">工作时间</div>
                  <div class="text-gray-500">周一至周五 9:00-18:00</div>
                </div>
              </div>
            </div>
          </div>

          <!-- 社交媒体 -->
          <div class="bg-white rounded-2xl p-8 shadow-sm">
            <h3 class="text-xl font-semibold text-gray-900 mb-4">关注我们</h3>
            <div class="flex space-x-4">
              <a href="#" class="w-10 h-10 rounded-lg bg-gray-100 flex items-center justify-center hover:bg-primary-100 hover:text-primary-600 transition-colors">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
                </svg>
              </a>
              <a href="#" class="w-10 h-10 rounded-lg bg-gray-100 flex items-center justify-center hover:bg-green-100 hover:text-green-600 transition-colors">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M8.691 2.188C3.891 2.188 0 5.476 0 9.53c0 2.212 1.17 4.203 3.002 5.55a.59.59 0 01.213.665l-.39 1.48c-.019.07-.048.141-.048.213 0 .163.13.295.29.295a.326.326 0 00.167-.054l1.903-1.114a.864.864 0 01.717-.098 10.16 10.16 0 002.837.403c4.801 0 8.692-3.29 8.692-7.342 0-4.053-3.89-7.332-8.692-7.332z"/>
                </svg>
              </a>
              <a href="#" class="w-10 h-10 rounded-lg bg-gray-100 flex items-center justify-center hover:bg-red-100 hover:text-red-600 transition-colors">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/>
                </svg>
              </a>
              <a href="#" class="w-10 h-10 rounded-lg bg-gray-100 flex items-center justify-center hover:bg-blue-100 hover:text-blue-600 transition-colors">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                </svg>
              </a>
            </div>
          </div>
        </div>

        <!-- 联系表单 -->
        <div class="lg:col-span-3">
          <div class="bg-white rounded-2xl p-8 shadow-sm">
            <h3 class="text-xl font-semibold text-gray-900 mb-6">发送消息</h3>
            
            <form @submit.prevent="handleSubmit" class="space-y-6">
              <!-- 姓名 -->
              <div class="grid md:grid-cols-2 gap-6">
                <div>
                  <label for="name" class="block text-sm font-medium text-gray-700 mb-2">姓名</label>
                  <input 
                    id="name"
                    v-model="form.name"
                    type="text"
                    required
                    class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all outline-none"
                    placeholder="请输入您的姓名"
                  />
                </div>
                <div>
                  <label for="email" class="block text-sm font-medium text-gray-700 mb-2">邮箱</label>
                  <input 
                    id="email"
                    v-model="form.email"
                    type="email"
                    required
                    class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all outline-none"
                    placeholder="请输入您的邮箱"
                  />
                </div>
              </div>

              <!-- 电话 -->
              <div>
                <label for="phone" class="block text-sm font-medium text-gray-700 mb-2">电话</label>
                <input 
                  id="phone"
                  v-model="form.phone"
                  type="tel"
                  class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all outline-none"
                  placeholder="请输入您的电话号码"
                />
              </div>

              <!-- 主题 -->
              <div>
                <label for="subject" class="block text-sm font-medium text-gray-700 mb-2">主题</label>
                <select 
                  id="subject"
                  v-model="form.subject"
                  required
                  class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all outline-none bg-white"
                >
                  <option value="">请选择咨询主题</option>
                  <option value="咨询服务">咨询服务</option>
                  <option value="技术支持">技术支持</option>
                  <option value="商务合作">商务合作</option>
                  <option value="其他">其他</option>
                </select>
              </div>

              <!-- 消息内容 -->
              <div>
                <label for="message" class="block text-sm font-medium text-gray-700 mb-2">消息内容</label>
                <textarea 
                  id="message"
                  v-model="form.message"
                  rows="5"
                  required
                  class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all outline-none resize-none"
                  placeholder="请输入您的消息内容..."
                ></textarea>
              </div>

              <!-- 提交按钮 -->
              <button 
                type="submit"
                :disabled="isSubmitting"
                class="w-full px-8 py-4 bg-primary-600 text-white font-semibold rounded-xl hover:bg-primary-700 transition-all duration-300 hover:scale-[1.02] hover:shadow-lg disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:scale-100 flex items-center justify-center"
              >
                <svg v-if="isSubmitting" class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                </svg>
                <span>{{ isSubmitting ? '发送中...' : '发送消息' }}</span>
              </button>
            </form>

            <!-- 成功提示 -->
            <div 
              v-if="submitSuccess"
              class="mt-6 p-4 bg-green-50 border border-green-200 rounded-xl flex items-center space-x-3"
            >
              <div class="w-10 h-10 rounded-full bg-green-100 flex items-center justify-center">
                <svg class="w-5 h-5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
              </div>
              <div>
                <div class="font-medium text-green-800">消息发送成功！</div>
                <div class="text-sm text-green-600">我们会尽快与您联系。</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'

// 表单数据接口
interface FormData {
  name: string
  email: string
  phone: string
  subject: string
  message: string
}

// 表单数据
const form = reactive<FormData>({
  name: '',
  email: '',
  phone: '',
  subject: '',
  message: ''
})

// 提交状态
const isSubmitting = ref(false)
const submitSuccess = ref(false)

// 表单提交处理
const handleSubmit = async () => {
  isSubmitting.value = true
  
  await new Promise(resolve => setTimeout(resolve, 1500))
  
  isSubmitting.value = false
  submitSuccess.value = true
  
  // 重置表单
  form.name = ''
  form.email = ''
  form.phone = ''
  form.subject = ''
  form.message = ''
  
  // 3秒后隐藏成功提示
  setTimeout(() => {
    submitSuccess.value = false
  }, 3000)
}
</script>
