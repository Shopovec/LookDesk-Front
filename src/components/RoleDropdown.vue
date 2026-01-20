<script setup>
import { ref } from 'vue'

const props = defineProps({
  modelValue: String
})

const emit = defineEmits(['update:modelValue'])

const isOpen = ref(false)
const roles = ['Admin', 'Editor', 'User', 'Accountant']

const selectRole = (role) => {
  emit('update:modelValue', role)
  isOpen.value = false
}
</script>

<template>
  <div class="users-role-dropdown">
    <button class="users-role-dropdown-trigger" @click="isOpen = !isOpen">
      <span>{{ modelValue || '' }}</span>
      <svg width="8" height="7" viewBox="0 0 8 7" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7.8515 0.226157C7.75261 0.075344 7.63538 0 7.49994 0L0.500038 0C0.364534 0 0.247392 0.075344 0.148419 0.226157C0.0494455 0.377137 0 0.555636 0 0.761988C0 0.968298 0.0494455 1.1468 0.148419 1.29765L3.64838 6.63082C3.74746 6.78163 3.86461 6.85714 4 6.85714C4.13539 6.85714 4.25265 6.78163 4.35154 6.63082L7.8515 1.29761C7.95036 1.1468 8 0.968298 8 0.761946C8 0.555636 7.95036 0.377137 7.8515 0.226157Z" fill="#110E12"/></svg>
    </button>
    <div v-if="isOpen" class="users-role-dropdown-menu">
      <button v-for="role in roles" :key="role" class="users-role-dropdown-item" :class="{ 'active': modelValue === role }" @click="selectRole(role)">
        <span>{{ role }}</span>
      </button>
    </div>
  </div>
</template>