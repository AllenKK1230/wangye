<template>
  <!-- 主应用组件 -->
  <div class="min-h-screen bg-gray-50">
    <!-- 导航栏 -->
    <NavBar />
    
    <!-- Hero主视觉区域 -->
    <HeroSection />
    
    <!-- 特性展示 -->
    <Features />
    
    <!-- 关于我们 -->
    <About />
    
    <!-- 联系我们 -->
    <Contact />
    
    <!-- 页脚 -->
    <Footer />
  </div>
</template>

<script setup lang="ts">
// 导入所有组件
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import Features from './components/Features.vue'
import About from './components/About.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'
</script>

<style>
/* 全局样式已在style.css中定义 */
</style>
