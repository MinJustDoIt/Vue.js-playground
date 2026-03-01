<script setup>
import { ref } from "vue";
const copyrightYear = ref(new Date().getFullYear());
</script>

<template>
  <footer>
    <p>&copy; {{ copyrightYear }}</p>
  </footer>
</template>

<style scoped>
footer {
  position: fixed;
  bottom: 0;
  padding-bottom: 20px;
}
footer p {
  color: blue;
}
</style>
