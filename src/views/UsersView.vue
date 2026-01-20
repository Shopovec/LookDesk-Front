<script setup>
import { ref, computed } from 'vue'
import Header from '../components/Header.vue';
import Hero from "../components/Hero.vue";
import Pagination from '../components/Pagination.vue';
import RoleDropdown from '../components/RoleDropdown.vue'
import FunctionsModal from '../components/FunctionsModal.vue'
import NotificationsPopUp from "../components/NotificationsPopUp.vue";
import RolesPermissions from '../components/RolesPermissions.vue';
import avatar1 from "../assets/images/user-1.svg"
import avatar2 from "../assets/images/user-2.svg"
import avatar3 from "../assets/images/user-3.svg"
import avatar4 from "../assets/images/user-4.svg"
import avatar5 from "../assets/images/user-5.svg"
import avatar6 from "../assets/images/user-6.svg"
import avatar7 from "../assets/images/user-7.svg"
import avatar8 from "../assets/images/user-8.svg"
import avatar9 from "../assets/images/user-9.svg"
import avatar10 from "../assets/images/user-10.svg"
import avatar11 from "../assets/images/user-11.svg"

const page = ref(1);
const originalEditForm = ref(null)
const isOpenManageFunctions = ref(false);
const isOpenDelete = ref(false);
const newFunction = ref('')
const userToDeleteId = ref(null)
const email = ref('')
const comments = ref('')
const emailError = ref('')
const commentsError = ref('')
const isSuccess = ref(false)

const functions = ref([
  'HR',
  'Finance',
  'IT & Security',
  'Operations',
  'Health & Safety',
  'Customer Support',
  'Marketing',
  'Sales',
  'Procurement'
])

const openManageFunctionsModal = () => {
  isOpenManageFunctions.value = true
  document.body.style.overflow = "hidden";
}

const closeAllModals = () => {
  isOpenManageFunctions.value = false
  isOpenDelete.value = false
  newFunction.value = ''
  document.body.style.overflow = "";
  email.value = ''
  comments.value = ''
  emailError.value = ''
  commentsError.value = ''
  isSuccess.value = false
}

const addFunctionManageFunctions = () => {
  if (newFunction.value.trim()) {
    functions.value.push(newFunction.value.trim())
    newFunction.value = ''
  }
}

const deleteFunctionManageFunctions = (index) => {
  functions.value.splice(index, 1)
}

const saveChanges = () => {
  closeAllModals()
}

const editingUserId = ref(null)
const editForm = ref({
  name: '',
  email: '',
  role: '',
  functions: []
})

const users = ref([
  {
    id: 1,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    role: 'Admin',
    functions: 'Finance, Marketing',
    addedDate: '2025-11-09',
    avatar: avatar1
  },
  {
    id: 2,
    name: 'Kaiya Gouse',
    email: 'exampleemail@mail.com',
    role: 'User',
    functions: 'Sales, Operations',
    addedDate: '2025-11-09',
    avatar: avatar2
  },
  {
    id: 3,
    name: 'Justin Baptista',
    email: 'exampleemail@mail.com',
    role: 'Editor',
    functions: 'Finance, Sales',
    addedDate: '2025-11-09',
    avatar: avatar3
  },
  {
    id: 4,
    name: 'Omar Aminoff',
    email: 'exampleemail@mail.com',
    role: 'User',
    functions: 'IT & Security, HR',
    addedDate: '2025-11-09',
    avatar: avatar4
  },
  {
    id: 5,
    name: 'Jaylon Donin',
    email: 'exampleemail@mail.com',
    role: 'User',
    functions: 'HR, Marketing',
    addedDate: '2025-11-09',
    avatar: avatar5
  },
  {
    id: 6,
    name: 'Kaiya Stanton',
    email: 'exampleemail@mail.com',
    role: 'Admin',
    functions: 'Finance, Customer Support',
    addedDate: '2025-11-09',
    avatar: avatar6
  },
  {
    id: 7,
    name: 'Adison Press',
    email: 'exampleemail@mail.com',
    role: 'Editor',
    functions: 'Operations, IT & Security',
    addedDate: '2025-11-09',
    avatar: avatar7
  },
  {
    id: 8,
    name: 'Zaire Bator',
    email: 'exampleemail@mail.com',
    role: 'Admin',
    functions: 'Sales, Marketing',
    addedDate: '2025-11-09',
    avatar: avatar8
  },
  {
    id: 9,
    name: 'Zain Dokidis',
    email: 'exampleemail@mail.com',
    role: 'User',
    functions: 'Finance, Marketing',
    addedDate: '2025-11-09',
    avatar: avatar9
  },
  {
    id: 10,
    name: 'Brandon Schleifer',
    email: 'exampleemail@mail.com',
    role: 'User',
    functions: 'Customer Support, Sales',
    addedDate: '2025-11-09',
    avatar: avatar10
  },
  {
    id: 11,
    name: 'Brandon Mango',
    email: 'exampleemail@mail.com',
    role: 'Editor',
    functions: 'Operations, Marketing',
    addedDate: '2025-11-09',
    avatar: avatar11
  }
])

const getRoleClass = (role) => {
  return role.toLowerCase()
}






const startEdit = (user) => {
  editingUserId.value = user.id

  const formData = {
    name: user.name,
    email: user.email,
    role: user.role,
    functions: user.functions
      ? user.functions.split(',').map(f => f.trim())
      : []
  }

  editForm.value = structuredClone(formData)
  originalEditForm.value = structuredClone(formData)
}


const isEditChanged = computed(() => {
  if (!originalEditForm.value) return false

  return (
    editForm.value.name !== originalEditForm.value.name ||
    editForm.value.email !== originalEditForm.value.email ||
    editForm.value.role !== originalEditForm.value.role ||
    editForm.value.functions.join(',') !== originalEditForm.value.functions.join(',')
  )
})

const cancelEdit = () => {
  editingUserId.value = null
  editForm.value = {
    name: '',
    email: '',
    role: '',
    functions: []
  }
}

const saveEdit = (userId) => {
  const userIndex = users.value.findIndex(u => u.id === userId)

  if (userIndex !== -1) {
    users.value[userIndex] = {
      ...users.value[userIndex],
      name: editForm.value.name,
      email: editForm.value.email,
      role: editForm.value.role,
      functions: editForm.value.functions.join(', ')
    }
  }

  cancelEdit()
}

const deleteUser = (userId) => {
  userToDeleteId.value = userId
  isOpenDelete.value = true
  document.body.style.overflow = 'hidden'
}

const confirmDeleteUser = () => {
  if (userToDeleteId.value !== null) {
    users.value = users.value.filter(
      u => u.id !== userToDeleteId.value
    )
  }

  closeAllModals()
  userToDeleteId.value = null
}

const isMainActive = ref(false)

function onToggleMain(value) {
  isMainActive.value = value
}

function onRequestOwnerChange(payload) {
  console.log('request-owner-change:', payload)
}
</script>

<template>
    <div class="wrapper">
        <Header @toggle-main="onToggleMain" @toggleSidebar="sidebarOpen = !sidebarOpen" @open="onNotificationsOpen"></Header>
        <main class="main" :class="{ active: isMainActive }">
            <div class="container">
                <div class="main-wrapper">
                    <Hero></Hero>
                    <div class="users">
                        <div class="users__inner">
                            <div class="users__header">
                                <div class="users__title">Users</div>
                                <div class="users__buttons">
                                    <button class="users__button--white" @click="openManageFunctionsModal">Manage Functions</button>
                                    <button class="users__button--black"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18.3333 10.0001C18.3333 5.39768 14.6023 1.66672 9.99996 1.66672C5.39758 1.66672 1.66663 5.39768 1.66663 10.0001C1.66663 14.6024 5.39758 18.3334 9.99996 18.3334C14.6023 18.3334 18.3333 14.6024 18.3333 10.0001Z" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9.99996 6.66672V13.3334M13.3333 10.0001H6.66663" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                    Add new user</button>
                                </div>
                            </div>
                            <div class="users-main">
                                <div class="users-details">
                                    <div class="users-details__header">User details</div>
                                    <div class="users-details__inner">
                                        <div class="users-details__toolbar">
                                            <div class="users-details__input-wrapper">
                                                <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M11.6667 11.666L14.6667 14.666" stroke="#7A7482" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.3333 7.33398C13.3333 4.02028 10.647 1.33398 7.33325 1.33398C4.01955 1.33398 1.33325 4.02028 1.33325 7.33398C1.33325 10.6477 4.01955 13.334 7.33325 13.334C10.647 13.334 13.3333 10.6477 13.3333 7.33398Z" stroke="#7A7482" stroke-linejoin="round"/></svg>
                                                <input placeholder="Search user name, email" type="text" class="users-details__input">
                                            </div>
                                            <button><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2.08325 7.5H5.41659" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.08325 11.6666H5.41659" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.08325 3.33336H15.4166" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.4462 14.1963L17.9166 16.6667M16.6666 11.25C16.6666 8.94886 14.8011 7.08336 12.4999 7.08336C10.1988 7.08336 8.33325 8.94886 8.33325 11.25C8.33325 13.5512 10.1988 15.4167 12.4999 15.4167C14.8011 15.4167 16.6666 13.5512 16.6666 11.25Z" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                            All roles
                                            </button>
                                            <button><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2.08325 7.5H5.41659" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.08325 11.6666H5.41659" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.08325 3.33336H15.4166" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.4462 14.1963L17.9166 16.6667M16.6666 11.25C16.6666 8.94886 14.8011 7.08336 12.4999 7.08336C10.1988 7.08336 8.33325 8.94886 8.33325 11.25C8.33325 13.5512 10.1988 15.4167 12.4999 15.4167C14.8011 15.4167 16.6666 13.5512 16.6666 11.25Z" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                            All functions
                                            </button>
                                        </div>
                                        <div class="user-table__wrapper">
                                        <table class="user-table">
                                            <thead>
                                            <tr>
                                                <th>User</th>
                                                <th>Email</th>
                                                <th>Role</th>
                                                <th>Functions</th>
                                                <th>Added Date</th>
                                                <th>
                                                    <div class="actions">
                                                        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M13.6875 3.83757L14.5125 3.01258C15.196 2.32914 16.3041 2.32914 16.9875 3.01258C17.6709 3.69603 17.6709 4.80411 16.9875 5.48756L16.1625 6.31255M13.6875 3.83757L8.13806 9.387C7.71514 9.81 7.41512 10.3398 7.27006 10.9201L6.66675 13.3333L9.08 12.73C9.66025 12.585 10.1901 12.2849 10.6131 11.862L16.1625 6.31255M13.6875 3.83757L16.1625 6.31255" stroke="#110E12" stroke-linejoin="round"/><path d="M15.8333 11.2493C15.8333 13.9889 15.8332 15.3587 15.0767 16.2807C14.9382 16.4494 14.7834 16.6042 14.6146 16.7427C13.6927 17.4993 12.3228 17.4993 9.58325 17.4993H9.16667C6.02397 17.4993 4.45263 17.4993 3.47632 16.523C2.50002 15.5468 2.5 13.9753 2.5 10.8327V10.416C2.5 7.67645 2.5 6.30667 3.25662 5.38472C3.39514 5.21593 3.54992 5.06116 3.7187 4.92263C4.64066 4.16602 6.01043 4.16602 8.75 4.16602" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.25 4.58398L15.7336 12.1788C15.6016 14.1191 15.5357 15.0894 15.0007 15.7869C14.7361 16.1318 14.3956 16.4228 14.0006 16.6416C13.2017 17.084 12.1325 17.084 9.99392 17.084C7.8526 17.084 6.78192 17.084 5.98254 16.6407C5.58733 16.4216 5.24667 16.13 4.98223 15.7846C4.4474 15.086 4.38287 14.1144 4.25384 12.1713L3.75 4.58398" stroke="#110E12" stroke-linecap="round"/><path d="M2.5 4.58268H17.5M13.3797 4.58268L12.8109 3.40912C12.433 2.62957 12.244 2.23978 11.9181 1.99669C11.8458 1.94277 11.7693 1.8948 11.6892 1.85327C11.3283 1.66602 10.8951 1.66602 10.0287 1.66602C9.14067 1.66602 8.69667 1.66602 8.32973 1.86112C8.24842 1.90436 8.17082 1.95427 8.09774 2.01032C7.76803 2.26327 7.58386 2.66731 7.21551 3.4754L6.71077 4.58268" stroke="#110E12" stroke-linecap="round"/></svg>
                                                    </div>
                                                </th>
                                            </tr>
                                            </thead>
                                            <tbody>
                                            <tr v-for="user in users" :key="user.id" :class="{ 'editing': editingUserId === user.id }">
                                              <td>
                                                <div class="user-cell" v-if="editingUserId !== user.id">
                                                    <img :src="user.avatar" :alt="user.name" class="users-avatar">
                                                    <span>{{ user.name }}</span>
                                                </div>
                                                  <input v-else type="text" v-model="editForm.name" class="edit-input" placeholder="Enter full name">
                                              </td>
                                              <td>
                                                <span v-if="editingUserId !== user.id">{{ user.email }}</span>
                                                <input v-else type="email" v-model="editForm.email" class="edit-input" placeholder="Enter email">
                                                </td>
                                              <td>
                                                <span v-if="editingUserId !== user.id" class="role-badge" :class="getRoleClass(user.role)">
                                                  {{ user.role }}
                                                </span>
                                                <RoleDropdown v-else v-model="editForm.role" />
                                              </td>
                                              <td>            
                                                <span v-if="editingUserId !== user.id">{{ Array.isArray(user.functions) ? user.functions.join(', ') : user.functions}}</span>
                                                <FunctionsModal v-else v-model="editForm.functions" />
                                              </td>
                                                <td>{{ user.addedDate }}</td>
                                                <td>
                                                <div class="actions" v-if="editingUserId !== user.id">
                                                    <button class="icon-btn" @click="startEdit(user)" title="Edit">
                                                        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M13.6875 3.83757L14.5125 3.01258C15.196 2.32914 16.3041 2.32914 16.9875 3.01258C17.6709 3.69603 17.6709 4.80411 16.9875 5.48756L16.1625 6.31255M13.6875 3.83757L8.13806 9.387C7.71514 9.81 7.41512 10.3398 7.27006 10.9201L6.66675 13.3333L9.08 12.73C9.66025 12.585 10.1901 12.2849 10.6131 11.862L16.1625 6.31255M13.6875 3.83757L16.1625 6.31255" stroke="#110E12" stroke-linejoin="round"/><path d="M15.8333 11.2493C15.8333 13.9889 15.8332 15.3587 15.0767 16.2807C14.9382 16.4494 14.7834 16.6042 14.6146 16.7427C13.6927 17.4993 12.3228 17.4993 9.58325 17.4993H9.16667C6.02397 17.4993 4.45263 17.4993 3.47632 16.523C2.50002 15.5468 2.5 13.9753 2.5 10.8327V10.416C2.5 7.67645 2.5 6.30667 3.25662 5.38472C3.39514 5.21593 3.54992 5.06116 3.7187 4.92263C4.64066 4.16602 6.01043 4.16602 8.75 4.16602" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                    </button>
                                                    <button class="icon-btn" @click="deleteUser(user.id)" title="Delete">
                                                        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.25 4.58398L15.7336 12.1788C15.6016 14.1191 15.5357 15.0894 15.0007 15.7869C14.7361 16.1318 14.3956 16.4228 14.0006 16.6416C13.2017 17.084 12.1325 17.084 9.99392 17.084C7.8526 17.084 6.78192 17.084 5.98254 16.6407C5.58733 16.4216 5.24667 16.13 4.98223 15.7846C4.4474 15.086 4.38287 14.1144 4.25384 12.1713L3.75 4.58398" stroke="#110E12" stroke-linecap="round"/><path d="M2.5 4.58268H17.5M13.3797 4.58268L12.8109 3.40912C12.433 2.62957 12.244 2.23978 11.9181 1.99669C11.8458 1.94277 11.7693 1.8948 11.6892 1.85327C11.3283 1.66602 10.8951 1.66602 10.0287 1.66602C9.14067 1.66602 8.69667 1.66602 8.32973 1.86112C8.24842 1.90436 8.17082 1.95427 8.09774 2.01032C7.76803 2.26327 7.58386 2.66731 7.21551 3.4754L6.71077 4.58268" stroke="#110E12" stroke-linecap="round"/></svg>
                                                    </button>
                                                </div>
                                                <div class="actions" v-else>
                                                    <button class="icon-btn save-btn" :class="{ 'save-btn--disabled': !isEditChanged }" :disabled="!isEditChanged" @click="saveEdit(user.id)" title="Save">
                                                      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="currentColor" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                    </button>
                                                    <button class="icon-btn cancel-btn" @click="cancelEdit" title="Cancel">
                                                      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18.3334 9.99935C18.3334 5.39697 14.6024 1.66602 10.0001 1.66602C5.39771 1.66602 1.66675 5.39697 1.66675 9.99935C1.66675 14.6017 5.39771 18.3327 10.0001 18.3327C14.6024 18.3327 18.3334 14.6017 18.3334 9.99935Z" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M12.4995 12.5L7.5 7.5M7.50053 12.5L12.5 7.5" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                    </button>
                                                  </div>
                                                </td>
                                            </tr>
                                            </tbody>
                                        </table>
                                        </div>
                                        <div class="users__pagination">
                                            <Pagination :total="14" :perPage="11" :currentPage="page" @update:currentPage="page = $event"/>
                                        </div>
                                    </div>
                                </div>
                              <RolesPermissions @request-owner-change="onRequestOwnerChange" />
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>



<transition name="overlay-fade">
    <div class="overlay" v-if="isOpenManageFunctions" @click="closeAllModals"></div>
</transition>

  <div v-if="isOpenManageFunctions" class="manage-modal">
      <div class="manage-modal-content">
        <div class="manage-modal-header">
          <h2>Manage Functions</h2>
          <button @click="closeAllModals"><svg width="18" height="18" viewBox="0 0 18 18" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.7484 16.75L0.75 0.75M0.751706 16.75L16.75 0.75" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        </div>

        <div class="manage-modal-body">
          <div class="manage-modal-functions">
            <div v-for="(func, index) in functions" :key="index" class="manage-modal-function-item">
              <span>{{ func }}</span>
              <button @click="deleteFunctionManageFunctions(index)" class="manage-modal-delete-button"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.25 4.58398L15.7336 12.1788C15.6016 14.1191 15.5357 15.0894 15.0007 15.7869C14.7361 16.1318 14.3956 16.4228 14.0006 16.6416C13.2017 17.084 12.1325 17.084 9.99392 17.084C7.8526 17.084 6.78192 17.084 5.98254 16.6407C5.58733 16.4216 5.24667 16.13 4.98223 15.7846C4.4474 15.086 4.38287 14.1144 4.25384 12.1713L3.75 4.58398" stroke="#110E12" stroke-linecap="round"/><path d="M2.5 4.58268H17.5M13.3797 4.58268L12.8109 3.40912C12.433 2.62957 12.244 2.23978 11.9181 1.99669C11.8458 1.94277 11.7693 1.8948 11.6892 1.85327C11.3283 1.66602 10.8951 1.66602 10.0287 1.66602C9.14067 1.66602 8.69667 1.66602 8.32973 1.86112C8.24842 1.90436 8.17082 1.95427 8.09774 2.01032C7.76803 2.26327 7.58386 2.66731 7.21551 3.4754L6.71077 4.58268" stroke="#110E12" stroke-linecap="round"/></svg></button>
            </div>

            <div class="manage-modal-function-item manage-modal-new-function">
              <input v-model="newFunction" @keyup.enter="addFunctionManageFunctions" type="text" placeholder="New function" class="manage-modal-new-function-input"/>
              <button @click="addFunctionManageFunctions" class="manage-modal-add-button" :disabled="!newFunction.trim()"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1666 2.78087C12.9409 2.07182 11.5178 1.66602 9.99996 1.66602C5.39758 1.66602 1.66663 5.39697 1.66663 9.99935C1.66663 14.6017 5.39758 18.3327 9.99996 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1666 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66663 10.416C6.66663 10.416 7.91663 10.416 9.58329 13.3327C9.58329 13.3327 14.2156 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
              </button>
            </div>
          </div>

          <button @click="addFunctionManageFunctions" class="manage-modal-add-new-button" :disabled="!newFunction.trim()"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18.3334 9.99935C18.3334 5.39697 14.6024 1.66602 10.0001 1.66602C5.39771 1.66602 1.66675 5.39697 1.66675 9.99935C1.66675 14.6017 5.39771 18.3327 10.0001 18.3327C14.6024 18.3327 18.3334 14.6017 18.3334 9.99935Z" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M10.0001 6.66602V13.3327M13.3334 9.99935H6.66675" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
            Add new function
          </button>
        </div>

        <div class="manage-modal-footer">
          <button @click="closeAllModals" class="manage-modal-cancel-button">Cancel</button>
          <button @click="saveChanges" class="manage-modal-save-button">Save Changes</button>
        </div>
      </div>
    </div>


<transition name="overlay-fade">
    <div class="overlay" v-if="isOpenDelete" @click="closeAllModals"></div>
</transition>

<div class="users-delete-modal" v-if="isOpenDelete">
  <div class="users-delete-modal__inner">
    <div class="users-delete-modal__header">
      <h3>Are you sure you want to delete the user Kierra Herwitz?</h3>
      <button @click="closeAllModals"><svg width="18" height="18" viewBox="0 0 18 18" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.7484 16.75L0.75 0.75M0.751706 16.75L16.75 0.75" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    </div>
    <div class="users-delete-modal__info">
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M9.9999 18.3327C14.6023 18.3327 18.3332 14.6017 18.3332 9.99935C18.3332 5.39698 14.6023 1.66602 9.9999 1.66602C5.39753 1.66602 1.66656 5.39698 1.66656 9.99935C1.66656 14.6017 5.39753 18.3327 9.9999 18.3327Z" stroke="#7A7482" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M10 6.66602V10.416" stroke="#7A7482" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M10 13.3242V13.3326" stroke="#7A7482" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
      <p>Deleting this user will permanently erase all of their data. This action cannot be undone.</p>
    </div>
    <div class="users-delete-modal__footer">
      <button class="manage-modal-cancel-button" @click="confirmDeleteUser">Delete</button>
      <button class="manage-modal-save-button" @click="closeAllModals">Cancel</button>
    </div>
  </div>
</div>
</template>