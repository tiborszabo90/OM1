<script setup>
import { ref, provide } from 'vue'
import Sidebar from './components/Sidebar.vue'
import HeroSection from './components/HeroSection.vue'
import CampaignList from './components/CampaignList.vue'
import CroAgentChat from './components/CroAgentChat.vue'

const domains = [
  { name: 'reflexshop.hu', initial: 'R' },
  { name: 'myshop.com', initial: 'M' },
  { name: 'webstore.eu', initial: 'W' },
  { name: 'example.org', initial: 'E' },
]

const selectedDomain = ref(domains[0])
const showCroAgent = ref(false)
const croAgentPrompt = ref('')

const openCroAgent = (prompt) => {
  croAgentPrompt.value = prompt
  showCroAgent.value = true
}

const closeCroAgent = () => {
  showCroAgent.value = false
  croAgentPrompt.value = ''
}

const goToHome = () => {
  showCroAgent.value = false
  croAgentPrompt.value = ''
}

provide('domains', domains)
provide('selectedDomain', selectedDomain)
provide('openCroAgent', openCroAgent)
provide('goToHome', goToHome)
</script>

<template>
  <div class="min-h-screen bg-white flex">
    <!-- Sidebar -->
    <Sidebar />

    <!-- Main content -->
    <main :class="['flex-1', showCroAgent ? 'overflow-hidden h-screen pl-10 pr-2' : 'overflow-auto pt-4 px-10']">
      <!-- CRO Agent fullscreen view -->
      <CroAgentChat
        v-if="showCroAgent"
        :visible="showCroAgent"
        :initial-prompt="croAgentPrompt"
        @close="closeCroAgent"
      />

      <!-- Default content -->
      <div v-else>
        <!-- Hero section with AI prompt -->
        <HeroSection />

        <!-- Campaign list -->
        <CampaignList />
      </div>
    </main>
  </div>
</template>
