<template>
  <div id="app">
    <HeaderSection />
    <ProductIntro />
    <WorkflowSection />
    <DataFeatures />
    <AuthorProfile />
    <AgentArchitecture />
    <DemoSection />
  </div>
</template>

<script setup lang="ts">
import HeaderSection from './components/HeaderSection.vue'
import ProductIntro from './components/ProductIntro.vue'
import WorkflowSection from './components/WorkflowSection.vue'
import DataFeatures from './components/DataFeatures.vue'
import AuthorProfile from './components/AuthorProfile.vue'
import AgentArchitecture from './components/AgentArchitecture.vue'
import DemoSection from './components/DemoSection.vue'
</script>

<style>
#app {
  min-height: 100vh;
  width: 100%;
}
</style>