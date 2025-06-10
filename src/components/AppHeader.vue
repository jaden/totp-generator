<template>
  <header class="header">
    <h1 class="title">TOTP Token Generator</h1>
    <p class="subtitle">
      Generate time-based one-time passwords securely in your browser
    </p>
  </header>
</template>

<script setup lang="ts">
// Component logic can be added here if needed
</script>

<style scoped>
.header {
  text-align: center;
  margin-bottom: 2rem;
}

.title {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.subtitle {
  font-size: 1.1rem;
  color: var(--text-secondary);
  margin: 0;
}

@media (max-width: 768px) {
  .title {
    font-size: 2rem;
  }
  
  .subtitle {
    font-size: 1rem;
  }
}
</style>