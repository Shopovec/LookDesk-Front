<script setup>
import { ref, onBeforeUnmount } from 'vue'

const props = defineProps({
  label: { type: String, default: 'Export PDF' },
  closeOnSelect: { type: Boolean, default: true }
})

const emit = defineEmits([
  'export:pdf',
  'export:xls',
  'open',
  'close'
])

const isOpen = ref(false)

function toggle() {
  isOpen.value = !isOpen.value
  emit(isOpen.value ? 'open' : 'close')
}

function close() {
  if (!isOpen.value) return
  isOpen.value = false
  emit('close')
}

function onExportPdf() {
  emit('export:pdf')
  if (props.closeOnSelect) close()
}

function onExportXls() {
  emit('export:xls')
  if (props.closeOnSelect) close()
}

function onDocClick(e) {
  if (!isOpen.value) return
  const root = e.target.closest('.export')
  if (!root) close()
}

document.addEventListener('click', onDocClick)
onBeforeUnmount(() => document.removeEventListener('click', onDocClick))
</script>

<template>
  <div class="export">
    <button class="recent__export" type="button" @click.stop="toggle"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10.0001 12.0833V3.75M10.0001 12.0833C9.41658 12.0833 8.32636 10.4214 7.91675 10M10.0001 12.0833C10.5836 12.0833 11.6738 10.4214 12.0834 10" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16.6666 13.75C16.6666 15.8183 16.2349 16.25 14.1666 16.25H5.83325C3.76492 16.25 3.33325 15.8183 3.33325 13.75" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
      {{ label }}
    </button>

    <div class="export-modal" v-if="isOpen" @click.stop>
      <div class="export-modal__inner">
        <button type="button" @click="onExportPdf"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M8.00016 9.66667V3M8.00016 9.66667C7.53336 9.66667 6.66118 8.33713 6.3335 8M8.00016 9.66667C8.46696 9.66667 9.33916 8.33713 9.66683 8" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.3332 11C13.3332 12.6547 12.9878 13 11.3332 13H4.6665C3.01184 13 2.6665 12.6547 2.6665 11" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
          PDF
        </button>

        <button type="button" @click="onExportXls">
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M8.00016 9.66667V3M8.00016 9.66667C7.53336 9.66667 6.66118 8.33713 6.3335 8M8.00016 9.66667C8.46696 9.66667 9.33916 8.33713 9.66683 8" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.3332 11C13.3332 12.6547 12.9878 13 11.3332 13H4.6665C3.01184 13 2.6665 12.6547 2.6665 11" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
          XLS
        </button>
      </div>
    </div>
  </div>
</template>
