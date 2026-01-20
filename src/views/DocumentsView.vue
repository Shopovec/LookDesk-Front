<script setup>
import { ref, watch } from 'vue'

import Header from '../components/Header.vue';
import Sidebar from "../components/Sidebar.vue";
import Hero from "../components/Hero.vue";
import DocumentsRegistry from '../components/DocumentsRegistry.vue';
import DocumentDetails from '../components/DocumentDetails.vue';
import DocumentStats from '../components/DocumentStats.vue';
import NotificationsPopUp from '../components/NotificationsPopUp.vue';
import AddDocument from '../components/AddDocument.vue';
import EditDocument from '../components/EditDocument.vue';

const sidebarOpen = ref(false)
const NotificationsPopUpOpen = ref(false)
const chatOpen = ref(false);
const AddDocumentModal = ref(false)
const EditDocumentModal = ref(false)

function onNotificationsOpen() {
 NotificationsPopUpOpen.value = true
}

const onLearnMore = () => {
  NotificationsPopUpOpen.value = false
}

function onAddDocumentModalOpen() {
 AddDocumentModal.value = true
}
function onEditDocumentModalOpen() {
 AddDocumentModal.value = true
}
watch(sidebarOpen, (value) => {
  document.body.style.overflow = value ? "hidden" : "";
});
const isMainActive = ref(false)

function onToggleMain(value) {
  isMainActive.value = value
}
</script>

<template>
    <div class="wrapper">
        <Header @toggle-main="onToggleMain" @toggleSidebar="sidebarOpen = !sidebarOpen" @open="onNotificationsOpen"></Header>
        <main class="main" :class="{ active: isMainActive }">
          <div class="container">
            <div class="main-layout">
                <Sidebar :open="sidebarOpen"/>
                <div class="main-content">
                  <div class="main-info">
                    <Hero></Hero>
                    <NotificationsPopUp :open="NotificationsPopUpOpen" @close="NotificationsPopUpOpen = false" v-if="NotificationsPopUpOpen" @open="onLearnMore"/>
                    <AddDocument :openmodal="AddDocumentModal" @close="AddDocumentModal = false" v-if="AddDocumentModal"/>
                    <EditDocument :openmodaledit="EditDocumentModal" @close="EditDocumentModal = false" v-if="EditDocumentModal"/>
                  </div>
                  <div class="main-info-mobile main-info-mobile-documents" :class="{ 'display-none': NotificationsPopUpOpen, 'display-none': EditDocumentModal, 'display-none': AddDocumentModal }">
                    <div class="sidebars sidebars-document">
                      <DocumentDetails/>
                      <DocumentStats/>
                    </div>
                  </div>
                  <div class="main-people" v-if="!chatOpen" :class="{ 'display-none': NotificationsPopUpOpen, 'display-none': EditDocumentModal, 'display-none': AddDocumentModal }">
                    <DocumentsRegistry @openmodal="onAddDocumentModalOpen" @openmodaledit="onEditDocumentModalOpen"/>
                    <div class="sidebars sidebars-document no-display-1440">
                      <DocumentDetails/>
                      <DocumentStats/>
                    </div>
                  </div>
                </div>
            </div>
          </div>
        </main>
    </div>
</template>