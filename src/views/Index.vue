<template>
  <div class="page-container">
    <!-- 头部标题区域 -->
    <HeaderSection />
    
    <!-- 产品介绍区域 -->
    <ProductIntro />
    
    <!-- 数据特征展示区域 -->
    <DataFeatures />

    <!-- 作者画像展示区域 -->
    <AuthorProfile />
    
    <!-- 工作流程展示区域 -->
    <WorkflowSection />
    
    <!-- Multi-Agent架构展示 -->
    <AgentArchitecture />
    
    <!-- 演示区域 -->
    <DemoSection />
  </div>
</template>

<script setup lang="ts">
import HeaderSection from '@/components/HeaderSection.vue'
import ProductIntro from '@/components/ProductIntro.vue'
import DataFeatures from '@/components/DataFeatures.vue'
import WorkflowSection from '@/components/WorkflowSection.vue'
import AgentArchitecture from '@/components/AgentArchitecture.vue'
import DemoSection from '@/components/DemoSection.vue'
import AuthorProfile from '@/components/AuthorProfile.vue'
</script>

<style scoped>
.page-container {
  min-height: 100vh;
  width: 100%;
  overflow-x: hidden;
}
</style>