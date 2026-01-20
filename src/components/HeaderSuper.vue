<script setup>
import { ref, onMounted, nextTick, onBeforeUnmount, watch } from 'vue'

const isChatOpen = ref(false)

const checked = ref(false)
const isNotificationsOpen = ref(false)

const closeChat = () => {
  isChatOpen.value = false
}


const onLearnMore = () => {
  isNotificationsOpen.value = false;
  document.querySelector('header')?.classList.remove('active');
  document.body.style.overflow = "";
};




const onOverlayClick = () => {
  isNotificationsOpen.value = false;
  document.querySelector('header')?.classList.remove('active');
  document.body.style.overflow = "";
};


const openNotifications = () => {
  isNotificationsOpen.value = !isNotificationsOpen.value;

  const header = document.querySelector('header');

  if (isNotificationsOpen.value) {
    document.body.style.overflow = "hidden";
    header?.classList.add('active');
  } else {
    document.body.style.overflow = "";
    header?.classList.remove('active');
  }
};


watch(isChatOpen, (value) => {
  if (value) {
    document.body.style.overflow = 'hidden'
  } else {
    document.body.style.overflow = ''
  }
})

const updateLineForLink = (link) => {
  if (!link) return
  const nav = link.parentElement
  nav.style.setProperty('--underline-left', link.offsetLeft + 'px')
  nav.style.setProperty('--underline-width', link.offsetWidth + 'px')
}

const onNavMouseover = (e) => {
  const link = e.target.closest('a')
  if (!link) return
  updateLineForLink(link)
}

const onNavMouseleave = (e) => {
  const nav = e.currentTarget
  const active = nav.querySelector('a.active') || nav.querySelector('a')
  updateLineForLink(active)
}

const onResize = (e) => {
  const nav = document.querySelector('.header__nav')
  if (!nav) return
  const active = nav.querySelector('a.active') || nav.querySelector('a')
  updateLineForLink(active)
}

onMounted(async () => {
  await nextTick()
  const nav = document.querySelector('.header__nav')
  if (!nav) return
  const active = nav.querySelector('a.active') || nav.querySelector('a')
  updateLineForLink(active)

  window.addEventListener('resize', onResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', onResize)
})


const isModalOpen = ref(false)

const toggleModal = () => {
  isModalOpen.value = !isModalOpen.value
}
</script>

<template>
    <header class="header" :class="{ active: isChatOpen }">
        <div class="container">
            <div class="header__inner">
                <div class="header__logo">
                    <a href="/">LookDesk.ai</a>
                </div>
                <div class="header__actions">
                    <div class="notifications" @click.stop>
                      <button @click="openNotifications"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.8333 14.9998V7.91646C15.8333 4.69481 13.2216 2.08313 9.99996 2.08313C6.7783 2.08313 4.16663 4.69481 4.16663 7.91646V14.9998" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M17.0833 15H2.91663" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M11.25 16.6669C11.25 17.3572 10.6903 17.9169 10 17.9169M10 17.9169C9.30967 17.9169 8.75 17.3572 8.75 16.6669M10 17.9169V16.6669" stroke="#110E12" stroke-width="1.5" stroke-linejoin="round"/></svg>
                        <div class="notifications__circle"></div>
                      </button>
                      <div class="notifications-modal" @click.stop v-if="isNotificationsOpen" >
                        <div class="notifications-modal__inner">
                          <div class="notifications-modal__header">
                            <h3>Notifications</h3>
                            <div class="notifications-modal__checkbox">
                              <span class="notifications-modal__checkbox-label">{{ checked ? 'On' : 'Off' }}</span>
                              <label class="toggle">
                                <input type="checkbox" v-model="checked"></input>
                                <span class="toggle-slider" :class="{ on: checked }"></span>
                              </label>
                            </div>
                          </div>
                          <div class="notifications-modal__box">
                            <div class="notifications-modal__message">
                              <h4>New document added</h4>
                              <p>Qorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                              <span>2025-11-09, 08:24</span>
                            </div>
                            <div class="notifications-modal__message">
                              <h4>Document updated</h4>
                              <p>Qorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                              <span>2025-11-09, 08:24</span>
                            </div>
                            <div class="notifications-modal__message">
                              <h4>New user added</h4>
                              <p>Qorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                              <span>2025-11-09, 08:24</span>
                            </div>
                            <div class="notifications-modal__message">
                              <h4>AI assistance errors</h4>
                              <p>Qorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                              <span>2025-11-09, 08:24</span>
                            </div>
                          </div>
                          <div class="notifications-modal__more">
                            <button @click="$emit('open'); onLearnMore()">Learn more<svg width="11" height="11" viewBox="0 0 11 11" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2.77273 0.636657C2.77273 0.636657 9.0803 0.143266 9.96857 1.03148C10.8568 1.9197 10.3633 8.22727 10.3633 8.22727M9.59094 1.40909L0.5 10.5" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                            </button>
                          </div>
                        </div>
                      </div>
                    </div>
                    <button class="actions__profile"></button>
                    <button class="burger-menu" @click="$emit('toggleSidebar')">
                      <span></span>
                      <span></span>
                      <span></span>
                    </button>
                </div>
            </div>
        </div>
    </header>




    <div class="overlay" @click="onOverlayClick" v-if="isChatOpen">
      <div class="chat" @click.stop>
        <div class="chat__inner">
          <div class="chat__header"><button @click="closeChat"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.6655 16.6668L3.3335 3.3335M3.33492 16.6668L16.6668 3.3335" stroke="#110E12" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button></div>
          <h3><svg width="20" height="27" viewBox="0 0 20 27" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.1665 17.6287C14.1665 17.3407 14.1665 17.1967 14.2098 17.0683C14.3358 16.6953 14.668 16.5507 15.0008 16.3991C15.3748 16.2287 15.5618 16.1435 15.7472 16.1285C15.9576 16.1115 16.1683 16.1568 16.3482 16.2577C16.5866 16.3915 16.7528 16.6457 16.9231 16.8525C17.7092 17.8073 18.1023 18.2848 18.2461 18.8113C18.3622 19.2362 18.3622 19.6805 18.2461 20.1053C18.0363 20.8732 17.3736 21.517 16.883 22.1128C16.6321 22.4176 16.5066 22.57 16.3482 22.6589C16.1683 22.7598 15.9576 22.8052 15.7472 22.7882C15.5618 22.7732 15.3748 22.688 15.0008 22.5176C14.668 22.366 14.3358 22.2213 14.2098 21.8483C14.1665 21.72 14.1665 21.576 14.1665 21.2879V17.6287Z" stroke="#110E12" stroke-width="1.5"/><path d="M7.9165 23.625C9.06709 24.7361 10.9326 24.7361 12.0832 23.625" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M5.66667 17.6287C5.66667 17.2661 5.65648 16.9401 5.36326 16.6851C5.25661 16.5924 5.11521 16.528 4.83242 16.3991C4.45834 16.2288 4.2713 16.1436 4.08597 16.1286C3.52992 16.0836 3.23077 16.4631 2.91011 16.8526C2.12396 17.8074 1.73088 18.2848 1.58705 18.8113C1.47098 19.2361 1.47098 19.6805 1.58705 20.1053C1.79683 20.8732 2.4596 21.5168 2.95018 22.1126C3.25941 22.4882 3.55481 22.831 4.08597 22.788C4.2713 22.773 4.45834 22.6878 4.83242 22.5174C5.11521 22.3886 5.25661 22.3242 5.36326 22.2315C5.65648 21.9765 5.66667 21.6506 5.66667 21.2878V17.6287Z" stroke="#110E12" stroke-width="1.5"/><path d="M1.6665 19.4582V16.1248C1.6665 11.5225 5.39746 7.7915 9.99984 7.7915C14.6022 7.7915 18.3332 11.5225 18.3332 16.1248L18.3333 19.4582" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
            Chat with Real Agent
          </h3>
          <p>Response will be provided within 12 business hours</p>
          <div class="chat__box">
            <div class="massage-left">
              <div class="message__inner">
                <p>Torem ipsum dolor sit amet, consectetur adipiscing elit. Nunc vulputate libero et velit interdum, ac aliquet odio mattis.</p>
                <span>10:30</span>
              </div>
            </div>
            <div class="massage-right">
              <div class="message__inner">
                <p>Torem ipsum dolor sit amet, consectetur adipiscing elit. Nunc vulputate libero et velit interdum, ac aliquet odio mattis.</p>
                <span>10:30</span>
              </div>
            </div>
            <div class="massage-left">
              <div class="message__inner">
                <p>Torem ipsum dolor sit amet, consectetur adipiscing elit. Nunc vulputate libero et velit interdum, ac aliquet odio mattis.</p>
                <span>10:30</span>
              </div>
            </div>
          </div>
          <form class="chat__form">
            <input type="text" placeholder="Write your text" class="chat__input">
            <button class="chat__button">Send<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M9.935 3.9917C13.9136 2.63538 15.9028 1.95722 16.9728 3.02718C18.0427 4.09714 17.3646 6.08643 16.0083 10.065L15.0847 12.7743C14.0431 15.8298 13.5222 17.3576 12.6637 17.484C12.4329 17.518 12.194 17.4976 11.9656 17.4243C11.1162 17.1516 10.6672 15.5408 9.76925 12.3192C9.57008 11.6046 9.4705 11.2473 9.24366 10.9743C9.17783 10.8952 9.10483 10.8222 9.02566 10.7563C8.75275 10.5295 8.39541 10.4299 7.68087 10.2308C4.45926 9.33275 2.84845 8.88375 2.57575 8.03439C2.50243 7.80603 2.48197 7.56711 2.51596 7.33629C2.6424 6.47777 4.17016 5.95695 7.22566 4.91532L9.935 3.9917Z" stroke="white" stroke-width="1.5"/></svg></button>
          </form>
        </div>
      </div>
    </div>
    <div class="overlay" @click="onOverlayClick" v-if="isNotificationsOpen"></div>
</template>