<script setup>
import { ref, inject } from 'vue'

const selectedDomain = inject('selectedDomain')

const campaigns = ref([
  {
    id: 1,
    name: 'Exit intent popup',
    domain: 'domain.com',
    type: 'Popup',
    subtype: 'A/B Test',
    image: 'exit-popup',
    impressions: '1,456',
    submits: '125',
    submitRate: '8.37%',
    conversionUplift: '84.23%',
    showUplift: true,
    active: true,
    lastUpdated: '14 days ago'
  },
  {
    id: 2,
    name: 'Szerencsekerekek kampány',
    domain: 'domain.com',
    type: 'Popup',
    subtype: 'Lucky wheel',
    image: 'lucky-wheel',
    impressions: '1,456',
    submits: '125',
    submitRate: '8.37%',
    conversionUplift: null,
    showUplift: false,
    active: true,
    lastUpdated: '14 days ago'
  },
  {
    id: 3,
    name: 'VIP embedded kampány',
    domain: 'domain.com',
    type: 'Embedded',
    subtype: null,
    image: 'vip-embedded',
    visitors: '1,456',
    submits: '125',
    submitRate: '8.37%',
    conversionUplift: null,
    showUplift: false,
    active: true,
    lastUpdated: '14 days ago'
  },
  {
    id: 4,
    name: 'Service Product Page Optimizer',
    domain: 'domain.com',
    type: 'Embedded',
    subtype: null,
    image: 'abc',
    visitors: '1,456',
    submits: null,
    submitRate: null,
    conversionUplift: null,
    showUplift: false,
    active: true,
    lastUpdated: '14 days ago'
  },
  {
    id: 5,
    name: 'Exit intent popup',
    domain: 'domain.com',
    type: 'Popup',
    subtype: 'A/B Test',
    image: 'exit-popup',
    impressions: '1,456',
    submits: '125',
    submitRate: '8.37%',
    conversionUplift: '84.23%',
    showUplift: true,
    active: true,
    lastUpdated: '14 days ago'
  },
])

const toggleActive = (campaign) => {
  campaign.active = !campaign.active
}
</script>

<template>
  <div>
    <!-- Header -->
    <div class="flex items-center justify-between mb-4 mt-8 ml-2">
      <h2 class="text-base font-medium text-gray-800">Top campaigns</h2>
      <a href="#" class="text-[13px] flex items-center gap-1 mr-2" style="color: #ED5A29;" onmouseover="this.style.color='#d94f23'" onmouseout="this.style.color='#ED5A29'">
        All campaigns
        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
        </svg>
      </a>
    </div>

    <!-- Campaign list -->
    <div class="space-y-3">
      <div
        v-for="(campaign, index) in campaigns"
        :key="campaign.id"
        class="flex items-center gap-4 p-2 pr-3 bg-white rounded-xl hover:bg-gray-50 transition-colors border border-[#F1F2F4]"
      >
        <!-- Campaign image -->
        <div class="w-28 h-20 rounded-lg shrink-0 bg-gray-200"></div>

        <!-- Campaign info -->
        <div class="min-w-[180px]">
          <h3 class="font-medium text-[13px] text-gray-800 truncate">{{ campaign.name }}</h3>
          <p class="text-[11px] text-gray-400">{{ selectedDomain?.name }}</p>
        </div>

        <!-- Stats -->
        <div class="flex items-center ml-auto text-[12px]">
          <!-- Impressions/Visitors -->
          <div class="text-left w-[80px]">
            <p class="text-[10px] text-gray-400 mb-0.5">{{ campaign.impressions ? 'Impressions' : 'Visitors' }}</p>
            <p class="font-medium text-gray-800 text-[14px]">{{ campaign.impressions || campaign.visitors }}</p>
          </div>

          <!-- Submits -->
          <div class="text-left w-[70px]">
            <template v-if="campaign.submits">
              <p class="text-[10px] text-gray-400 mb-0.5">Submits</p>
              <p class="font-medium text-gray-800 text-[14px]">{{ campaign.submits }}</p>
            </template>
          </div>

          <!-- Submit rate -->
          <div class="text-left w-[80px]">
            <template v-if="campaign.submitRate">
              <p class="text-[10px] text-gray-400 mb-0.5">Submit rate</p>
              <p class="font-medium text-gray-800 text-[14px]">{{ campaign.submitRate }}</p>
            </template>
          </div>

          <!-- Conversion uplift -->
          <div class="text-left w-[100px]">
            <template v-if="campaign.showUplift">
              <p class="text-[10px] text-gray-400 mb-0.5">Conversion uplift</p>
              <p class="font-medium flex items-center gap-0.5 text-[14px] text-gray-800">
                {{ campaign.conversionUplift }}
                <i class="uil uil-arrow-growth" style="font-size: 14px; color: #2CC896;"></i>
              </p>
            </template>
          </div>

          <!-- Toggle -->
          <div class="shrink-0 w-[60px] flex justify-center">
            <button
              @click="toggleActive(campaign)"
              :class="[
                'relative w-11 h-6 rounded-full transition-colors',
                campaign.active ? 'bg-[#2CC896]' : 'bg-gray-300'
              ]"
            >
              <span
                :class="[
                  'absolute top-1 w-4 h-4 bg-white rounded-full transition-transform shadow-sm',
                  campaign.active ? 'left-6' : 'left-1'
                ]"
              ></span>
            </button>
          </div>

          <!-- Last updated -->
          <div class="text-right w-[80px]">
            <p class="text-[10px] text-gray-400 mb-0.5">Last updated</p>
            <p class="text-[12px] text-gray-500">{{ campaign.lastUpdated }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
