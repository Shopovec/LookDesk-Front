<script setup>
import HeaderDemo from "../components/HeaderDemo.vue";
import HeroDemo from "../components/HeroDemo.vue";
import { ref, computed } from "vue";

const isVisible = ref(false);

const eyeOpenSVG = `<svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12.9593 10.2933C13.5757 9.68145 14.0516 9.07338 14.3626 8.63732C14.5653 8.35312 14.6666 8.21098 14.6666 8.00065C14.6666 7.79032 14.5653 7.64818 14.3626 7.36398C13.4519 6.08694 11.1261 3.33398 7.99992 3.33398C7.39472 3.33398 6.81952 3.43716 6.27877 3.61283M4.4982 4.49893C3.15404 5.40545 2.16135 6.62909 1.63728 7.36398C1.43459 7.64818 1.33325 7.79032 1.33325 8.00065C1.33325 8.21098 1.43459 8.35312 1.63728 8.63732C2.54799 9.91438 4.87377 12.6673 7.99992 12.6673C9.32712 12.6673 10.51 12.1711 11.5017 11.5024" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M6.57191 6.66602C6.21855 7.01935 6 7.50755 6 8.04675C6 9.12515 6.8742 9.99935 7.9526 9.99935C8.4918 9.99935 8.98 9.78082 9.33333 9.42742" stroke="#110E12" stroke-linecap="round"/><path d="M2 2L14 14" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>`;
const eyeClosedSVG = `<svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.3626 7.36398C14.5653 7.64818 14.6666 7.79032 14.6666 8.00065C14.6666 8.21098 14.5653 8.35312 14.3626 8.63732C13.4519 9.91438 11.1261 12.6673 7.99992 12.6673C4.87377 12.6673 2.54799 9.91438 1.63728 8.63732C1.43459 8.35312 1.33325 8.21098 1.33325 8.00065C1.33325 7.79032 1.43459 7.64818 1.63728 7.36398C2.54799 6.08694 4.87377 3.33398 7.99992 3.33398C11.1261 3.33398 13.4519 6.08694 14.3626 7.36398Z" stroke="#110E12"/><path d="M10 8C10 6.8954 9.1046 6 8 6C6.8954 6 6 6.8954 6 8C6 9.1046 6.8954 10 8 10C9.1046 10 10 9.1046 10 8Z" stroke="#110E12"/><path d="M14.3626 7.36398C14.5653 7.64818 14.6666 7.79032 14.6666 8.00065C14.6666 8.21098 14.5653 8.35312 14.3626 8.63732C13.4519 9.91438 11.1261 12.6673 7.99992 12.6673C4.87377 12.6673 2.54799 9.91438 1.63728 8.63732C1.43459 8.35312 1.33325 8.21098 1.33325 8.00065C1.33325 7.79032 1.43459 7.64818 1.63728 7.36398C2.54799 6.08694 4.87377 3.33398 7.99992 3.33398C11.1261 3.33398 13.4519 6.08694 14.3626 7.36398Z" stroke="#110E12"/><path d="M10 8C10 6.8954 9.1046 6 8 6C6.8954 6 6 6.8954 6 8C6 9.1046 6.8954 10 8 10C9.1046 10 10 9.1046 10 8Z" stroke="#110E12"/></svg>`;


const togglePassword = () => {
  isVisible.value = !isVisible.value;
};

const currentIcon = computed(() =>
  isVisible.value ? eyeClosedSVG : eyeOpenSVG
);
</script>

<template>
  <div class="wrapper">
    <HeaderDemo></HeaderDemo>
    <div class="main">
      <div class="container">
        <HeroDemo></HeroDemo>
        <section class="autorization">
          <div class="autorization__wrapper">
            <div class="autorization__header">
              <h3>Sign Up</h3>
            </div>
            <div class="autorization__inner">
              <form action="">
                <label>Full name
                  <div class="autorization__input">
                    <div class="autorization__input--left"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10 5.33333C10 3.49239 8.50764 2 6.66671 2C4.82576 2 3.33337 3.49239 3.33337 5.33333C3.33337 7.17427 4.82576 8.66667 6.66671 8.66667C8.50764 8.66667 10 7.17427 10 5.33333Z" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M11.6667 13.9997V9.33301M9.33337 11.6663H14" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 13.3337C2 10.7563 4.08934 8.66699 6.66667 8.66699C7.65813 8.66699 8.57747 8.97619 9.33333 9.50346" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/></svg>
                      <input type="text" placeholder="Enter your name">
                    </div>
                  </div>
                </label>
                <label>Email
                  <div class="autorization__input">
                    <div class="autorization__input--left"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M1.33325 4L5.94193 6.61131C7.64098 7.574 8.35885 7.574 10.0579 6.61131L14.6666 4" stroke="#110E12" stroke-linejoin="round"/><path d="M1.34377 8.98439C1.38735 11.0281 1.40914 12.0499 2.16323 12.8069C2.91731 13.5639 3.96681 13.5902 6.06581 13.6429C7.35945 13.6755 8.64039 13.6755 9.93405 13.6429C12.0331 13.5902 13.0825 13.5639 13.8367 12.8069C14.5907 12.0499 14.6125 11.0281 14.6561 8.98439C14.6701 8.32725 14.6701 7.67405 14.6561 7.01692C14.6125 4.97322 14.5907 3.95138 13.8367 3.19443C13.0825 2.43747 12.0331 2.41111 9.93405 2.35837C8.64039 2.32586 7.35945 2.32586 6.0658 2.35836C3.96681 2.41109 2.91731 2.43746 2.16322 3.19442C1.40913 3.95137 1.38735 4.97322 1.34376 7.01692C1.32975 7.67405 1.32975 8.32725 1.34377 8.98439Z" stroke="#110E12" stroke-linejoin="round"/></svg>
                      <input type="text" placeholder="Enter your email">
                    </div>
                  </div>
                </label>
                <label>Password
                  <div class="autorization__input">
                    <div class="autorization__input--left">
                      <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2.84529 12.5631C2.99521 13.6767 3.9175 14.549 5.03985 14.6006C5.98426 14.644 6.94361 14.6667 8.00008 14.6667C9.05655 14.6667 10.0159 14.644 10.9603 14.6006C12.0827 14.549 13.0049 13.6767 13.1549 12.5631C13.2527 11.8365 13.3334 11.0917 13.3334 10.3333C13.3334 9.57493 13.2527 8.8302 13.1549 8.10353C13.0049 6.99 12.0827 6.11766 10.9603 6.06606C10.0159 6.02265 9.05655 6 8.00008 6C6.94361 6 5.98426 6.02265 5.03985 6.06606C3.9175 6.11766 2.99521 6.99 2.84529 8.10353C2.74745 8.8302 2.66675 9.57493 2.66675 10.3333C2.66675 11.0917 2.74745 11.8365 2.84529 12.5631Z" stroke="#110E12"/><path d="M5 6.00065V4.33398C5 2.67713 6.34315 1.33398 8 1.33398C9.65687 1.33398 11 2.67713 11 4.33398V6.00065" stroke="#110E12" stroke-linecap="round" stroke-linejoin="round"/><path d="M10.6667 10.3262V10.3328" stroke="#110E12" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 10.3262V10.3328" stroke="#110E12" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/><path d="M5.33325 10.3262V10.3328" stroke="#110E12" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
                      <input :type="isVisible ? 'text' : 'password'" placeholder="Enter password">
                    </div>
                    <button type="button" v-html="currentIcon" @click="togglePassword"></button>
                  </div>
                  <span>At least 8 charachters</span>
                </label>
                <button class="autorization__button">Sign Up</button>
                <p>By signing up, you agree to our <a href="/terms">Terms of Service </a>and <a href="/privacy">Privacy Policy</a></p>
              </form>
              <div class="autorization__divider">Or</div>
              <div class="autorization__another">
                <a href="/"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3.02388 16.4312L6.38721 13.8593C6.1949 13.2751 6.09091 12.6503 6.09091 12.0003C6.09091 11.3503 6.1949 10.7254 6.38721 10.1413L3.02388 7.56934C2.36791 8.90299 2 10.4066 2 12.0003C2 13.594 2.36791 15.0976 3.02388 16.4312Z" fill="#FBBC05"/><path d="M6.38719 10.141C7.16319 7.78407 9.37724 6.09091 12 6.09091C13.4091 6.09091 14.6818 6.59091 15.6818 7.40909L18.5909 4.5C16.8182 2.95455 14.5454 2 12 2C8.04822 2 4.65044 4.2621 3.02386 7.56906L6.38719 10.141Z" fill="#EA4335"/><path d="M12 21.9999C8.04713 21.9999 4.64856 19.7366 3.02252 16.4281L6.38448 13.8506C7.15801 16.2119 9.37417 17.909 12 17.909C13.2849 17.909 14.4234 17.6064 15.325 17.0374L18.5179 19.5094C16.7701 21.1346 14.4391 21.9999 12 21.9999Z" fill="#34A853"/><path d="M12 10.1816H21.3182C21.4545 10.7725 21.5455 11.4089 21.5455 11.9998C21.5455 15.2591 20.3531 17.803 18.5179 19.5093L15.325 17.0373C16.369 16.3785 17.0953 15.3624 17.3636 14.0453H12V10.1816Z" fill="#4285F4"/></svg>Google</a>
                <a href="/"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><g clip-path="url(#clip0_274_12458)"><path d="M11.0052 11.5052H1.5V2H11.0052V11.5052Z" fill="#F1511B"/><path d="M21.5 11.5052H11.9949V2H21.5V11.5052Z" fill="#80CC28"/><path d="M11.0049 22.0003H1.5V12.4951H11.0049V22.0003Z" fill="#00ADEF"/><path d="M21.5 22.0003H11.9949V12.4951H21.5V22.0003Z" fill="#FBBC09"/></g><defs><clipPath id="clip0_274_12458"><rect width="20" height="20" fill="white" transform="translate(1.5 2)"/></clipPath></defs></svg>Microsoft</a>
              </div>
            </div>
          </div>
        </section>
      </div>
    </div>
    <footer class="footer">
      <div class="container">
        <div class="footer__autorization">
          <a href="/terms">Terms of Service</a>
          <p>© LookDesk.ai, 2025</p>
          <a href="/privacy">Privacy Policy</a>
        </div>
      </div>
    </footer>
  </div>
</template>
