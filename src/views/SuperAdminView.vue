<script setup>
import { ref, watch, computed } from 'vue'

import HeaderSuper from '../components/HeaderSuper.vue';
import SuperAdminStats from '../components/SuperAdminStats.vue';
import SuperSidebar from '../components/SuperSidebar.vue';
import Pagination from '../components/Pagination.vue';
import SuperAdminUserStats from '../components/SuperAdminUserStats.vue';

const page = ref(1);
const sidebarOpen = ref(false);
const minYear = 2020;
const maxYear = 2026;
const startDate = ref(null);
const endDate = ref(null);
const currentYear = ref(2026);
const currentMonth = ref(5);
const isExportOpen = ref(false);
const activeModal = ref(null);
const modalFilter = ref(false)
const originalEditForm = ref(null)
const isOpenManageFunctions = ref(false);
const isOpenDelete = ref(false);
const newFunction = ref('')
const userToDeleteId = ref(null)
const isSuperUserOpen = ref(false)
const selectedUser = ref(null)
const superadmin = ref(true)


const toggleExport = () => {
  isExportOpen.value = !isExportOpen.value
  modalFilter.value = false;
}

const users = ref([
  {
    id: 1,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Active',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'Admin',
    functions: 'Finance, Marketing',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
    {
    id: 2,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Active',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'User',
    functions: 'Sales, Operations',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
    {
    id: 3,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Churned',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'Editor',
    functions: 'Finance, Sales',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
    {
    id: 4,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Active',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'User',
    functions: 'IT & Security, HR',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
    {
    id: 5,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Trial',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'User',
    functions: 'HR, Marketing',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
    {
    id: 6,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Active',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'Admin',
    functions: 'Finance, Customer Support',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
    {
    id: 7,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Active',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'Editor',
    functions: 'Operations, IT & Security',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
      {
    id: 8,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Suspended',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'Admin',
    functions: 'Sales, Marketing',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
      {
    id: 9,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Active',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'User',
    functions: 'Finance, Marketing',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
      {
    id: 10,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Active',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'User',
    functions: 'Customer Support, Sales',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },
      {
    id: 11,
    name: 'Kierra Herwitz',
    email: 'exampleemail@mail.com',
    status: 'Active',
    plan: 'Business',
    signupDate: '2025-11-09',
    addedDocs: '1 541',
    searches: '7 541',
    addedUsers: '125',
    role: 'Editor',
    functions: 'Operations, Marketing',
    addedDate: '2025-11-09',
    avatar: '/src/assets/images/user-1.svg'
  },

])

const getRoleClass = (status) => {
  return status.toLowerCase()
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
  isOpen.value = false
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


const toggleRole = (roleId) => {
  const role = roles.value.find(r => r.id === roleId)
  if (role) {
    role.isExpanded = !role.isExpanded
  }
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



watch(sidebarOpen, (value) => {
  document.body.style.overflow = value ? "hidden" : "";
});


const displayedRange = computed(() => {
  if (!startDate.value) return "All period";

  const options = { day: "numeric", month: "short", year: "numeric" };

  const start = startDate.value.toLocaleDateString("en-US", options);

  if (!endDate.value) return start;

  const end = endDate.value.toLocaleDateString("en-US", options);

  return `${start} - ${end}`;
});
const toggleCalendar = () => {
  activeModal.value = activeModal.value === "calendar" ? null : "calendar";
  modalFilter.value = false;
};


const daysInMonth = (year, month) => new Date(year, month + 1, 0).getDate();

function normalizeDate(date) {
  return new Date(date.getFullYear(), date.getMonth(), date.getDate());
}

const calendarDays = computed(() => {
  const firstDay = new Date(currentYear.value, currentMonth.value, 1).getDay();
  const offset = (firstDay + 6) % 7;

  const days = [];

  const prevMonth = currentMonth.value === 0 ? 11 : currentMonth.value - 1;
  const prevMonthYear =
    currentMonth.value === 0 ? currentYear.value - 1 : currentYear.value;

  const prevMonthDays = daysInMonth(prevMonthYear, prevMonth);

  for (let i = offset - 1; i >= 0; i--) {
    days.push({
      day: prevMonthDays - i,
      date: new Date(prevMonthYear, prevMonth, prevMonthDays - i),
      class: "prev-month",
    });
  }

  const totalDays = daysInMonth(currentYear.value, currentMonth.value);

  for (let i = 1; i <= totalDays; i++) {
    const date = new Date(currentYear.value, currentMonth.value, i);
    days.push({
      day: i,
      date,
      class: getDayClass(date),
    });
  }

  const nextMonth = currentMonth.value === 11 ? 0 : currentMonth.value + 1;
  const nextMonthYear =
    currentMonth.value === 11 ? currentYear.value + 1 : currentYear.value;

  let nextDay = 1;
  while (days.length < 42) {
    const date = new Date(nextMonthYear, nextMonth, nextDay);
    days.push({
      day: nextDay,
      date,
      class: "next-month",
    });
    nextDay++;
  }

  const weeks = Math.ceil(days.length / 7);

  const lastWeek = days.slice((weeks - 1) * 7, weeks * 7);

  const hasCurrentMonth = lastWeek.some(d => d.class !== "next-month");

  if (!hasCurrentMonth) {
    days.splice(-7);
  }

  return days;
});

function getDayClass(date) {
  if (!startDate.value) return "";

  const t = normalizeDate(date).getTime();
  const a = startDate.value ? normalizeDate(startDate.value).getTime() : null;
  const b = endDate.value ? normalizeDate(endDate.value).getTime() : null;

  if (a && !b) {
    return t === a ? "selected start" : "";
  }

  if (t === a) return "selected start";
  if (t === b) return "selected end";
  if (b && t > a && t < b) return "selected";

  return "";
}

function selectDay(dayObj) {
  if (!dayObj.date) return;

  const date = normalizeDate(dayObj.date);

  if (!startDate.value || (startDate.value && endDate.value)) {
    startDate.value = date;
    endDate.value = null;
    return;
  }

  if (date < startDate.value) {
    endDate.value = startDate.value;
    startDate.value = date;
  } else {
    endDate.value = date;
  }
}

function nextMonth() {
  if (currentYear.value === maxYear && currentMonth.value === 11) return;

  if (currentMonth.value === 11) {
    currentMonth.value = 0;
    currentYear.value++;
  } else {
    currentMonth.value++;
  }
}

function prevMonth() {
  if (currentYear.value === minYear && currentMonth.value === 0) return;

  if (currentMonth.value === 0) {
    currentMonth.value = 11;
    currentYear.value--;
  } else {
    currentMonth.value--;
  }
}

function clearDates() {
  startDate.value = null;
  endDate.value = null;
}


function nextYear() {
  if (currentYear.value >= maxYear) return;
  currentYear.value++;
}

function prevYear() {
  if (currentYear.value <= minYear) return;
  currentYear.value--;
}


const openMenuId = ref(null)
const menuPositions = ref({})
const menuButtons = ref({})

const toggleMenu = (id) => {
  openMenuId.value = openMenuId.value === id ? null : id
}


const getMenuPosition = (id) => {
  const pos = menuPositions.value[id]
  if (!pos) return {}

  return {
    position: 'absolute',
    top: pos.top + 'px',
    left: pos.left + 'px'
  }
}

const closeMenu = () => {
  openMenuId.value = null
}

const handleViewDetails = (user) => {
  selectedUser.value = user
  superadmin.value = false;
  isSuperUserOpen.value = true;
  closeMenu()
}

const handleEdit = (index) => {
  console.log('Edit item', index, tableData[index])
  closeMenu()
}

const handleDelete = (index) => {
  console.log('Delete item', index, tableData[index])
  closeMenu()
}

const activeOption = ref('active')

const setOption = (option) => {
  activeOption.value = option
}
const isMainActive = ref(false)

function onToggleMain(value) {
  isMainActive.value = value
}
</script>

<template>
    <div class="wrapper">
        <HeaderSuper @toggleSidebar="sidebarOpen = !sidebarOpen"></HeaderSuper>
        <main class="main main-super" v-if="superadmin">
            <div class="container">
                <div class="main-layout">
                    <SuperSidebar :open="sidebarOpen"></SuperSidebar>
                    <div class="main-content">
                      <div class="superadmin__header">
                        <h2>Clients Overview</h2>
                        <div class="superadmin-header__buttons">
                          <div class="calendar">
                            <button @click="toggleCalendar"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M9.16675 10.8334H13.3334H9.16675ZM6.66675 10.8334H6.67423H6.66675ZM10.8334 14.1667H6.66675H10.8334ZM13.3334 14.1667H13.3259H13.3334Z" fill="#110E12"/><path d="M9.16675 10.8334H13.3334M6.66675 10.8334H6.67423M10.8334 14.1667H6.66675M13.3334 14.1667H13.3259" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M15 1.66664V3.33331V1.66664ZM5 1.66664V3.33331V1.66664Z" fill="#110E12"/><path d="M15 1.66664V3.33331M5 1.66664V3.33331" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.08325 10.2027C2.08325 6.57162 2.08325 4.75607 3.12669 3.62803C4.17012 2.5 5.84949 2.5 9.20825 2.5H10.7916C14.1503 2.5 15.8298 2.5 16.8732 3.62803C17.9166 4.75607 17.9166 6.57162 17.9166 10.2027V10.6307C17.9166 14.2618 17.9166 16.0773 16.8732 17.2053C15.8298 18.3333 14.1503 18.3333 10.7916 18.3333H9.20825C5.84949 18.3333 4.17012 18.3333 3.12669 17.2053C2.08325 16.0773 2.08325 14.2618 2.08325 10.6307V10.2027Z" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.5 6.66664H17.5H2.5Z" fill="#110E12"/><path d="M2.5 6.66664H17.5" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>{{ displayedRange }}</button>
                            <div v-if="activeModal === 'calendar'" class="calendar-widget">
                            <div class="calendar-widget__header">
                              <div class="calendar-header-group">
                                <button v-if="currentYear > minYear" @click="prevYear" :disabled="currentYear === minYear" class="calendar-nav prev"><svg width="6" height="8" viewBox="0 0 6 8" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M0.253761 4.58241C-0.0845873 4.32115 -0.0845871 3.67885 0.253761 3.41759L4.55759 0.0943168C4.90074 -0.170652 5.33333 0.154128 5.33333 0.676727L5.33333 7.32327C5.33333 7.84587 4.90074 8.17065 4.5576 7.90568L0.253761 4.58241Z" fill="#110E12"/></svg></button>
                                <span class="calendar-title">{{ currentYear }}</span>
                                <button v-if="currentYear < maxYear" @click="nextYear" :disabled="currentYear === maxYear" class="calendar-nav next"><svg width="6" height="8" viewBox="0 0 6 8" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M5.07949 4.58241C5.41784 4.32115 5.41784 3.67885 5.07949 3.41759L0.775656 0.0943172C0.432507 -0.170651 -8.18821e-05 0.154129 -8.18593e-05 0.676728L-8.15687e-05 7.32327C-8.15459e-05 7.84587 0.432507 8.17065 0.775657 7.90568L5.07949 4.58241Z" fill="#110E12"/></svg></button>
                              </div>
                            
                              <div class="calendar-header-group">
                                <button @click="prevMonth" class="calendar-nav prev"><svg width="6" height="8" viewBox="0 0 6 8" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M0.253761 4.58241C-0.0845873 4.32115 -0.0845871 3.67885 0.253761 3.41759L4.55759 0.0943168C4.90074 -0.170652 5.33333 0.154128 5.33333 0.676727L5.33333 7.32327C5.33333 7.84587 4.90074 8.17065 4.5576 7.90568L0.253761 4.58241Z" fill="#110E12"/></svg></button>
                                <span class="calendar-title">{{ new Date(currentYear, currentMonth).toLocaleString('en', { month: 'long' }) }}</span>
                                <button @click="nextMonth" class="calendar-nav next"><svg width="6" height="8" viewBox="0 0 6 8" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M5.07949 4.58241C5.41784 4.32115 5.41784 3.67885 5.07949 3.41759L0.775656 0.0943172C0.432507 -0.170651 -8.18821e-05 0.154129 -8.18593e-05 0.676728L-8.15687e-05 7.32327C-8.15459e-05 7.84587 0.432507 8.17065 0.775657 7.90568L5.07949 4.58241Z" fill="#110E12"/></svg></button>
                              </div>
                            </div>

                            <div class="calendar-widget__weekdays">
                              <span>Mo</span><span>Tu</span><span>We</span><span>Th</span><span>Fr</span><span>Sa</span><span>Su</span>
                            </div>
                              <div class="calendar-widget__grid">
                                <span v-for="day in calendarDays" :key="day.date" class="day" :class="day.class" @click="selectDay(day)">{{ day.day }}</span>
                              </div>
                            <div class="calendar-widget__footer">
                              <button class="btn-clear" @click="clearDates">Clear all</button>
                              <button class="btn-apply" @click="closeModals">Apply</button>
                            </div>
                          </div>
                        </div>

                        <div class="export">
                          <button class="recent__export" @click="toggleExport"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10.0001 12.0833V3.75M10.0001 12.0833C9.41658 12.0833 8.32636 10.4214 7.91675 10M10.0001 12.0833C10.5836 12.0833 11.6738 10.4214 12.0834 10" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16.6666 13.75C16.6666 15.8183 16.2349 16.25 14.1666 16.25H5.83325C3.76492 16.25 3.33325 15.8183 3.33325 13.75" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                            Export
                          </button>
                          <div class="export-modal" v-if="isExportOpen">
                            <div class="export-modal__inner">
                              <button><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M8.00016 9.66667V3M8.00016 9.66667C7.53336 9.66667 6.66118 8.33713 6.3335 8M8.00016 9.66667C8.46696 9.66667 9.33916 8.33713 9.66683 8" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.3332 11C13.3332 12.6547 12.9878 13 11.3332 13H4.6665C3.01184 13 2.6665 12.6547 2.6665 11" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                              PDF
                              </button>
                              <button><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M8.00016 9.66667V3M8.00016 9.66667C7.53336 9.66667 6.66118 8.33713 6.3335 8M8.00016 9.66667C8.46696 9.66667 9.33916 8.33713 9.66683 8" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.3332 11C13.3332 12.6547 12.9878 13 11.3332 13H4.6665C3.01184 13 2.6665 12.6547 2.6665 11" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                              XLS
                              </button>
                            </div>
                          </div>
                        </div>
                        </div>
                      </div>
                        <SuperAdminStats></SuperAdminStats>
                        <div class="users-details superadmin-details">
                            <div class="users-details__inner superadmin-details__inner">
                                <div class="users-details__toolbar">
                                    <div class="users-details__input-wrapper">
                                        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M11.6667 11.666L14.6667 14.666" stroke="#7A7482" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.3333 7.33398C13.3333 4.02028 10.647 1.33398 7.33325 1.33398C4.01955 1.33398 1.33325 4.02028 1.33325 7.33398C1.33325 10.6477 4.01955 13.334 7.33325 13.334C10.647 13.334 13.3333 10.6477 13.3333 7.33398Z" stroke="#7A7482" stroke-linejoin="round"/></svg>
                                        <input placeholder="Search user name, email" type="text" class="users-details__input">
                                    </div>
                                    <button><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2.08325 7.5H5.41659" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.08325 11.6666H5.41659" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.08325 3.33336H15.4166" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.4462 14.1963L17.9166 16.6667M16.6666 11.25C16.6666 8.94886 14.8011 7.08336 12.4999 7.08336C10.1988 7.08336 8.33325 8.94886 8.33325 11.25C8.33325 13.5512 10.1988 15.4167 12.4999 15.4167C14.8011 15.4167 16.6666 13.5512 16.6666 11.25Z" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                    All status
                                    </button>
                                </div>
                                <div class="user-table__wrapper">
                                    <table class="user-table superadmin-table">
                                        <thead>
                                        <tr>
                                            <th>Client</th>
                                            <th>Email</th>
                                            <th>Status</th>
                                            <th>Plan</th>
                                            <th>Signup date</th>
                                            <th>Added docs</th>
                                            <th>Searches</th>
                                            <th>Added Users</th>
                                            <th><span></span></th>
                                        </tr>
                                        </thead>
                                        <tbody>
                                        <tr v-for="(user, index) in users" :key="user.id">
                                            <td>
                                            <div class="user-cell">
                                                <img :src="user.avatar" :alt="user.name" class="users-avatar">
                                                <span>{{ user.name }}</span>
                                            </div>
                                            </td>
                                            <td>{{ user.email }}</td>
                                            <td><span class="role-badge role-badge--superadmin" :class="getRoleClass(user.status)">{{ user.status }}</span>
                                            </td>
                                            <td>{{ user.plan }}</td>
                                            <td>{{ user.signupDate }}</td>
                                            <td>{{ user.addedDocs }}</td>
                                            <td>{{ user.searches }}</td>
                                            <td>{{ user.addedUsers }}</td>
                                            <td>
                                              <div class="button-wrapper">
                                                <button :ref="el => (menuButtons[user.id] = el)" @click.stop="toggleMenu(user.id)"><svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.9954 15.582C16.7318 15.582 17.3288 16.179 17.3288 16.9154C17.3288 17.6518 16.7318 18.2487 15.9954 18.2487C15.259 18.2487 14.6621 17.6518 14.6621 16.9154C14.6621 16.179 15.259 15.582 15.9954 15.582Z" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.9954 7.58203C16.7318 7.58203 17.3288 8.17899 17.3288 8.91536C17.3288 9.65174 16.7318 10.2487 15.9954 10.2487C15.259 10.2487 14.6621 9.65174 14.6621 8.91536C14.6621 8.17899 15.259 7.58203 15.9954 7.58203Z" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.9954 23.582C16.7318 23.582 17.3288 24.179 17.3288 24.9154C17.3288 25.6518 16.7318 26.2487 15.9954 26.2487C15.259 26.2487 14.6621 25.6518 14.6621 24.9154C14.6621 24.179 15.259 23.582 15.9954 23.582Z" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
                                                <div v-if="openMenuId === user.id" class="menu-overlay" @click="closeMenu">
                                                  <div class="table__item-modal" :style="getMenuPosition(user.id)" @click.stop>
                                                      <div class="table__item-modal-inner">
                                                          <button @click="handleViewDetails(user)"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M1.66675 7.74935C1.66675 4.76379 1.66675 3.27101 2.59424 2.34351C3.52174 1.41602 5.01452 1.41602 8.00008 1.41602C10.9856 1.41602 12.4784 1.41602 13.4059 2.34351C14.3334 3.27101 14.3334 4.76379 14.3334 7.74935C14.3334 10.7349 14.3334 12.2277 13.4059 13.1552C12.4784 14.0827 10.9856 14.0827 8.00008 14.0827C5.01452 14.0827 3.52174 14.0827 2.59424 13.1552C1.66675 12.2277 1.66675 10.7349 1.66675 7.74935Z" stroke="#110E12"/><path d="M7.33325 4.41602H11.3333" stroke="#110E12" stroke-linecap="round"/><path d="M4.66675 4.41602H5.33341" stroke="#110E12" stroke-linecap="round"/><path d="M4.66675 7.75H5.33341" stroke="#110E12" stroke-linecap="round"/><path d="M4.66675 11.084H5.33341" stroke="#110E12" stroke-linecap="round"/><path d="M7.33325 7.75H11.3333" stroke="#110E12" stroke-linecap="round"/><path d="M7.33325 11.084H11.3333" stroke="#110E12" stroke-linecap="round"/></svg>
                                                            View details
                                                          </button>
                                                          <button @click="handleEdit(index)"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10.95 3.07006L11.61 2.41007C12.1568 1.86331 13.0432 1.86331 13.59 2.41007C14.1367 2.95683 14.1367 3.84329 13.59 4.39005L12.93 5.05004M10.95 3.07006L6.51043 7.5096C6.17209 7.848 5.93207 8.27187 5.81602 8.73607L5.33337 10.6667L7.26397 10.184C7.72817 10.068 8.15204 9.82793 8.49044 9.4896L12.93 5.05004M10.95 3.07006L12.93 5.05004" stroke="#110E12" stroke-linejoin="round"/><path d="M12.6666 8.9987C12.6666 11.1904 12.6666 12.2862 12.0613 13.0238C11.9505 13.1588 11.8267 13.2826 11.6917 13.3934C10.9541 13.9987 9.85827 13.9987 7.6666 13.9987H7.33333C4.81917 13.9987 3.56211 13.9987 2.78106 13.2176C2.00002 12.4366 2 11.1795 2 8.66536V8.33203C2 6.14038 2 5.04456 2.60529 4.30699C2.71611 4.17196 2.83993 4.04814 2.97496 3.93732C3.71253 3.33203 4.80835 3.33203 7 3.33203" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                            Edit
                                                          </button>
                                                          <button @click="handleDelete(index)"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M13 3.66797L12.5869 9.74379C12.4813 11.2961 12.4285 12.0723 12.0005 12.6303C11.7889 12.9062 11.5165 13.1391 11.2005 13.314C10.5614 13.668 9.706 13.668 7.99513 13.668C6.28208 13.668 5.42553 13.668 4.78603 13.3134C4.46987 13.1381 4.19733 12.9048 3.98579 12.6285C3.55792 12.0695 3.5063 11.2923 3.40307 9.73779L3 3.66797" stroke="#110E12" stroke-linecap="round"/><path d="M2 3.66536H14M10.7038 3.66536L10.2487 2.72652C9.9464 2.10287 9.7952 1.79104 9.53447 1.59657C9.47667 1.55343 9.4154 1.51506 9.35133 1.48183C9.0626 1.33203 8.71607 1.33203 8.023 1.33203C7.31253 1.33203 6.95733 1.33203 6.66379 1.48811C6.59873 1.5227 6.53665 1.56263 6.47819 1.60748C6.21443 1.80983 6.06709 2.13306 5.77241 2.77954L5.36861 3.66536" stroke="#110E12" stroke-linecap="round"/></svg>
                                                            Delete
                                                          </button>
                                                      </div>
                                                  </div>
                                              </div>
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
                    </div>
                </div>
            </div>
        </main>
    </div>


    <div class="superuser" v-if="isSuperUserOpen">
      <div class="superuser__inner">
        <div class="superadmin__header superuser__header">
          <h2>Users details by {{ selectedUser.name }}</h2>
          <div class="superadmin-header__buttons">
            <div class="calendar">
              <button @click="toggleCalendar"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M9.16675 10.8334H13.3334H9.16675ZM6.66675 10.8334H6.67423H6.66675ZM10.8334 14.1667H6.66675H10.8334ZM13.3334 14.1667H13.3259H13.3334Z" fill="#110E12"/><path d="M9.16675 10.8334H13.3334M6.66675 10.8334H6.67423M10.8334 14.1667H6.66675M13.3334 14.1667H13.3259" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M15 1.66664V3.33331V1.66664ZM5 1.66664V3.33331V1.66664Z" fill="#110E12"/><path d="M15 1.66664V3.33331M5 1.66664V3.33331" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.08325 10.2027C2.08325 6.57162 2.08325 4.75607 3.12669 3.62803C4.17012 2.5 5.84949 2.5 9.20825 2.5H10.7916C14.1503 2.5 15.8298 2.5 16.8732 3.62803C17.9166 4.75607 17.9166 6.57162 17.9166 10.2027V10.6307C17.9166 14.2618 17.9166 16.0773 16.8732 17.2053C15.8298 18.3333 14.1503 18.3333 10.7916 18.3333H9.20825C5.84949 18.3333 4.17012 18.3333 3.12669 17.2053C2.08325 16.0773 2.08325 14.2618 2.08325 10.6307V10.2027Z" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.5 6.66664H17.5H2.5Z" fill="#110E12"/><path d="M2.5 6.66664H17.5" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>{{ displayedRange }}</button>
              <div v-if="activeModal === 'calendar'" class="calendar-widget">
              <div class="calendar-widget__header">
                <div class="calendar-header-group">
                  <button v-if="currentYear > minYear" @click="prevYear" :disabled="currentYear === minYear" class="calendar-nav prev"><svg width="6" height="8" viewBox="0 0 6 8" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M0.253761 4.58241C-0.0845873 4.32115 -0.0845871 3.67885 0.253761 3.41759L4.55759 0.0943168C4.90074 -0.170652 5.33333 0.154128 5.33333 0.676727L5.33333 7.32327C5.33333 7.84587 4.90074 8.17065 4.5576 7.90568L0.253761 4.58241Z" fill="#110E12"/></svg></button>
                  <span class="calendar-title">{{ currentYear }}</span>
                  <button v-if="currentYear < maxYear" @click="nextYear" :disabled="currentYear === maxYear" class="calendar-nav next"><svg width="6" height="8" viewBox="0 0 6 8" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M5.07949 4.58241C5.41784 4.32115 5.41784 3.67885 5.07949 3.41759L0.775656 0.0943172C0.432507 -0.170651 -8.18821e-05 0.154129 -8.18593e-05 0.676728L-8.15687e-05 7.32327C-8.15459e-05 7.84587 0.432507 8.17065 0.775657 7.90568L5.07949 4.58241Z" fill="#110E12"/></svg></button>
                </div>
              
                <div class="calendar-header-group">
                  <button @click="prevMonth" class="calendar-nav prev"><svg width="6" height="8" viewBox="0 0 6 8" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M0.253761 4.58241C-0.0845873 4.32115 -0.0845871 3.67885 0.253761 3.41759L4.55759 0.0943168C4.90074 -0.170652 5.33333 0.154128 5.33333 0.676727L5.33333 7.32327C5.33333 7.84587 4.90074 8.17065 4.5576 7.90568L0.253761 4.58241Z" fill="#110E12"/></svg></button>
                  <span class="calendar-title">{{ new Date(currentYear, currentMonth).toLocaleString('en', { month: 'long' }) }}</span>
                  <button @click="nextMonth" class="calendar-nav next"><svg width="6" height="8" viewBox="0 0 6 8" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M5.07949 4.58241C5.41784 4.32115 5.41784 3.67885 5.07949 3.41759L0.775656 0.0943172C0.432507 -0.170651 -8.18821e-05 0.154129 -8.18593e-05 0.676728L-8.15687e-05 7.32327C-8.15459e-05 7.84587 0.432507 8.17065 0.775657 7.90568L5.07949 4.58241Z" fill="#110E12"/></svg></button>
                </div>
              </div>

              <div class="calendar-widget__weekdays">
                <span>Mo</span><span>Tu</span><span>We</span><span>Th</span><span>Fr</span><span>Sa</span><span>Su</span>
              </div>
                <div class="calendar-widget__grid">
                  <span v-for="day in calendarDays" :key="day.date" class="day" :class="day.class" @click="selectDay(day)">{{ day.day }}</span>
                </div>
              <div class="calendar-widget__footer">
                <button class="btn-clear" @click="clearDates">Clear all</button>
                <button class="btn-apply" @click="closeModals">Apply</button>
              </div>
            </div>
          </div>

          <div class="export">
            <button class="recent__export" @click="toggleExport"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10.0001 12.0833V3.75M10.0001 12.0833C9.41658 12.0833 8.32636 10.4214 7.91675 10M10.0001 12.0833C10.5836 12.0833 11.6738 10.4214 12.0834 10" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16.6666 13.75C16.6666 15.8183 16.2349 16.25 14.1666 16.25H5.83325C3.76492 16.25 3.33325 15.8183 3.33325 13.75" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
              Export PDF
            </button>
            <div class="export-modal" v-if="isExportOpen">
              <div class="export-modal__inner">
                <button><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M8.00016 9.66667V3M8.00016 9.66667C7.53336 9.66667 6.66118 8.33713 6.3335 8M8.00016 9.66667C8.46696 9.66667 9.33916 8.33713 9.66683 8" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.3332 11C13.3332 12.6547 12.9878 13 11.3332 13H4.6665C3.01184 13 2.6665 12.6547 2.6665 11" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                PDF
                </button>
                <button><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M8.00016 9.66667V3M8.00016 9.66667C7.53336 9.66667 6.66118 8.33713 6.3335 8M8.00016 9.66667C8.46696 9.66667 9.33916 8.33713 9.66683 8" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.3332 11C13.3332 12.6547 12.9878 13 11.3332 13H4.6665C3.01184 13 2.6665 12.6547 2.6665 11" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                XLS
                </button>
              </div>
            </div>
          </div>
          </div>
        </div>
          <SuperAdminUserStats></SuperAdminUserStats>
          <div class="users-details superadmin-details">
              <div class="users-details__inner superadmin-details__inner">
                          <div class="users-details__toolbar superadmin-details__toolbar">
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
                            <div class="status-switcher-wrapper">
                              <div class="status-switcher" :class="{ 'status-switcher--removed': activeOption === 'removed' }">
                                <div class="status-switcher__background"></div>
                                <button class="status-switcher__option" @click="setOption('active')">
                                  <span class="status-switcher__text" :class="{ 'status-switcher__text--active': activeOption === 'active' }">Active</span>
                                </button>
                                <button class="status-switcher__option" @click="setOption('removed')">
                                  <span class="status-switcher__text" :class="{ 'status-switcher__text--active': activeOption === 'removed' }">Removed</span>
                                </button>
                              </div>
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
      </div>
    </div>
</template>