<script setup>
  import UserStatCard from './UserStatCard.vue'

  const TotalDocuments = `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M16.0002 10.375L18.1496 11.0198C19.5228 11.4318 20.2094 11.6378 20.6048 12.1692C21.0002 12.7006 21.0002 13.4175 21.0002 14.8511V22.375" stroke="#110E12" stroke-width="1.5" stroke-linejoin="round"/><path d="M7.99976 9.375H10.9998M7.99976 13.375H10.9998" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12.0002 22.375V19.375C12.0002 18.4322 12.0002 17.9608 11.7073 17.6679C11.4144 17.375 10.943 17.375 10.0002 17.375H9.00024C8.05743 17.375 7.58603 17.375 7.29313 17.6679C7.00024 17.9608 7.00024 18.4322 7.00024 19.375V22.375" stroke="#110E12" stroke-width="1.5" stroke-linejoin="round"/><path d="M1.99976 22.375H21.9998" stroke="#110E12" stroke-width="1.5" stroke-linecap="round"/><path d="M3 22.375V7.09224C3 4.58149 3 3.32611 3.79118 2.70324C4.58237 2.08037 5.74742 2.41855 8.07752 3.0949L13.0775 4.54622C14.4836 4.95437 15.1867 5.15844 15.5933 5.71465C16 6.27087 16 7.02844 16 8.54357V22.375" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>`
  const ActiveUsers = `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.5 11C15.5 9.067 13.933 7.5 12 7.5C10.067 7.5 8.5 9.067 8.5 11C8.5 12.933 10.067 14.5 12 14.5C13.933 14.5 15.5 12.933 15.5 11Z" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.4827 11.3499C15.8047 11.4475 16.1462 11.5 16.5 11.5C18.433 11.5 20 9.933 20 8C20 6.067 18.433 4.5 16.5 4.5C14.6851 4.5 13.1928 5.8814 13.0173 7.65013" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M10.9827 7.65013C10.8072 5.8814 9.31492 4.5 7.5 4.5C5.567 4.5 4 6.067 4 8C4 9.933 5.567 11.5 7.5 11.5C7.85381 11.5 8.19535 11.4475 8.51727 11.3499" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M22 16.5C22 13.7386 19.5376 11.5 16.5 11.5" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M17.5 19.5C17.5 16.7386 15.0376 14.5 12 14.5C8.96243 14.5 6.5 16.7386 6.5 19.5" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M7.5 11.5C4.46243 11.5 2 13.7386 2 16.5" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>`
  const SearchesToday = `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.9999 8C14.9999 5.23858 12.7613 3 9.99988 3C7.23846 3 4.99988 5.23858 4.99988 8C4.99988 10.7614 7.23846 13 9.99988 13C12.7613 13 14.9999 10.7614 14.9999 8Z" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 20C3 16.134 6.13401 13 10 13C11.9587 13 13.7295 13.8045 15 15.101" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.0001 18.5C13.0001 18.5 14.3486 19.0067 15.0001 21C15.0001 21 18.1766 16 21.0001 15" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>`
  const CSAT = `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.5 8.1875C14.5 5.42608 12.2614 3.1875 9.5 3.1875C6.73858 3.1875 4.5 5.42608 4.5 8.1875C4.5 10.9489 6.73858 13.1875 9.5 13.1875C12.2614 13.1875 14.5 10.9489 14.5 8.1875Z" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.4999 21.1875L18.4999 18.1875M18.4999 18.1875L21.4999 15.1875M18.4999 18.1875L15.4999 15.1875M18.4999 18.1875L21.4999 21.1875" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2.50012 20.1875C2.50012 16.3215 5.63413 13.1875 9.50012 13.1875C10.7751 13.1875 11.9705 13.5284 13.0001 14.124" stroke="#110E12" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>`



  const cards = [
  { title: 'Total Clients', value: '45', subtitle: '+5%', icon: TotalDocuments, button_active: true },
  { title: 'Total Users', value: '2365', subtitle: '+5%', icon: ActiveUsers, button_active: true },
  { title: 'Active users', value: '1550', subtitle: '+5%', icon: SearchesToday, button_active: true },
  { title: 'Deleted Users', value: '84', subtitle: '+5%', icon: CSAT, button_active: true },
]
</script>

<template>
  <section class="stats stats-super">
    <div class="stats__inner stats-super__inner">
      <UserStatCard v-for="(card, i) in cards" :key="i" :title="card.title" :value="card.value" :subtitle_value="card.subtitle_value" :subtitle="card.subtitle" :icon="card.icon" :color_value="card.color_value" :button_active="card.button_active"></UserStatCard>
    </div>
  </section>
</template>
