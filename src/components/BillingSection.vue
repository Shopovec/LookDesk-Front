<script setup></script>

<template>
  <section class="billing">
    <div class="block__header">
      <h3>Billing Section</h3>
    </div>
    <div class="billing__inner">
      <div class="card-content">
        <div class="billing-row">
          <span class="billing-label">Current plan</span>
  
          <span class="billing-value">Pro</span>
        </div>
  
        <div class="billing-row">
          <span class="billing-label">Price</span>
  
          <span class="billing-value">$49 /month</span>
        </div>
  
        <div class="billing-row">
          <span class="billing-label">Next Billing</span>
  
          <span class="billing-value">12 Nov 2025</span>
        </div>
      </div>
  
      <button><router-link to="/belings">Manage Plan</router-link></button>
    </div>
  </section>
</template>
