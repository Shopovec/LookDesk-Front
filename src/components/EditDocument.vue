<script setup>
const props = defineProps({
  openmodaledit: {
    type: Boolean,
    required: true
  }
})

const emit = defineEmits(['close'])

function closeModal() {
  emit('close')
}


import { ref } from 'vue'

const files = ref([
  null,
  null,
  null,
  null
])

const inputs = ref([])

function triggerUpload(index) {
  inputs.value[index].click()
}

function onFileChange(e, index) {
  const file = e.target.files[0]
  if (!file) return

  const reader = new FileReader()
  reader.onload = (r) => {
    files.value[index] = r.target.result
  }
  reader.readAsDataURL(file)
}
</script>

<template>
    <div class="add-document" v-if="props.openmodaledit">
        <div class="add-document__inner">
            <div class="add-document__header">
                <h2>Edit Document</h2>
            </div>
            <div class="add-document__main">
                <label>
                    <h4>Add Document</h4>
                    <div class="add-document__input">
                        <div class="add-document__input--left">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15 2.5V4C15 5.41421 15 6.12132 15.4393 6.56066C15.8787 7 16.5858 7 18 7H19.5" stroke="#0088FF" stroke-linecap="round" stroke-linejoin="round"/><path d="M4 16V8C4 5.17157 4 3.75736 4.87868 2.87868C5.75736 2 7.17157 2 10 2H14.1716C14.5803 2 14.7847 2 14.9685 2.07612C15.1522 2.15224 15.2968 2.29676 15.5858 2.58579L19.4142 6.41421C19.7032 6.70324 19.8478 6.84776 19.9239 7.03153C20 7.2153 20 7.41968 20 7.82843V16C20 18.8284 20 20.2426 19.1213 21.1213C18.2426 22 16.8284 22 14 22H10C7.17157 22 5.75736 22 4.87868 21.1213C4 20.2426 4 18.8284 4 16Z" stroke="#0088FF" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 11H16M8 14H16M8 17H12.1708" stroke="#0088FF" stroke-linecap="round" stroke-linejoin="round"/></svg>
                            <div class="file-placeholder file-placeholder--blue">Remote_Work_Policy_2025.pdf</div>
                            <input type="file" class="add-document__input--file">
                        </div>
                        <div class="add-document__input--right">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 17C3 17.93 3 18.395 3.10222 18.7765C3.37962 19.8117 4.18826 20.6204 5.22354 20.8978C5.60504 21 6.07002 21 7 21H17C17.93 21 18.3949 21 18.7764 20.8978C19.8117 20.6204 20.6203 19.8117 20.8977 18.7765C20.9999 18.395 21 17.93 21 17" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M16.5 7.49997C16.5 7.49997 13.1858 3.00001 12 3C10.8142 2.99999 7.5 7.5 7.5 7.5M12 4V16" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                        </div>
                    </div>
                    <span>Supported formats: PDF, DOCX, TXT</span>
                </label>
                <label>
                    <h4>Name of Document</h4>
                    <div class="add-document__input">
                        <input type="text" placeholder="Remote Work Policy – 2025">
                    </div>
                    <span>Enter a clear title for your document.</span>
                </label>
                <label>
                    <h4>Description (optional)</h4>
                    <div class="add-document__input">
                        <input type="text" placeholder="Add the Description">
                    </div>
                    <span>No more than 120 characters</span>
                </label>
                <label>
                    <h4>Category *</h4>
                    <div class="add-document__input add-document__input-pointer">
                        <input class="add-document__input-input" type="text" readonly placeholder="Select the Category">
                        <div class="add-document__input--right">
                            <svg width="9" height="6" viewBox="0 0 9 6" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3.84479 5.71452C4.13871 6.09516 4.86129 6.09516 5.15521 5.71452L8.89389 0.872705C9.19198 0.486662 8.82661 0 8.23868 0H0.761319C0.173395 0 -0.191983 0.486662 0.106106 0.872705L3.84479 5.71452Z" fill="#110E12"/></svg>
                        </div>
                    </div>
                    <span>Select the category that best fits your document</span>
                </label>
                <label>
                    <h4>Function *</h4>
                    <div class="add-document__input">
                        <div class="add-document__input--left">
                            <input class="add-document__input-input" readonly type="text" placeholder="Select Function">
                        </div>
                        <div class="add-document__input--right">
                            <svg width="9" height="6" viewBox="0 0 9 6" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3.84479 5.71452C4.13871 6.09516 4.86129 6.09516 5.15521 5.71452L8.89389 0.872705C9.19198 0.486662 8.82661 0 8.23868 0H0.761319C0.173395 0 -0.191983 0.486662 0.106106 0.872705L3.84479 5.71452Z" fill="#110E12"/></svg>
                        </div>
                    </div>
                    <span>Select one or multiple functions from the list</span>
                </label>
                <label class="autorization__checkbox autorization__checkbox--label ">
                    <div class="autorization-checkbox__wrapper">
                        <input type="checkbox">
                        <svg class="checkbox-svg" width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M1.66675 8.00033C1.66675 5.01477 1.66675 3.52199 2.59424 2.59449C3.52174 1.66699 5.01452 1.66699 8.00008 1.66699C10.9856 1.66699 12.4784 1.66699 13.4059 2.59449C14.3334 3.52199 14.3334 5.01477 14.3334 8.00033C14.3334 10.9859 14.3334 12.4787 13.4059 13.4062C12.4784 14.3337 10.9856 14.3337 8.00008 14.3337C5.01452 14.3337 3.52174 14.3337 2.59424 13.4062C1.66675 12.4787 1.66675 10.9859 1.66675 8.00033Z" stroke="#141B34"/><path class="svg-check" d="M5.33325 9.16667C5.33325 9.16667 6.39992 9.775 6.93325 10.6667C6.93325 10.6667 8.53325 7.16667 10.6666 6" stroke="#141B34" stroke-linecap="round" stroke-linejoin="round"/></svg>
                        Confidential
                    </div>
                    <span>Mark the document as confidential</span>
                </label>
                <label class="autorization__checkbox autorization__checkbox--label ">
                    <div class="autorization-checkbox__wrapper">
                        <input type="checkbox">
                        <svg class="checkbox-svg" width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M1.66675 8.00033C1.66675 5.01477 1.66675 3.52199 2.59424 2.59449C3.52174 1.66699 5.01452 1.66699 8.00008 1.66699C10.9856 1.66699 12.4784 1.66699 13.4059 2.59449C14.3334 3.52199 14.3334 5.01477 14.3334 8.00033C14.3334 10.9859 14.3334 12.4787 13.4059 13.4062C12.4784 14.3337 10.9856 14.3337 8.00008 14.3337C5.01452 14.3337 3.52174 14.3337 2.59424 13.4062C1.66675 12.4787 1.66675 10.9859 1.66675 8.00033Z" stroke="#141B34"/><path class="svg-check" d="M5.33325 9.16667C5.33325 9.16667 6.39992 9.775 6.93325 10.6667C6.93325 10.6667 8.53325 7.16667 10.6666 6" stroke="#141B34" stroke-linecap="round" stroke-linejoin="round"/></svg>
                        Only view
                    </div>
                    <span>Mark the document as confidential</span>
                </label>
                <label>
                    <h4>Add Main Document</h4>
                    <div class="add-document__input">
                        <div class="add-document__input--left">
                            <div class="file-placeholder">Upload Document or images</div>
                            <input type="file" class="add-document__input--file">
                        </div>
                        <div class="add-document__input--right">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 17C3 17.93 3 18.395 3.10222 18.7765C3.37962 19.8117 4.18826 20.6204 5.22354 20.8978C5.60504 21 6.07002 21 7 21H17C17.93 21 18.3949 21 18.7764 20.8978C19.8117 20.6204 20.6203 19.8117 20.8977 18.7765C20.9999 18.395 21 17.93 21 17" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M16.5 7.49997C16.5 7.49997 13.1858 3.00001 12 3C10.8142 2.99999 7.5 7.5 7.5 7.5M12 4V16" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                        </div>
                    </div>
                    <span>Supported formats: PDF, DOCX, TXT</span>
                </label>
                <label>
                    <h4>Add Attachments or Images</h4>
                    <div class="add-document__input">
                        <div class="add-document__input--left">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15 2.5V4C15 5.41421 15 6.12132 15.4393 6.56066C15.8787 7 16.5858 7 18 7H19.5" stroke="#0088FF" stroke-linecap="round" stroke-linejoin="round"/><path d="M4 16V8C4 5.17157 4 3.75736 4.87868 2.87868C5.75736 2 7.17157 2 10 2H14.1716C14.5803 2 14.7847 2 14.9685 2.07612C15.1522 2.15224 15.2968 2.29676 15.5858 2.58579L19.4142 6.41421C19.7032 6.70324 19.8478 6.84776 19.9239 7.03153C20 7.2153 20 7.41968 20 7.82843V16C20 18.8284 20 20.2426 19.1213 21.1213C18.2426 22 16.8284 22 14 22H10C7.17157 22 5.75736 22 4.87868 21.1213C4 20.2426 4 18.8284 4 16Z" stroke="#0088FF" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 11H16M8 14H16M8 17H12.1708" stroke="#0088FF" stroke-linecap="round" stroke-linejoin="round"/></svg>
                            <div class="file-placeholder file-placeholder--blue">Equipment_Reimbursement_Form.docx</div>
                            <input type="file" class="add-document__input--file">
                        </div>
                        <div class="add-document__input--right">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 17C3 17.93 3 18.395 3.10222 18.7765C3.37962 19.8117 4.18826 20.6204 5.22354 20.8978C5.60504 21 6.07002 21 7 21H17C17.93 21 18.3949 21 18.7764 20.8978C19.8117 20.6204 20.6203 19.8117 20.8977 18.7765C20.9999 18.395 21 17.93 21 17" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M16.5 7.49997C16.5 7.49997 13.1858 3.00001 12 3C10.8142 2.99999 7.5 7.5 7.5 7.5M12 4V16" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                        </div>
                    </div>
                    <span>Supported formats: PDF, DOCX, TXT, JPG, PNG</span>
                </label>
            </div>
            <div class="file-grid">
                <div v-for="(file, index) in files" :key="index" class="file-item">
                    <img :src="file" alt="" v-if="file" />
                    <div v-else class="empty" @click="triggerUpload(index)">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 16V4M12 4L7 9M12 4L17 9M4 20H20" stroke="#111" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                    </div>
                    <input type="file" class="hidden-input" ref="inputs" @change="onFileChange($event, index)"/>
                </div>
            </div>
            <div class="add-document__footer">
                <div class="add-document__footer-left">
                    <button @click="closeModal"><svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M4.5835 10.002H15.8335" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9.16645 15.002C9.16645 15.002 4.16651 11.3195 4.1665 10.0019C4.1665 8.68433 9.16653 5.00195 9.16653 5.00195" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>Back</button>
                </div>
                <div class="add-document__footer-right">
                    <button class="add-document-footer__button--white">Preview</button>
                    <button class="add-document-footer__button--black">Save</button>
                </div>
            </div>
        </div>
    </div>
</template>