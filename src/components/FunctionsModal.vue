<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  modelValue: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['update:modelValue'])

const isOpen = ref(false)

const functions = [
  'HR',
  'Finance',
  'IT & Security',
  'Operations',
  'Health & Safety',
  'Customer Support',
  'Marketing',
  'Sales',
  'Procurement'
]

const allSelected = computed(() =>
  functions.length > 0 &&
  functions.every(f => props.modelValue.includes(f))
)

const toggleItem = (item) => {
  const value = [...props.modelValue]

  const index = value.indexOf(item)
  if (index === -1) {
    value.push(item)
  } else {
    value.splice(index, 1)
  }

  emit('update:modelValue', value)
}

const toggleAll = () => {
  emit(
    'update:modelValue',
    allSelected.value ? [] : [...functions]
  )
}

const label = computed(() => {
  if (props.modelValue.length === 0) return 'Select functions'
  if (allSelected.value) return 'All Functions'
  return props.modelValue.join(', ')
})
</script>
<template>
  <div class="users-functions-dropdown">
    <button class="users-functions-dropdown-trigger" @click="isOpen = !isOpen">
      <span class="users-functions-dropdown-label">{{ label }}</span>
      <svg width="8" height="7" viewBox="0 0 8 7" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7.8515 0.226157C7.75261 0.075344 7.63538 0 7.49994 0L0.500038 0C0.364534 0 0.247392 0.075344 0.148419 0.226157C0.0494455 0.377137 0 0.555636 0 0.761988C0 0.968298 0.0494455 1.1468 0.148419 1.29765L3.64838 6.63082C3.74746 6.78163 3.86461 6.85714 4 6.85714C4.13539 6.85714 4.25265 6.78163 4.35154 6.63082L7.8515 1.29761C7.95036 1.1468 8 0.968298 8 0.761946C8 0.555636 7.95036 0.377137 7.8515 0.226157Z" fill="#110E12"/></svg>
    </button>

    <div v-if="isOpen" class="users-functions-dropdown-menu">
      <label class="users-functions-dropdown-item autorization__checkbox autorization__checkbox--label">
        <input type="checkbox" :checked="allSelected" @change="toggleAll"/>
        <svg class="checkbox-svg" width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M1.66675 8.00033C1.66675 5.01477 1.66675 3.52199 2.59424 2.59449C3.52174 1.66699 5.01452 1.66699 8.00008 1.66699C10.9856 1.66699 12.4784 1.66699 13.4059 2.59449C14.3334 3.52199 14.3334 5.01477 14.3334 8.00033C14.3334 10.9859 14.3334 12.4787 13.4059 13.4062C12.4784 14.3337 10.9856 14.3337 8.00008 14.3337C5.01452 14.3337 3.52174 14.3337 2.59424 13.4062C1.66675 12.4787 1.66675 10.9859 1.66675 8.00033Z" stroke="#141B34"/><path class="svg-check" d="M5.33325 9.16667C5.33325 9.16667 6.39992 9.775 6.93325 10.6667C6.93325 10.6667 8.53325 7.16667 10.6666 6" stroke="#141B34" stroke-linecap="round" stroke-linejoin="round"/></svg>
        <span>All Functions</span>
      </label>
      <label v-for="item in functions" :key="item" class="users-functions-dropdown-item autorization__checkbox autorization__checkbox--label">
        <input type="checkbox" :checked="modelValue.includes(item)" @change="toggleItem(item)"/>
        <svg class="checkbox-svg" width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M1.66675 8.00033C1.66675 5.01477 1.66675 3.52199 2.59424 2.59449C3.52174 1.66699 5.01452 1.66699 8.00008 1.66699C10.9856 1.66699 12.4784 1.66699 13.4059 2.59449C14.3334 3.52199 14.3334 5.01477 14.3334 8.00033C14.3334 10.9859 14.3334 12.4787 13.4059 13.4062C12.4784 14.3337 10.9856 14.3337 8.00008 14.3337C5.01452 14.3337 3.52174 14.3337 2.59424 13.4062C1.66675 12.4787 1.66675 10.9859 1.66675 8.00033Z" stroke="#141B34"/><path class="svg-check" d="M5.33325 9.16667C5.33325 9.16667 6.39992 9.775 6.93325 10.6667C6.93325 10.6667 8.53325 7.16667 10.6666 6" stroke="#141B34" stroke-linecap="round" stroke-linejoin="round"/></svg>
        <span>{{ item }}</span>
      </label>
    </div>
  </div>
</template>
