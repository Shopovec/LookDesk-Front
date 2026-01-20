<script setup>
import { ref } from "vue";

const isModalOpen = ref(false);

const toggleModal = () => {
  isModalOpen.value = !isModalOpen.value;
};
</script>

<template>
  <header class="header">
    <div class="container">
      <div class="header__inner">
        <div class="header__logo">
          <a href="/">LookDesk.ai</a>
        </div>
        <div class="header__actions">
          <div class="header__language">
            <button @click="toggleModal">En</button>
            <div class="modal__language" v-show="isModalOpen">
              <div class="modal__language__inner">
                <button class="modal__language-item active">En</button>
                <button class="modal__language-item">DE</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>
