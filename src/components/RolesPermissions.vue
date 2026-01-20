<script setup>
import { ref, watch } from 'vue'

const emit = defineEmits(['request-owner-change'])
const roles = ref([
  {
    id: 'user',
    name: 'User',
    color: '#424344',
    bgc: '#F1F1F1',
    isExpanded: false,
    permissions: [
      { id: '1', label: 'Menu with categories (except Quick Actions)' },
      { id: '2', label: 'AI Question Field' },
      { id: '3', label: 'Recent Searches block in Dashboard (except Export)' },
      { id: '4', label: 'Documents Registry block' },
      { id: '5', label: 'Profile page' },
      { id: '6', label: 'Language selection' },
      { id: '7', label: 'Document Details block (except for analytical information)' }
    ]
  },
  { id: 'editor', name: 'Editor', color: '#0A26B1', bgc: '#F1F4FF', isExpanded: false, permissions: [] },
  { id: 'admin', name: 'Admin', color: '#451CB8', bgc: '#F6F3FF', isExpanded: false, permissions: [] },
  { id: 'accountant', name: 'Accountant', color: '#005D41', bgc: '#F1F5F4', isExpanded: false, permissions: [] },
  { id: 'owner', name: 'Owner', color: '#9501A8', bgc: '#FBF3FF', isExpanded: false, permissions: [] }
])

function toggleRole(roleId) {
  const role = roles.value.find(r => r.id === roleId)
  if (role) role.isExpanded = !role.isExpanded
}

const isOpen = ref(false)
const isSuccess = ref(false)

const email = ref('')
const comments = ref('')
const emailError = ref('')
const commentsError = ref('')

function handleRequestOwnerChange() {
  isOpen.value = true
}

function validateEmail() {
  const v = String(email.value || '').trim()
  if (!v) {
    emailError.value = 'Email is required'
    return false
  }
  const ok = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v)
  if (!ok) emailError.value = 'Enter a valid email'
  return ok
}

function validateComments() {
  const v = String(comments.value || '').trim()
  if (!v) {
    commentsError.value = 'Comments are required'
    return false
  }
  if (v.length < 5) {
    commentsError.value = 'Please write a bit more detail'
    return false
  }
  return true
}

function handleSubmit() {
  const okEmail = validateEmail()
  const okComments = validateComments()

  if (okEmail && okComments) {
    isSuccess.value = true
    emit('request-owner-change', {
      email: email.value.trim(),
      comments: comments.value.trim()
    })
  }
}

function closeAllModals() {
  isOpen.value = false
  isSuccess.value = false
  email.value = ''
  comments.value = ''
  emailError.value = ''
  commentsError.value = ''
}

watch(isOpen, (v) => {
  document.body.style.overflow = v ? 'hidden' : ''
})
</script>

<template>
  <div class="role-permissions">
    <div class="role-permissions__header">Role permissions</div>
    <div class="role-permissions__content">
      <div v-for="role in roles" :key="role.id" class="role-permissions__item">
        <button type="button" class="role-permissions__role" :class="{ 'role-permissions__role--expanded': role.isExpanded }" @click="toggleRole(role.id)">
          <span class="role-permissions__role-name" :style="{ color: role.color, backgroundColor: role.bgc }">{{ role.name }}</span>
          <span class="role-permissions__arrow" :class="{ expanded: role.isExpanded }"><svg width="8" height="7" viewBox="0 0 8 7" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7.8515 0.226157C7.75261 0.075344 7.63538 0 7.49994 0L0.500038 0C0.364534 0 0.247392 0.075344 0.148419 0.226157C0.0494455 0.377137 0 0.555636 0 0.761988C0 0.968298 0.0494455 1.1468 0.148419 1.29765L3.64838 6.63082C3.74746 6.78163 3.86461 6.85714 4 6.85714C4.13539 6.85714 4.25265 6.78163 4.35154 6.63082L7.8515 1.29761C7.95036 1.1468 8 0.968298 8 0.761946C8 0.555636 7.95036 0.377137 7.8515 0.226157Z" fill="#110E12" /></svg></span>
        </button>

        <div v-if="role.isExpanded && role.permissions.length > 0" class="role-permissions__permissions">
          <div v-for="permission in role.permissions" :key="permission.id" class="role-permissions__permission">
            <span class="role-permissions__check"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1666 2.78087C12.9409 2.07182 11.5178 1.66602 9.99996 1.66602C5.39758 1.66602 1.66663 5.39697 1.66663 9.99935C1.66663 14.6017 5.39758 18.3327 9.99996 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1666 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66663 10.416C6.66663 10.416 7.91663 10.416 9.58329 13.3327C9.58329 13.3327 14.2156 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
            <span class="role-permissions__permission-text">{{ permission.label }}</span>
          </div>
        </div>
      </div>
    </div>

    <div class="role-permissions__footer">
      <button class="role-permissions__button" type="button" @click="handleRequestOwnerChange">Request Owner Change</button>
    </div>

    <transition name="overlay-fade">
      <div class="overlay" v-if="isOpen" @click="closeAllModals"></div>
    </transition>

    <div v-if="isOpen" class="owner-modal" @click.stop>
      <div class="owner-modal__inner">
        <div v-if="!isSuccess">
          <div class="owner-modal__header">
            <h2>Request Owner Change</h2>
            <button type="button" @click="closeAllModals"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.7484 16.75L0.75 0.75M0.751706 16.75L16.75 0.75" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
          </div>

          <form @submit.prevent="handleSubmit">
            <div class="owner-modal__group">
              <label for="email">Email of New Owner</label>
              <input id="email" v-model="email" type="text" :class="{ 'form-input--error': emailError }" placeholder="Enter email" @blur="validateEmail" @input="emailError = ''"/>
              <span v-if="emailError">{{ emailError }}</span>
            </div>

            <div class="owner-modal__group">
              <label for="comments">Comments Section</label>
              <input id="comments" v-model="comments" :class="{ 'form-input--error': commentsError }" placeholder="Write the reason for the change of owner"@blur="validateComments"@input="commentsError = ''"/>
              <span v-if="commentsError">{{ commentsError }}</span>
            </div>

            <div class="owner-modal__message">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M9.9999 18.3327C14.6023 18.3327 18.3332 14.6017 18.3332 9.99935C18.3332 5.39698 14.6023 1.66602 9.9999 1.66602C5.39753 1.66602 1.66656 5.39698 1.66656 9.99935C1.66656 14.6017 5.39753 18.3327 9.9999 18.3327Z" stroke="#7A7482" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M10 6.66602V10.416" stroke="#7A7482" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M10 13.3242V13.3326" stroke="#7A7482" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
              <div class="owner-modal__info-text">
                <p>Owner permissions will be transferred to another user.</p>
                <p>Your role will automatically be changed to Administrator.</p>
              </div>
            </div>

            <div class="owner-modal__footer">
              <button type="button" class="manage-modal-cancel-button" @click="closeAllModals">Cancel</button>
              <button type="submit" class="manage-modal-save-button">Confirm</button>
            </div>
          </form>
        </div>

        <div v-else class="owner-modal__success-content">
          <div class="owner-modal__success-header">
            <button type="button" @click="closeAllModals"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.7484 16.75L0.75 0.75M0.751706 16.75L16.75 0.75" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
          </div>
          <div class="owner-modal__success-message">
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1665 2.78087C12.9408 2.07182 11.5177 1.66602 9.99984 1.66602C5.39746 1.66602 1.6665 5.39697 1.6665 9.99935C1.6665 14.6017 5.39746 18.3327 9.99984 18.3327C14.6022 18.3327 18.3332 14.6017 18.3332 9.99935C18.3332 9.4286 18.2758 8.87118 18.1665 8.33268" stroke="#005D41" stroke-width="1.5" stroke-linecap="round"/><path d="M6.6665 10.416C6.6665 10.416 7.9165 10.416 9.58317 13.3327C9.58317 13.3327 14.2155 5.69379 18.3332 4.16602" stroke="#005D41" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
            <div class="owner-modal__success-text">
              <h3>Your request has been sent for review.</h3>
              <p>A Support representative will follow up with you in the chat.</p>
            </div>
          </div>
          <div class="owner-modal__button">
            <button type="button" class="manage-modal-save-button" @click="closeAllModals">Close</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
