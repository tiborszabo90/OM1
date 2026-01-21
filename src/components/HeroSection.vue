<script setup>
import { ref, inject, onMounted, onUnmounted, computed } from 'vue'

const promptText = ref('')

// Typewriter animation for placeholder
const suggestions = [
  'to boost conversions',
  'to reduce cart abandonment',
  'to personalize campaigns',
  'to grow your email list',
  'to increase average order value',
  'to create Black Friday campaigns',
]

const currentSuggestionIndex = ref(0)
const displayedSuggestion = ref('')
const isTyping = ref(true)
let animationInterval = null

const staticPlaceholder = 'Ask OptiMonk '
const dots = '...'

const startTypewriterAnimation = () => {
  const currentSuggestion = suggestions[currentSuggestionIndex.value] + dots
  let charIndex = 0
  let isDeleting = false

  animationInterval = setInterval(() => {
    if (!isDeleting) {
      // Typing
      if (charIndex <= currentSuggestion.length) {
        displayedSuggestion.value = currentSuggestion.substring(0, charIndex)
        charIndex++
      } else {
        // Pause at end before deleting
        setTimeout(() => {
          isDeleting = true
        }, 1200)
      }
    } else {
      // Deleting
      if (charIndex > 0) {
        charIndex--
        displayedSuggestion.value = currentSuggestion.substring(0, charIndex)
      } else {
        // Move to next suggestion
        isDeleting = false
        currentSuggestionIndex.value = (currentSuggestionIndex.value + 1) % suggestions.length
        clearInterval(animationInterval)
        startTypewriterAnimation()
      }
    }
  }, isDeleting ? 30 : 50)
}

const fullPlaceholder = computed(() => {
  return staticPlaceholder + displayedSuggestion.value
})

// Animated chaotic gradient background
const animationTime = ref(0)
let gradientInterval = null

// Helper function to rotate a point around center (50%, 50%)
const rotatePoint = (x, y, angle) => {
  const rad = angle * Math.PI / 180
  const cx = 50, cy = 50
  const cos = Math.cos(rad)
  const sin = Math.sin(rad)
  const nx = cos * (x - cx) - sin * (y - cy) + cx
  const ny = sin * (x - cx) + cos * (y - cy) + cy
  return { x: nx, y: ny }
}

// Blob style with individually rotating blob positions
const blobStyle = computed(() => {
  const t = animationTime.value

  // Global rotation angle (slow)
  const rotation = t * 3

  // Base positions for 4 blobs - at the edges, not in center
  // Left edge blob (purple)
  const baseX1 = -15 + Math.sin(t * 0.5) * 10
  const baseY1 = 30 + Math.cos(t * 0.4) * 40
  // Right edge blob (orange)
  const baseX2 = 115 + Math.sin(t * 0.6 + 2) * 10
  const baseY2 = 70 + Math.cos(t * 0.5 + 1) * 40
  // Top edge blob (purple)
  const baseX3 = 30 + Math.sin(t * 0.4 + 3) * 30
  const baseY3 = -20 + Math.cos(t * 0.3 + 2) * 10
  // Bottom edge blob (orange)
  const baseX4 = 70 + Math.sin(t * 0.5 + 1) * 30
  const baseY4 = 120 + Math.cos(t * 0.4 + 3) * 10

  // Rotate each blob position around center
  const p1 = rotatePoint(baseX1, baseY1, rotation)
  const p2 = rotatePoint(baseX2, baseY2, rotation)
  const p3 = rotatePoint(baseX3, baseY3, rotation)
  const p4 = rotatePoint(baseX4, baseY4, rotation)

  // Morphing blob shapes - tall narrow blobs (bigger)
  const w1 = 50 + Math.sin(t * 0.23) * 12 + Math.cos(t * 0.37 + 1) * 8 + Math.sin(t * 0.71 + 2) * 6
  const h1 = 140 + Math.cos(t * 0.31 + 2) * 35 + Math.sin(t * 0.53) * 25 + Math.cos(t * 0.67 + 1) * 20
  const w2 = 52 + Math.sin(t * 0.29 + 1) * 14 + Math.cos(t * 0.41 + 2) * 8 + Math.sin(t * 0.59) * 6
  const h2 = 145 + Math.cos(t * 0.37) * 30 + Math.sin(t * 0.47 + 1) * 28 + Math.cos(t * 0.73 + 3) * 20
  const w3 = 55 + Math.sin(t * 0.19 + 2) * 14 + Math.cos(t * 0.43) * 10 + Math.sin(t * 0.61 + 1) * 8
  const h3 = 142 + Math.cos(t * 0.27 + 1) * 38 + Math.sin(t * 0.51 + 2) * 25 + Math.cos(t * 0.79) * 20
  const w4 = 48 + Math.sin(t * 0.33 + 3) * 12 + Math.cos(t * 0.49 + 1) * 8 + Math.sin(t * 0.69 + 2) * 6
  const h4 = 138 + Math.cos(t * 0.21 + 2) * 35 + Math.sin(t * 0.57) * 25 + Math.cos(t * 0.83 + 1) * 22

  return {
    background: `
      radial-gradient(ellipse ${w1}% ${h1}% at ${p1.x}% ${p1.y}%, rgba(132, 68, 225, 0.4) 0%, transparent 55%),
      radial-gradient(ellipse ${w2}% ${h2}% at ${p2.x}% ${p2.y}%, rgba(237, 90, 41, 0.45) 0%, transparent 55%),
      radial-gradient(ellipse ${w3}% ${h3}% at ${p3.x}% ${p3.y}%, rgba(132, 68, 225, 0.35) 0%, transparent 50%),
      radial-gradient(ellipse ${w4}% ${h4}% at ${p4.x}% ${p4.y}%, rgba(237, 90, 41, 0.4) 0%, transparent 50%)
    `
  }
})

// Base gradient for background
const baseGradientStyle = computed(() => {
  return {
    background: 'linear-gradient(135deg, rgba(255, 247, 242, 1) 0%, rgba(255, 240, 245, 1) 100%)'
  }
})

onMounted(() => {
  startTypewriterAnimation()

  // Start chaotic gradient animation
  gradientInterval = setInterval(() => {
    animationTime.value += 0.02
  }, 50)
})

onUnmounted(() => {
  if (animationInterval) {
    clearInterval(animationInterval)
  }
  if (gradientInterval) {
    clearInterval(gradientInterval)
  }
})
const selectedDomain = inject('selectedDomain')
const openCroAgent = inject('openCroAgent')

const submitPrompt = () => {
  if (!promptText.value.trim()) return
  openCroAgent(promptText.value)
  promptText.value = ''
}
const domains = inject('domains')
const isDomainDropdownOpen = ref(false)

const toggleDomainDropdown = () => {
  isDomainDropdownOpen.value = !isDomainDropdownOpen.value
}

const selectDomain = (domain) => {
  selectedDomain.value = domain
  isDomainDropdownOpen.value = false
}

const selectExample = (prompt) => {
  promptText.value = prompt
}

const exampleButtons = [
  { icon: 'uil-plus', label: 'Create a popup', prompt: 'I want to create a new popup' },
  { icon: 'uil-chart-line', label: 'Boost submit rate', prompt: 'I want to boost submit rate on my campaigns', flowType: 'boost_submit_rate' },
  { icon: 'uil-shopping-cart', label: 'Stop cart abandonment', prompt: 'I want to reduce cart abandonment and recover more lost sales on my website' },
  { icon: 'uil-ellipsis-h', label: 'More', isMore: true },
]

const moreOptions = [
  { icon: 'uil-user', label: 'Personalize your campaign', prompt: 'I want to personalize my campaigns for different visitor segments' },
  { icon: 'uil-tag-alt', label: 'Black Friday 2026', prompt: 'I want to create high-converting Black Friday campaigns for 2026' },
]

const isMoreDropdownOpen = ref(false)

const toggleMoreDropdown = () => {
  isMoreDropdownOpen.value = !isMoreDropdownOpen.value
}

const selectMoreOption = (option) => {
  selectExample(option.prompt)
  isMoreDropdownOpen.value = false
}

const boostCards = [
  {
    title: 'Black Friday 2026 -  returning visitors',
    rate: '0.52%',
    average: '2.35%',
    label: 'conversion rate'
  },
  {
    title: 'Product reco - Spain visitors',
    rate: '0.37%',
    average: '3.65%',
    label: 'conv. rate'
  },
  {
    title: 'Lucky wheel - "tarsasjatekok" landing',
    rate: '0.23%',
    average: '5.13%',
    label: 'conv. rate'
  },
]

const suggestionCards = [
  {
    icon: 'uil-lightbulb-alt',
    iconColor: '#ED5A29',
    title: 'Boost submit rate',
    description: '3 campaigns need attention',
    prompt: 'I want to boost submit rate on my campaigns'
  },
  {
    icon: 'uil-shopping-cart',
    iconColor: '#8444E1',
    title: 'Stop cart abandonment',
    description: 'Recover lost sales',
    prompt: 'I want to reduce cart abandonment and recover more lost sales'
  },
  {
    icon: 'uil-users-alt',
    iconColor: '#2CC896',
    title: 'Grow your audience',
    description: 'Build your email list faster',
    prompt: 'I want to grow my email list and audience'
  },
  {
    icon: 'uil-chart-growth',
    iconColor: '#DC0070',
    title: 'Increase AOV',
    description: 'Boost average order value',
    prompt: 'I want to increase average order value on my store'
  },
]
</script>

<template>
  <div class="relative overflow-hidden rounded-2xl mb-8" :style="baseGradientStyle">
    <!-- Blobs layer - positions rotate mathematically, no container rotation -->
    <div class="absolute inset-0 pointer-events-none" :style="blobStyle"></div>
    <!-- Grain overlay - light colored grains -->
    <div class="absolute inset-0 opacity-[0.6] pointer-events-none" style="background-image: url('data:image/svg+xml,%3Csvg viewBox=%270 0 1024 1024%27 xmlns=%27http://www.w3.org/2000/svg%27%3E%3Cfilter id=%27noise%27%3E%3CfeTurbulence type=%27fractalNoise%27 baseFrequency=%272%27 numOctaves=%278%27 stitchTiles=%27stitch%27/%3E%3CfeColorMatrix type=%27matrix%27 values=%271 0 0 0 1 0 1 0 0 0.969 0 0 1 0 0.949 0 0 0 1 0%27/%3E%3C/filter%3E%3Crect width=%27100%25%27 height=%27100%25%27 filter=%27url(%23noise)%27/%3E%3C/svg%3E');"></div>
    <div class="p-8 pb-10 relative z-10">
      <!-- Site selector -->
      <div class="flex justify-center mb-5 relative">
        <button
          @click="toggleDomainDropdown"
          class="flex items-center gap-2 px-3 py-1.5 bg-white rounded-full text-[13px] border border-gray-100 hover:border-gray-200 transition-colors"
        >
          <div class="w-5 h-5 rounded-full flex items-center justify-center" style="background-color: #DC0070;">
            <span class="text-white text-[10px] font-semibold">{{ selectedDomain?.initial }}</span>
          </div>
          <span class="text-gray-700">{{ selectedDomain?.name }}</span>
          <i :class="['uil', isDomainDropdownOpen ? 'uil-angle-up' : 'uil-angle-down', 'text-gray-400 transition-transform']" style="font-size: 18px;"></i>
        </button>

        <!-- Domain dropdown -->
        <div v-if="isDomainDropdownOpen" class="absolute top-full mt-2 bg-white rounded-lg border border-gray-100 py-1 z-10 min-w-[180px]">
          <button
            v-for="domain in domains.filter(d => d.name !== selectedDomain.name)"
            :key="domain.name"
            @click="selectDomain(domain)"
            class="flex items-center gap-2 w-full px-3 py-2 text-sm text-gray-600 hover:bg-gray-100 transition-colors"
          >
            <div class="w-5 h-5 rounded-full border border-gray-300 flex items-center justify-center shrink-0">
              <span class="text-gray-500 text-[10px] font-semibold">{{ domain.initial }}</span>
            </div>
            <span>{{ domain.name }}</span>
          </button>
        </div>
      </div>

      <!-- Greeting -->
      <h1 class="text-[22px] font-medium text-center text-gray-800 mb-5">
        Hi Attila, what do you want to do?
      </h1>

      <!-- AI Input -->
      <div class="max-w-3xl mx-auto mb-5">
        <div class="bg-white rounded-xl border border-gray-100 relative">
          <textarea
            v-model="promptText"
            :placeholder="fullPlaceholder"
            class="w-full resize-none border-none outline-none text-gray-600 placeholder-gray-400 text-[13px] p-4 pr-12 min-h-[100px] rounded-xl"
          ></textarea>
          <button
            @click="submitPrompt"
            :disabled="!promptText.trim()"
            class="absolute right-2 bottom-2 w-7 h-7 flex items-center justify-center transition-colors"
            :style="{ backgroundColor: promptText.trim() ? '#ED5A29' : '#F1F2F4', borderRadius: '4px' }"
            @mouseover="$event.currentTarget.style.backgroundColor = promptText.trim() ? '#d94f23' : '#F1F2F4'"
            @mouseout="$event.currentTarget.style.backgroundColor = promptText.trim() ? '#ED5A29' : '#F1F2F4'"
          >
            <i class="uil uil-arrow-up" :style="{ color: promptText.trim() ? '#FFFFFF' : '#B9BEC6', fontSize: '16px' }"></i>
          </button>
        </div>
      </div>

      <!-- Example buttons -->
      <div class="flex items-center justify-center gap-2 flex-wrap mb-6">
        <span class="text-[13px] text-gray-700">Try with an example</span>
        <template v-for="btn in exampleButtons" :key="btn.label">
          <!-- Regular button -->
          <button
            v-if="!btn.isMore"
            @click="selectExample(btn.prompt)"
            class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-full border text-[12px] text-gray-700 font-medium transition-all duration-200"
            style="border-color: rgba(255, 193, 153, 0.5); background-color: rgba(255, 193, 153, 0.2);"
            onmouseover="this.style.borderColor='rgba(255, 193, 153, 0.7)'; this.style.backgroundColor='rgba(255, 193, 153, 0.35)';"
            onmouseout="this.style.borderColor='rgba(255, 193, 153, 0.5)'; this.style.backgroundColor='rgba(255, 193, 153, 0.2)';"
          >
            <i :class="['uil', btn.icon, 'text-gray-700']" style="font-size: 14px;"></i>
            {{ btn.label }}
          </button>
          <!-- More button with dropdown -->
          <div v-else class="relative">
            <button
              @click="toggleMoreDropdown"
              class="flex items-center justify-center px-4 rounded-full border text-[12px] text-gray-700 font-medium transition-all duration-200"
              style="border-color: rgba(255, 193, 153, 0.5); background-color: rgba(255, 193, 153, 0.2); height: 34px;"
              onmouseover="this.style.borderColor='rgba(255, 193, 153, 0.7)'; this.style.backgroundColor='rgba(255, 193, 153, 0.35)';"
              onmouseout="this.style.borderColor='rgba(255, 193, 153, 0.5)'; this.style.backgroundColor='rgba(255, 193, 153, 0.2)';"
            >
              <span class="leading-[14px]">{{ btn.label }}</span>
            </button>
            <!-- More dropdown -->
            <div v-if="isMoreDropdownOpen" class="absolute top-0 left-full ml-2 bg-white rounded-lg border border-gray-100 py-1 z-50 shadow-lg">
              <button
                v-for="option in moreOptions"
                :key="option.label"
                @click="selectMoreOption(option)"
                class="flex items-center gap-2 w-full px-3 py-2 text-sm text-gray-600 hover:bg-gray-100 transition-colors text-left whitespace-nowrap"
              >
                <i :class="['uil', option.icon, 'text-gray-500']" style="font-size: 16px;"></i>
                <span>{{ option.label }}</span>
              </button>
            </div>
          </div>
        </template>
      </div>

    </div>
  </div>

  <!-- Suggestions section -->
  <div class="mt-8 max-w-3xl mx-auto">
    <h3 class="text-[14px] font-medium text-gray-700 mb-4">Suggestions for you</h3>
    <div class="grid grid-cols-2 gap-3">
      <button
        v-for="card in suggestionCards"
        :key="card.title"
        @click="openCroAgent(card.prompt)"
        class="p-4 bg-white rounded-xl border border-gray-100 hover:border-gray-200 hover:shadow-sm transition-all text-left group flex items-center gap-4"
      >
        <div
          class="w-10 h-10 rounded-lg flex items-center justify-center shrink-0"
          :style="{ backgroundColor: card.iconColor + '15' }"
        >
          <i :class="['uil', card.icon]" :style="{ color: card.iconColor, fontSize: '20px' }"></i>
        </div>
        <div>
          <h4 class="text-[13px] font-medium text-gray-800 mb-0.5 group-hover:text-gray-900">{{ card.title }}</h4>
          <p class="text-[12px] text-gray-500">{{ card.description }}</p>
        </div>
      </button>
    </div>
  </div>
</template>
