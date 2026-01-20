<script setup></script>

<template>
  <section class="team">
    <div class="block__header">
      <h3>Team Members</h3>
    </div>
    <div class="team__inner">
    <div class="team-list">
      <div class="team-item">
        <div class="team-item__left">
          <img src="../assets/images/team-1.svg" alt="avatar">
          <div class="team-item__text">
            <span class="team-item__name">Leo Lipshutz</span>
            <span class="team-item__role">Marketing</span>
          </div>
        </div>
        <span class="team-item__badge">Admin</span>
      </div>
      <div class="team-item">
        <div class="team-item__left">
          <img src="../assets/images/team-2.svg" alt="avatar">
          <div class="team-item__text">
            <span class="team-item__name">Leo Lipshutz</span>
            <span class="team-item__role">Finance</span>
          </div>
        </div>
        <span class="team-item__badge">Editor</span>
      </div>
      <div class="team-item">
        <div class="team-item__left">
          <img src="../assets/images/team-3.svg" alt="avatar">
          <div class="team-item__text">
            <span class="team-item__name">Leo Lipshutz</span>
            <span class="team-item__role">Marketing</span>
          </div>
        </div>
        <span class="team-item__badge">Viewer</span>
      </div>
    </div>

    <button>
      <router-link to="/login">
        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18.3333 10.0001C18.3333 5.39768 14.6023 1.66672 9.99996 1.66672C5.39758 1.66672 1.66663 5.39768 1.66663 10.0001C1.66663 14.6024 5.39758 18.3334 9.99996 18.3334C14.6023 18.3334 18.3333 14.6024 18.3333 10.0001Z" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9.99996 6.66672V13.3334M13.3333 10.0001H6.66663" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
        Add new user
      </router-link>
    </button>
    </div>
  </section>
</template>
