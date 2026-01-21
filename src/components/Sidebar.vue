<script setup>
import { ref, inject } from 'vue'

const activeItem = ref('New task')
const isCollapsed = ref(false)
const isDomainDropdownOpen = ref(false)
const isRecentChatsOpen = ref(false)

const domains = inject('domains')
const selectedDomain = inject('selectedDomain')
const goToHome = inject('goToHome')
const goToPage = inject('goToPage')

const toggleSidebar = () => {
  isCollapsed.value = !isCollapsed.value
}

const toggleDomainDropdown = () => {
  isDomainDropdownOpen.value = !isDomainDropdownOpen.value
}

const selectDomain = (domain) => {
  selectedDomain.value = domain
  isDomainDropdownOpen.value = false
}

const toggleRecentChats = () => {
  isRecentChatsOpen.value = !isRecentChatsOpen.value
}

const mainMenuItems = [
  { name: 'New task', icon: 'uil-plus-circle' },
  { name: 'Campaigns', icon: 'uil-apps' },
  { name: 'Audience', icon: 'uil-users-alt' },
  { name: 'Segments', icon: 'uil-user-arrows' },
  { name: 'Analytics', icon: 'uil-chart-line' },
  { name: 'Templates', icon: 'uil-window-section' },
]

const recentTasks = [
  { id: 1, title: 'Boost submit rate', date: 'Today' },
  { id: 2, title: 'Cart abandonment fix', date: 'Yesterday' },
  { id: 3, title: 'Personalize campaigns', date: '3 days ago' },
]

</script>

<template>
  <aside :class="[isCollapsed ? 'w-17 px-4 py-4' : 'w-52 px-4 py-4', 'h-screen bg-white flex flex-col transition-all duration-300 sticky top-0 overflow-visible']">
    <!-- Logo row -->
    <div :class="[isCollapsed ? 'justify-center -ml-[12px]' : 'justify-between', 'flex items-center mb-3 relative']">
      <!-- OptiMonk Full Logo -->
      <svg v-if="!isCollapsed" @click="goToHome" class="cursor-pointer" width="120" height="24" viewBox="0 0 244 48" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M59.8896 24.1716C59.8896 15.6604 66.6263 9.13281 74.9284 9.13281C83.2305 9.13281 89.9672 15.6604 89.9672 24.1716C89.9672 32.6828 83.2305 39.2104 74.9284 39.2104C66.6263 39.2104 59.8896 32.6828 59.8896 24.1716ZM83.3549 24.1716C83.3549 19.0061 79.6362 15.5756 74.9228 15.5756C70.2094 15.5756 66.4963 19.0061 66.4963 24.1716C66.4963 29.3371 70.215 32.7676 74.9228 32.7676C79.6305 32.7676 83.3549 29.3371 83.3549 24.1716Z" fill="#23262A"/>
        <path d="M114.976 28.3029C114.976 34.4574 110.517 39.2104 105.102 39.2104C102.333 39.2104 100.31 38.2609 98.9478 36.6898V46.8965H92.748V18.311L98.9478 16.4233V19.9103C100.31 18.3392 102.333 17.3898 105.102 17.3898C110.517 17.3898 114.976 22.1427 114.976 28.2972M108.776 28.2972C108.776 25.2002 106.707 23.2561 103.859 23.2561C101.011 23.2561 98.9421 25.2002 98.9421 28.2972C98.9421 31.3943 101.005 33.3384 103.859 33.3384C106.713 33.3384 108.776 31.3943 108.776 28.2972Z" fill="#23262A"/>
        <path d="M125.928 23.923V31.2361C125.928 33.0107 127.459 33.1803 130.183 33.0107V38.6284C122.085 39.4535 119.728 37.0177 119.728 31.2305V23.9174H116.422V17.9663H119.728V12.4956L125.928 10.6362V17.9663H130.183V23.9174H125.928V23.923Z" fill="#23262A"/>
        <path d="M139.898 17.9717H133.704V38.6281H139.898V17.9717Z" fill="#23262A"/>
        <path d="M173.452 38.628H166.84V21.8146L159.363 34.0841H158.617L151.14 21.8146V38.628H144.527V9.70898H151.14L158.99 22.555L166.84 9.70898H173.452V38.628Z" fill="#23262A"/>
        <path d="M176.271 28.303C176.271 22.1485 181.149 17.3955 187.219 17.3955C193.288 17.3955 198.166 22.1485 198.166 28.303C198.166 34.4575 193.294 39.2105 187.219 39.2105C181.143 39.2105 176.271 34.4575 176.271 28.303ZM191.971 28.303C191.971 25.3698 189.903 23.4314 187.219 23.4314C184.534 23.4314 182.466 25.3698 182.466 28.303C182.466 31.2362 184.528 33.1803 187.219 33.1803C189.909 33.1803 191.971 31.2362 191.971 28.303Z" fill="#23262A"/>
        <path d="M220.654 25.9459V38.628H214.454V26.8558C214.454 24.2957 212.843 23.0975 210.859 23.0975C208.588 23.0975 207.016 24.42 207.016 27.3532V38.6336H200.822V18.2937L207.016 16.4287V19.9157C208.135 18.3898 210.198 17.3951 212.928 17.3951C217.099 17.3951 220.654 20.3678 220.654 25.9459Z" fill="#23262A"/>
        <path d="M236.975 38.6281L230.369 29.5009V38.6281H224.169V10.0426L230.369 8.16064V27.0199L236.563 17.9717H243.797L236.275 28.3028L244 38.6281H236.975Z" fill="#23262A"/>
        <path d="M133.083 10.8901C133.083 8.86685 134.778 7.17139 136.802 7.17139C138.825 7.17139 140.52 8.86685 140.52 10.8901C140.52 12.9134 138.825 14.6088 136.802 14.6088C134.778 14.6088 133.083 12.9134 133.083 10.8901Z" fill="#ED5A29"/>
        <path d="M41.0362 14.3892V15.1086L40.3167 33.8149C40.2756 35.5824 39.6217 37.2807 38.4668 38.6194C37.3119 39.958 35.7277 40.8538 33.9854 41.1536L36.7193 45.9021C39.0765 45.5694 41.2434 44.424 42.846 42.6638C44.4486 40.9036 45.3862 38.639 45.4969 36.2611L46.3603 11.7991V11.0796L41.0362 14.3892Z" fill="#23262A"/>
        <path d="M33.2656 41.2978L15.9982 42.305C13.9982 42.4239 12.0316 41.7509 10.5238 40.4315C9.01591 39.1121 8.08783 37.2523 7.94014 35.2542L6.3573 14.5334C6.22836 13.4434 6.3408 12.3383 6.68664 11.2967C7.03249 10.255 7.60327 9.30213 8.35852 8.50569C9.11376 7.70925 10.035 7.08872 11.0568 6.68809C12.0787 6.28746 13.1762 6.11655 14.2715 6.18747L33.8412 7.05084C35.7283 7.18834 37.5004 8.00971 38.825 9.36083C40.1497 10.7119 40.9358 12.5 41.0359 14.3895L46.36 11.0799C46.324 8.52071 45.3011 6.07431 43.5047 4.25116C41.7084 2.42802 39.2774 1.36898 36.7191 1.29505L10.6741 0H9.81077C8.44308 0.0543606 7.10025 0.382999 5.86203 0.9664C4.62381 1.5498 3.51544 2.37607 2.60275 3.39614C1.69005 4.4162 0.991645 5.60927 0.548991 6.9045C0.106337 8.19972 -0.0715345 9.57069 0.025938 10.936L2.18436 37.9882C2.3692 40.6355 3.59133 43.103 5.58518 44.8543C7.57903 46.6057 10.1835 47.4994 12.8326 47.3413L35.9996 45.9024H36.7191L33.9851 41.1539L33.2656 41.2978Z" fill="#ED5A29"/>
        <path d="M19.3082 18.1306C20.8182 18.1306 22.0422 16.9065 22.0422 15.3966C22.0422 13.8866 20.8182 12.6626 19.3082 12.6626C17.7983 12.6626 16.5742 13.8866 16.5742 15.3966C16.5742 16.9065 17.7983 18.1306 19.3082 18.1306Z" fill="#ED5A29"/>
        <path d="M28.8053 18.1306C30.3152 18.1306 31.5393 16.9065 31.5393 15.3966C31.5393 13.8866 30.3152 12.6626 28.8053 12.6626C27.2953 12.6626 26.0713 13.8866 26.0713 15.3966C26.0713 16.9065 27.2953 18.1306 28.8053 18.1306Z" fill="#ED5A29"/>
        <path d="M19.3082 26.6203C20.8182 26.6203 22.0422 25.3963 22.0422 23.8863C22.0422 22.3764 20.8182 21.1523 19.3082 21.1523C17.7983 21.1523 16.5742 22.3764 16.5742 23.8863C16.5742 25.3963 17.7983 26.6203 19.3082 26.6203Z" fill="#ED5A29"/>
        <path d="M28.8053 26.6203C30.3152 26.6203 31.5393 25.3963 31.5393 23.8863C31.5393 22.3764 30.3152 21.1523 28.8053 21.1523C27.2953 21.1523 26.0713 22.3764 26.0713 23.8863C26.0713 25.3963 27.2953 26.6203 28.8053 26.6203Z" fill="#ED5A29"/>
        <path d="M19.3082 35.1101C20.8182 35.1101 22.0422 33.886 22.0422 32.3761C22.0422 30.8661 20.8182 29.6421 19.3082 29.6421C17.7983 29.6421 16.5742 30.8661 16.5742 32.3761C16.5742 33.886 17.7983 35.1101 19.3082 35.1101Z" fill="#ED5A29"/>
        <path d="M28.8053 35.1101C30.3152 35.1101 31.5393 33.886 31.5393 32.3761C31.5393 30.8661 30.3152 29.6421 28.8053 29.6421C27.2953 29.6421 26.0713 30.8661 26.0713 32.3761C26.0713 33.886 27.2953 35.1101 28.8053 35.1101Z" fill="#ED5A29"/>
      </svg>
      <!-- OptiMonk Icon Logo (collapsed) -->
      <svg v-if="isCollapsed" @click="goToHome" class="cursor-pointer" width="20" height="20" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M41.0362 14.3892V15.1086L40.3167 33.8149C40.2756 35.5824 39.6217 37.2807 38.4668 38.6194C37.3119 39.958 35.7277 40.8538 33.9854 41.1536L36.7193 45.9021C39.0765 45.5694 41.2434 44.424 42.846 42.6638C44.4486 40.9036 45.3862 38.639 45.4969 36.2611L46.3603 11.7991V11.0796L41.0362 14.3892Z" fill="#23262A"/>
        <path d="M33.2656 41.2978L15.9982 42.305C13.9982 42.4239 12.0316 41.7509 10.5238 40.4315C9.01591 39.1121 8.08783 37.2523 7.94014 35.2542L6.3573 14.5334C6.22836 13.4434 6.3408 12.3383 6.68664 11.2967C7.03249 10.255 7.60327 9.30213 8.35852 8.50569C9.11376 7.70925 10.035 7.08872 11.0568 6.68809C12.0787 6.28746 13.1762 6.11655 14.2715 6.18747L33.8412 7.05084C35.7283 7.18834 37.5004 8.00971 38.825 9.36083C40.1497 10.7119 40.9358 12.5 41.0359 14.3895L46.36 11.0799C46.324 8.52071 45.3011 6.07431 43.5047 4.25116C41.7084 2.42802 39.2774 1.36898 36.7191 1.29505L10.6741 0H9.81077C8.44308 0.0543606 7.10025 0.382999 5.86203 0.9664C4.62381 1.5498 3.51544 2.37607 2.60275 3.39614C1.69005 4.4162 0.991645 5.60927 0.548991 6.9045C0.106337 8.19972 -0.0715345 9.57069 0.025938 10.936L2.18436 37.9882C2.3692 40.6355 3.59133 43.103 5.58518 44.8543C7.57903 46.6057 10.1835 47.4994 12.8326 47.3413L35.9996 45.9024H36.7191L33.9851 41.1539L33.2656 41.2978Z" fill="#ED5A29"/>
        <path d="M19.3082 18.1306C20.8182 18.1306 22.0422 16.9065 22.0422 15.3966C22.0422 13.8866 20.8182 12.6626 19.3082 12.6626C17.7983 12.6626 16.5742 13.8866 16.5742 15.3966C16.5742 16.9065 17.7983 18.1306 19.3082 18.1306Z" fill="#ED5A29"/>
        <path d="M28.8053 18.1306C30.3152 18.1306 31.5393 16.9065 31.5393 15.3966C31.5393 13.8866 30.3152 12.6626 28.8053 12.6626C27.2953 12.6626 26.0713 13.8866 26.0713 15.3966C26.0713 16.9065 27.2953 18.1306 28.8053 18.1306Z" fill="#ED5A29"/>
        <path d="M19.3082 26.6203C20.8182 26.6203 22.0422 25.3963 22.0422 23.8863C22.0422 22.3764 20.8182 21.1523 19.3082 21.1523C17.7983 21.1523 16.5742 22.3764 16.5742 23.8863C16.5742 25.3963 17.7983 26.6203 19.3082 26.6203Z" fill="#ED5A29"/>
        <path d="M28.8053 26.6203C30.3152 26.6203 31.5393 25.3963 31.5393 23.8863C31.5393 22.3764 30.3152 21.1523 28.8053 21.1523C27.2953 21.1523 26.0713 22.3764 26.0713 23.8863C26.0713 25.3963 27.2953 26.6203 28.8053 26.6203Z" fill="#ED5A29"/>
        <path d="M19.3082 35.1101C20.8182 35.1101 22.0422 33.886 22.0422 32.3761C22.0422 30.8661 20.8182 29.6421 19.3082 29.6421C17.7983 29.6421 16.5742 30.8661 16.5742 32.3761C16.5742 33.886 17.7983 35.1101 19.3082 35.1101Z" fill="#ED5A29"/>
        <path d="M28.8053 35.1101C30.3152 35.1101 31.5393 33.886 31.5393 32.3761C31.5393 30.8661 30.3152 29.6421 28.8053 29.6421C27.2953 29.6421 26.0713 30.8661 26.0713 32.3761C26.0713 33.886 27.2953 35.1101 28.8053 35.1101Z" fill="#ED5A29"/>
      </svg>
      <!-- Sidebar collapse icon -->
      <button
        v-if="!isCollapsed"
        @click="toggleSidebar"
        class="text-gray-400 hover:text-gray-500"
      >
        <i class="uil uil-web-section-alt" style="font-size: 20px;"></i>
      </button>
      <!-- Expand button (positioned outside when collapsed) -->
      <button
        v-if="isCollapsed"
        @click="toggleSidebar"
        class="absolute -right-6 top-1/2 -translate-y-1/2 w-6 h-6 bg-white border border-gray-200 rounded-full flex items-center justify-center text-gray-400 hover:text-gray-500 hover:bg-gray-50 shadow-sm"
      >
        <i class="uil uil-angle-right-b" style="font-size: 16px;"></i>
      </button>
    </div>

    <!-- Site selector -->
    <div class="pb-2 relative">
      <button
        @click="toggleDomainDropdown"
        :class="[isCollapsed ? '-mx-3' : 'justify-between w-[calc(100%+24px)] -mx-3', 'flex items-center px-3 py-2.5 rounded-md hover:bg-gray-100 transition-colors']"
      >
        <div class="flex items-center gap-2">
          <div class="w-5 h-5 rounded-full flex items-center justify-center shrink-0" style="background-color: #DC0070;">
            <span class="text-white text-[10px] font-semibold">{{ selectedDomain.initial }}</span>
          </div>
          <span v-if="!isCollapsed" class="text-sm text-gray-700">{{ selectedDomain.name }}</span>
        </div>
        <i v-if="!isCollapsed" :class="['uil', isDomainDropdownOpen ? 'uil-angle-up' : 'uil-angle-down', 'text-gray-400']" style="font-size: 20px;"></i>
      </button>

      <!-- Domain dropdown -->
      <div v-if="isDomainDropdownOpen && !isCollapsed" class="absolute top-full -left-3 -right-3 bg-white rounded-lg shadow-lg border border-gray-100 py-1 z-10">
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

    <!-- Main navigation -->
    <nav class="flex-1 flex flex-col">
      <ul class="space-y-1">
        <li v-for="item in mainMenuItems" :key="item.name">
          <button
            @click="() => { activeItem = item.name; if (item.name === 'New task' && goToHome) goToHome(); else if (goToPage) goToPage(item.name); }"
            :class="[isCollapsed ? '-mx-3' : 'w-[calc(100%+24px)] -mx-3', 'flex items-center gap-2 text-sm text-gray-600 hover:text-gray-900 hover:bg-gray-100 rounded-md px-3 py-2.5 transition-colors']"
          >
            <i :class="['uil', item.icon, 'leading-none shrink-0']" style="font-size: 18px; width: 18px;"></i>
            <span v-if="!isCollapsed" class="leading-none">{{ item.name }}</span>
          </button>
        </li>
      </ul>

      <!-- Recent Tasks -->
      <div v-if="!isCollapsed" class="mt-3 pt-4 border-t border-gray-100 flex-1">
        <div class="flex items-center justify-between mb-2 px-0">
          <span class="text-[11px] font-medium text-gray-400 uppercase tracking-wide">Recent tasks</span>
        </div>
        <ul class="space-y-0.5">
          <li v-for="task in recentTasks" :key="task.id">
            <button
              class="w-[calc(100%+24px)] -mx-3 flex items-center text-sm text-gray-600 hover:text-gray-900 hover:bg-gray-100 rounded-md px-3 py-2.5 transition-colors"
            >
              <span class="leading-none truncate text-[13px]">{{ task.title }}</span>
            </button>
          </li>
          <li>
            <button
              class="w-[calc(100%+24px)] -mx-3 flex items-center text-sm text-gray-600 hover:text-gray-900 hover:bg-gray-100 rounded-md px-3 py-2.5 transition-colors"
            >
              <span class="leading-none text-[13px]">Show all</span>
            </button>
          </li>
        </ul>
      </div>

      <!-- Recent Tasks (collapsed) -->
      <div v-if="isCollapsed" class="mt-3 pt-4 border-t border-gray-100 relative">
        <button
          @click="toggleRecentChats"
          class="-mx-3 flex items-center gap-2 text-sm text-gray-600 hover:text-gray-900 hover:bg-gray-100 rounded-md px-3 py-2.5 transition-colors"
          title="Recent tasks"
        >
          <i class="uil uil-history leading-none shrink-0" style="font-size: 18px; width: 18px;"></i>
        </button>
        <!-- Dropdown menu -->
        <div v-if="isRecentChatsOpen" class="absolute left-full top-0 ml-2 bg-white rounded-lg shadow-lg border border-gray-100 py-1 z-20 min-w-[180px]">
          <button
            v-for="task in recentTasks"
            :key="task.id"
            class="flex items-center w-full px-3 py-2 text-sm text-gray-600 hover:text-gray-900 hover:bg-gray-100 transition-colors"
          >
            <span class="truncate">{{ task.title }}</span>
          </button>
          <button
            class="flex items-center w-full px-3 py-2 text-sm text-gray-600 hover:text-gray-900 hover:bg-gray-100 transition-colors"
          >
            <span>Show all</span>
          </button>
        </div>
      </div>
    </nav>

    <!-- Bottom section -->
    <div class="mt-auto">

      <!-- User -->
      <button :class="[isCollapsed ? '-mx-3' : 'w-[calc(100%+24px)] -mx-3', 'flex items-center gap-2 mb-4 px-3 py-2.5 rounded-md hover:bg-gray-100 transition-colors']">
        <div class="w-6 h-6 rounded-full bg-gray-300 shrink-0"></div>
        <span v-if="!isCollapsed" class="text-sm text-gray-700">Username</span>
      </button>

      <!-- Invite button -->
      <button :class="[isCollapsed ? '-mx-3' : 'w-[calc(100%+24px)] -mx-3', 'flex items-center justify-center gap-2 py-2.5 border-2 border-gray-200 rounded-lg text-sm text-gray-600 hover:bg-gray-50 transition-colors px-3']">
        <i class="uil uil-user-plus leading-none shrink-0" style="font-size: 16px;"></i>
        <span v-if="!isCollapsed" class="leading-none">Invite your teammates</span>
      </button>
    </div>
  </aside>
</template>
