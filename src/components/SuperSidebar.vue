<script setup>
import { ref } from "vue";

const activeItem = ref("clients");

defineProps({
  open: Boolean,
});
</script>

<template>
  <aside class="sidebar sidebar-desktop" :class="{ 'sidebar--open': open }">
    <div class="sidebar__inner">
      <div class="sidebar__group">
        <button class="sidebar__menu-item" :class="{ active: activeItem === 'clients' }" @click="activeItem = 'clients'">
          <div class="sidebar__item-content"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10.6667 6.91602L12.0997 7.34588C13.0151 7.62055 13.4729 7.75788 13.7365 8.11215C14.0001 8.46642 14.0001 8.94435 14.0001 9.90008V14.916" stroke="#110E12" stroke-linejoin="round"/><path d="M5.33325 6.25H7.33325M5.33325 8.91667H7.33325" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.00008 14.9173V12.9173C8.00008 12.2888 8.00008 11.9745 7.80481 11.7793C7.60955 11.584 7.29528 11.584 6.66675 11.584H6.00008C5.37154 11.584 5.05727 11.584 4.86201 11.7793C4.66675 11.9745 4.66675 12.2888 4.66675 12.9173V14.9173" stroke="#110E12" stroke-linejoin="round"/><path d="M1.33325 14.916H14.6666" stroke="#110E12" stroke-linecap="round"/><path d="M2 14.9173V4.72881C2 3.05498 2 2.21806 2.52745 1.80281C3.05491 1.38757 3.83161 1.61302 5.38501 2.06392L8.71833 3.03147C9.65573 3.30357 10.1245 3.43961 10.3955 3.81042C10.6667 4.18123 10.6667 4.68628 10.6667 5.69637V14.9173" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
            <span class="sidebar__item-text">Clients</span>
          </div>
        </button>

        <button class="sidebar__menu-item" :class="{ active: activeItem === 'billings' }" @click="activeItem = 'billings'">
          <div class="sidebar__item-content"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3.5 13.834H12.5" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M11.1666 12H4.83339C4.16511 12 3.83097 12 3.57755 11.8123C3.32412 11.6246 3.21372 11.2954 2.99291 10.6369L1.5333 6.28418C1.45562 6.04435 1.51627 5.77994 1.68996 5.60118C1.90855 5.37622 2.25104 5.34131 2.50826 5.51779L3.30927 6.06737C4.1178 6.62212 4.52207 6.89948 4.93079 6.79867C5.33952 6.69785 5.58212 6.26092 6.06732 5.38706L7.50677 2.79458C7.60791 2.61242 7.79615 2.5 7.99999 2.5C8.20383 2.5 8.39207 2.61242 8.49321 2.79458L9.93263 5.38706C10.4179 6.26092 10.6604 6.69785 11.0692 6.79867C11.4779 6.89948 11.8822 6.62212 12.6907 6.06737L13.4917 5.51779C13.7489 5.34131 14.0915 5.37622 14.3101 5.60118C14.4837 5.77994 14.5444 6.04435 14.4667 6.28418L13.0071 10.6369C12.7863 11.2954 12.6759 11.6246 12.4225 11.8123C12.169 12 11.8349 12 11.1666 12Z" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
            <span class="sidebar__item-text">Billings</span>
          </div>
        </button>

        <button class="sidebar__menu-item" :class="{ active: activeItem === 'instruction' }" @click="activeItem = 'instruction'">
          <div class="sidebar__item-content"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M11.3333 9.203C11.3333 8.97253 11.3333 8.85733 11.3679 8.75466C11.4687 8.45626 11.7345 8.34053 12.0007 8.21926C12.2999 8.08293 12.4495 8.0148 12.5978 8.0028C12.7661 7.9892 12.9347 8.02546 13.0786 8.1062C13.2693 8.2132 13.4023 8.4166 13.5385 8.582C14.1674 9.34586 14.4819 9.72786 14.5969 10.1491C14.6898 10.4889 14.6898 10.8444 14.5969 11.1843C14.4291 11.7986 13.8989 12.3136 13.5065 12.7903C13.3057 13.0341 13.2053 13.156 13.0786 13.2271C12.9347 13.3079 12.7661 13.3441 12.5978 13.3305C12.4495 13.3185 12.2999 13.2504 12.0007 13.1141C11.7345 12.9928 11.4687 12.8771 11.3679 12.5787C11.3333 12.476 11.3333 12.3608 11.3333 12.1303V9.203Z" stroke="#110E12"/><path d="M6.33325 14C7.25372 14.8889 8.74612 14.8889 9.66659 14" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M4.66659 9.20298C4.66659 8.91285 4.65844 8.65211 4.42386 8.44811C4.33854 8.37391 4.22542 8.32238 3.99919 8.21931C3.69993 8.08305 3.55029 8.01491 3.40203 8.00291C2.95719 7.96691 2.71787 8.27051 2.46134 8.58205C1.83242 9.34591 1.51796 9.72785 1.40289 10.149C1.31004 10.4889 1.31004 10.8444 1.40289 11.1842C1.57072 11.7986 2.10093 12.3134 2.49339 12.7901C2.74078 13.0906 2.9771 13.3648 3.40203 13.3304C3.55029 13.3184 3.69993 13.2502 3.99919 13.1139C4.22542 13.0109 4.33854 12.9594 4.42386 12.8852C4.65844 12.6812 4.66659 12.4204 4.66659 12.1302V9.20298Z" stroke="#110E12"/><path d="M1.33325 10.6673V8.00065C1.33325 4.31875 4.31802 1.33398 7.99992 1.33398C11.6818 1.33398 14.6666 4.31875 14.6666 8.00065L14.6667 10.6673" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
            <span class="sidebar__item-text">Support</span>
          </div>
          <span class="sidebar__item-count">4</span>
        </button>
      </div>
    </div>
  </aside>
</template>
