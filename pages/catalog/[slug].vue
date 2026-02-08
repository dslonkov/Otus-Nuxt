<template>
  <p>Товар каталога: {{ route.params.slug }}</p>
</template>

<script setup lang="ts">
const route = useRoute()
</script>
