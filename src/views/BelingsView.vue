<script setup>
import { ref, onMounted, onBeforeUnmount, computed } from 'vue'
import Header from '../components/Header.vue';
import Hero from "../components/Hero.vue";
import NotificationsPopUp from "../components/NotificationsPopUp.vue";
import Sidebar from "../components/Sidebar.vue";

const contact = ref(false);
const main = ref(true);


const items = [
  { label: "Monthly", value: "monthly" },
  { label: "Yearly", value: "yearly" }
];

const activeIndex = ref(0);

const setActive = (index) => {
  activeIndex.value = index;
  console.log("Selected:", items[index].value);
};

const thumbStyle = computed(() => ({
  transform: `translateX(${activeIndex.value * 100}%)`
}));


const options = [
  { label: '101-200', value: '101-200' },
  { label: '201-400', value: '101-200' }
]


/* modal */

const emit = defineEmits(['update:modelValue'])

const isOpen = ref(false)
const wrapper = ref(null)

const selected = ref(options[0])

const toggle = () => {
  isOpen.value = !isOpen.value
}
const toggleContact = () => {
  contact.value = !contact.value
  main.value = !main.value
}
const closeContact = () => {
  contact.value = false
  main.value = true
}

const select = (option) => {
  selected.value = option
  isOpen.value = false
}

const handleClickOutside = (e) => {
  if (wrapper.value && !wrapper.value.contains(e.target)) {
    isOpen.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})

onBeforeUnmount(() => {
  document.removeEventListener('click', handleClickOutside)
})
const isMainActive = ref(false)

function onToggleMain(value) {
  isMainActive.value = value
}
const sidebarOpen = ref(false);
const chatOpen = ref(false);
const NotificationsPopUpOpen = ref(false);

function onRecentOpen() {
  chatOpen.value = true;
}

function onNotificationsOpen() {
  NotificationsPopUpOpen.value = true;
}

const onLearnMore = () => {
  NotificationsPopUpOpen.value = false;
};
</script>

<template>
    <div class="wrapper">
        <Header @toggle-main="onToggleMain" @toggleSidebar="sidebarOpen = !sidebarOpen" @open="onNotificationsOpen"></Header>
        <main class="main" :class="{ active: isMainActive }">
            <div class="container">
                <div class="main-wrapper">
                    <Hero></Hero>
                    <div class="billings" v-if="main">
                        <div class="billings-introduction__wrapper">
                            <div class="billings-introduction">
                                <h2>Choose Your Plan</h2>
                                <div class="billings-introduction__text">
                                    <p>To upload documents, add a payment method in Billing.</p>
                                    <p>Billing is prorated per active user.</p>
                                </div>
                            </div>
                            <div class="billings-switcher" id="billings-switcher">
                                <div class="billings-switcher__thumb" :style="thumbStyle"></div>
                                <button v-for="(item, index) in items" :key="item.value" class="billings-switcher__item" :class="{ active: activeIndex === index }" @click="setActive(index)">
                                {{ item.label }}
                                </button>
                            </div>
                        </div>
                        <div class="billings-plans">
                            <div class="billings-card">
                                <div class="billings-card__info">
                                    <div class="billings-card__inner billings-card__inner--info">
                                        <h3>Starter</h3>
                                        <p>30 USD <span>/month</span></p>
                                    </div>
                                </div>
                                <div class="billings-card__muted">
                                    <div class="billings-card__inner">
                                        <span>Billed annually</span>
                                    </div>
                                </div>
                                <div class="billings-card__features">
                                    <div class="billings-card__inner">
                                        <ul>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                30-days free trial*
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                No credit card required to start
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                Up to 5 users
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                Live Chat
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                Unlimited features
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                                <div class="billings-card__button">
                                    <div class="billings-card__inner billings-card__inner--button">
                                        <button>Get Started</button>
                                    </div>
                                </div>
                            </div>
                            <div class="billings-card">
                                <div class="billings-card__info billings-card__inner--big">
                                    <div class="billings-card__inner billings-card__inner--info">
                                        <h3>Business</h3>
                                        <p>5 USD per user <span>/month</span></p>
                                    </div>
                                </div>
                                <div class="billings-card__muted">
                                    <div class="billings-card__inner">
                                        <span>Billed annually</span>
                                    </div>
                                </div>
                                <div class="billings-card__features">
                                    <div class="billings-card__inner">
                                        <ul>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                30-days free trial*
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                No credit card required to start
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                5+ users (up to 100)
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                Live Chat
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                Unlimited features
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                                <div class="billings-card__button">
                                    <div class="billings-card__inner billings-card__inner--button">
                                        <button>Get Started</button>
                                    </div>
                                </div>
                            </div>
                            <div class="billings-card">
                                <div class="billings-card__info">
                                    <div class="billings-card__inner billings-card__inner--info">
                                        <h3>Enterprise</h3>
                                        <p>Contact us</p>
                                    </div>
                                </div>
                                <div class="billings-card__muted">
                                    <div class="billings-card__inner billings-card__inner-none">
                                        <span>Billed annually</span>
                                    </div>
                                </div>
                                <div class="billings-card__features">
                                    <div class="billings-card__inner">
                                        <ul>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                No credit card required to start
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                100+ users
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                Priority Live Chat
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                Unlimited features
                                            </li>
                                            <li>
                                                <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                                                Custom features on request
                                            </li>
                                        </ul>
                                    </div>
                                </div>
                                <div class="billings-card__button">
                                    <div class="billings-card__inner billings-card__inner--button">
                                        <button @click.stop="toggleContact">Contact sales</button>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <p class="billings-bottom__text">*One-time for all Plans</p>
                    </div>
                </div>
            </div>
        </main>
    </div>

<div class="billings-contact__wrapper" v-if="contact">
    <div class="billings__roadmap">
        <span>Billings</span>
        <svg width="7" height="13" viewBox="0 0 7 13" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M0.5 0.5C0.5 0.5 6.49999 4.9189 6.5 6.5C6.50001 8.0812 0.5 12.5 0.5 12.5" stroke="#242424" stroke-linecap="round" stroke-linejoin="round"/></svg>
        <p>Contact sales</p>
    </div>
    <div class="billings-contact">
        <div class="billings-contact__inner">
            <div class="billings-contact__info">
                <h2>Contact sales</h2>
                <div class="billings-contact__info--text">
                    <p>Questions about our plans, pricing, or request a demo?</p>
                    <p>We are here to help. Ask product questions, report problems, or leave requirements your company.</p>
                </div>
                <ul>
                    <li>
                        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                        Request a demo
                    </li>
                    <li>
                        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                        Learn which plan is right for your team
                    </li>
                    <li>
                        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1667 2.78087C12.9409 2.07182 11.5178 1.66602 9.99999 1.66602C5.39761 1.66602 1.66666 5.39697 1.66666 9.99935C1.66666 14.6017 5.39761 18.3327 9.99999 18.3327C14.6023 18.3327 18.3333 14.6017 18.3333 9.99935C18.3333 9.4286 18.2759 8.87118 18.1667 8.33268" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M6.66666 10.416C6.66666 10.416 7.91666 10.416 9.58332 13.3327C9.58332 13.3327 14.2157 5.69379 18.3333 4.16602" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                        Get onboarding help
                    </li>
                </ul>
                <div class="billings-back"><button @click="closeContact"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M4.5835 10.002H15.8335" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9.16645 15.002C9.16645 15.002 4.16651 11.3195 4.1665 10.0019C4.1665 8.68433 9.16653 5.00195 9.16653 5.00195" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>Back</button></div>
            </div>
            <div class="billings-form__wrapper">
                <div class="billings-from__header">Tell us how we can help</div>
                <form action="" class="billings-form">
                    <div class="billings-form__field">
                        <label>Full name</label>
                        <input type="text" placeholder="Enter your name">
                    </div>
                    <div class="billings-form__field">
                        <label>Email</label>
                        <input type="email" placeholder="Enter your email">
                    </div>
                    <div class="billings-form__field">
                        <label>Number of employees</label>
                        <div class="billings-form-select__wrapper" ref="wrapper" @click.stop="toggle">
                            <div class="billings-form__selected">{{ selected.label }}</div>
                                <ul class="billings-form__options" v-if="isOpen">
                                    <li @click.stop="select(option)" v-for="option in options" :key="option.value" :class="{ active: option.value === selected.value }">{{ option.label }}</li>
                                </ul>
                            <img src="../assets/images/select-arrow.svg" class="billings-form__arrow" :class="{ open: isOpen }" alt="arrow">
                        </div>
                    </div>
                    <div class="billings-form__field">
                        <label>Tell us about your requirements</label>
                        <textarea placeholder="Requirements"></textarea>
                    </div>
                    <div class="billings-form__button">
                        <button type="submit">Send Message</button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</div>
</template>